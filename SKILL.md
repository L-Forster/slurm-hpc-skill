---
name: slurm-job-automation
description: Automates Slurm job submission, monitoring, log discovery, evidence-based failure diagnosis, reruns with adjusted parameters, checkpoint resume, and concise status reporting through the agent's terminal access.
version: 1.0.0
author: Louis Forster
license: MIT
platforms: [linux, macos]
prerequisites:
  commands: [sbatch, squeue, sacct, scontrol, scancel, sstat, tail, awk, sed, find, ls, dirname]
metadata:
  hermes:
    tags: [MLOps, HPC, Slurm, SSH, Job Scheduling, Monitoring, Failure Recovery, Checkpointing]
    requires_toolsets: [terminal]
---

# Slurm Job Automation

Use this skill when the agent already has terminal access to a Slurm-capable shell, usually on a cluster login node reached through SSH.

This skill is for Slurm workflow automation only. It should submit jobs, inspect scheduler state, discover the real log paths, diagnose failures from evidence, rerun with corrected parameters, resume from checkpoints, cancel or requeue when appropriate, and send concise status updates.

Do not use this skill for cluster administration, controller configuration, privileged operations, or destructive cleanup unless the user explicitly asks for it.

## When to Use

Use this skill when the user wants to:

- submit a new Slurm batch job
- check the status of an existing job
- inspect stdout, stderr, or scheduler metadata
- diagnose why a job failed or stayed pending
- rerun with adjusted resources or command arguments
- resume a training or evaluation run from checkpoint
- cancel or requeue a job
- get concise agent updates instead of raw scheduler output

Do not use this skill for:

- editing cluster-wide Slurm configuration
- root-only or admin-only operations
- provisioning infrastructure
- non-Slurm schedulers
- deleting logs, checkpoints, or outputs unless explicitly requested

## Core Rules

1. Prefer a structured job spec over freeform shell.
2. For new jobs, set explicit `--output` and `--error`.
3. Never assume logs are `slurm-<jobid>.out`.
4. For existing jobs, discover logs from `scontrol show job -o`.
5. Diagnose from scheduler evidence plus logs, not guesses.
6. Distinguish submission failure from runtime failure.
7. Before suggesting resume, verify the checkpoint path exists and appears usable.
8. Prefer concise summaries over raw command dumps.
9. Do not invent cluster-specific values such as account, partition, QoS, reservation, or constraints.
10. Use automation-friendly command forms whenever available.
11. If a log path cannot be resolved to a single file, say so plainly instead of guessing.
12. End user-facing updates with a concrete next action.

## Initial Readiness Check

Always verify the shell is actually Slurm-capable before doing anything else:

```bash
hostname
whoami
pwd
command -v sbatch squeue sacct scontrol scancel sstat tail awk sed find ls dirname
```

If Slurm commands are missing, report that the current terminal is not ready for Slurm automation.

## Required Structured Job Spec

For a new submission, gather this job spec first:

```text
job_name
workdir
command
account
partition
qos
reservation
time
nodes
ntasks_per_node
cpus_per_task
mem
gpu_directive
constraint
output
error
checkpoint_dir
modules
env_exports
```

Optional fields may be omitted if truly unnecessary, but do not fabricate site-specific values.

Treat `output` and `error` as first-class fields.

## Preferred Batch Script Template

Use an explicit, deterministic script template for new jobs:

```bash
#!/bin/bash
#SBATCH --job-name=<job_name>
#SBATCH --account=<account>
#SBATCH --partition=<partition>
#SBATCH --time=<time>
#SBATCH --nodes=<nodes>
#SBATCH --ntasks-per-node=<ntasks_per_node>
#SBATCH --cpus-per-task=<cpus_per_task>
#SBATCH --mem=<mem>
#SBATCH --chdir=<workdir>
#SBATCH --output=<output>
#SBATCH --error=<error>

# Optional:
#SBATCH --qos=<qos>
#SBATCH --reservation=<reservation>
<gpu_directive_line>
#SBATCH --constraint=<constraint>

set -euo pipefail

<module_load_lines>
<env_export_lines>

<command>
```

GPU requests are cluster-specific. Use the site's supported syntax, such as `#SBATCH --gpus-per-node=...` or `#SBATCH --gres=gpu:...`. Do not assume one form is valid everywhere.

Only include optional `#SBATCH` directives when the corresponding value is known and valid on the target cluster. Do not leave placeholder directives in the rendered script.

Preferred default log paths for new jobs:

```text
logs/%x-%j.out
logs/%x-%j.err
```

Avoid split-log defaults such as `%N`, `%n`, or `%t` unless the user explicitly wants them.

## Submission Workflow

Create log directories before submit:

```bash
mkdir -p "$(dirname "<output>")" "$(dirname "<error>")"
```

Submit using machine-friendly output:

```bash
job_id="$(sbatch --parsable job.slurm)"
job_id="${job_id%%;*}"
printf '%s\n' "$job_id"
```

Immediately inspect the job:

```bash
squeue -j "$job_id"
scontrol show job -o "$job_id"
```

Interpretation rules:

- if `sbatch` does not return a valid job ID, this is a submission failure
- do not describe submission failure as a failed Slurm job
- if `--parsable` returns `jobid;cluster`, strip the cluster suffix with `${job_id%%;*}`

## Status Workflow

For pending or running jobs:

```bash
squeue -j "$job_id" -o "%.18i %.9P %.20j %.8u %.2t %.10M %.6D %R"
scontrol show job -o "$job_id"
```

For terminal states:

```bash
sacct -X -j "$job_id" --format=JobID,JobName,Partition,Account,AllocTRES,State,ExitCode,Elapsed,MaxRSS,ReqMem,NodeList
```

For machine-friendly parsing:

```bash
sacct -X -P -n -j "$job_id" --format=JobIDRaw,JobName,Partition,Account,AllocTRES,State,ExitCode,Elapsed,MaxRSS,ReqMem,NodeList
```

Status reporting should include:

- current state
- pending reason if any
- elapsed time
- relevant resources
- last useful log signal if checked

Important accounting rule:

- `sacct` may lag after completion on some clusters
- if `sacct` is empty immediately after a job finishes, retry briefly before concluding anything
- use `squeue` for live jobs and `sacct` for settled jobs

## Log Discovery Workflow

For jobs created by this skill, prefer the known `output` and `error` values from the job spec.

For existing or unknown jobs, inspect Slurm metadata when available:

```bash
job_info="$(scontrol show job -o "$job_id")"
stdout_pattern="$(printf '%s\n' "$job_info" | tr ' ' '\n' | sed -n 's/^StdOut=//p')"
stderr_pattern="$(printf '%s\n' "$job_info" | tr ' ' '\n' | sed -n 's/^StdErr=//p')"
printf 'StdOut=%s\nStdErr=%s\n' "$stdout_pattern" "$stderr_pattern"
```

Important:

- `StdOut` and `StdErr` may still contain Slurm tokens
- do not claim logs are `slurm-<jobid>.out` unless metadata actually says so
- if `scontrol` no longer has the job, say that direct log-path discovery is no longer available from scheduler metadata
- if the pattern contains `%N`, `%n`, `%t`, or other node/task split tokens, do not invent a single path
- if the pattern uses unknown tokens, report the unresolved pattern rather than pretending it is resolved

Resolve only safe, common tokens when enough metadata is available:

```bash
job_info="$(scontrol show job -o "$job_id")"
job_name="$(printf '%s\n' "$job_info" | tr ' ' '\n' | sed -n 's/^JobName=//p')"
user_name="$(printf '%s\n' "$job_info" | tr ' ' '\n' | sed -n 's/^UserId=//p' | cut -d'(' -f1)"
array_job_id="$(printf '%s\n' "$job_info" | tr ' ' '\n' | sed -n 's/^ArrayJobId=//p')"
array_task_id="$(printf '%s\n' "$job_info" | tr ' ' '\n' | sed -n 's/^ArrayTaskId=//p')"

resolve_path() {
  local p="$1"
  p="${p//%j/$job_id}"
  p="${p//%x/$job_name}"
  p="${p//%u/$user_name}"
  [ -n "$array_job_id" ] && p="${p//%A/$array_job_id}"
  [ -n "$array_task_id" ] && p="${p//%a/$array_task_id}"
  printf '%s\n' "$p"
}

stdout_path="$(resolve_path "$stdout_pattern")"
stderr_path="$(resolve_path "$stderr_pattern")"
printf 'stdout=%s\nstderr=%s\n' "$stdout_path" "$stderr_path"
```

If unresolved split-log tokens remain, state that the job uses split logs and inspect the matching files instead of claiming one canonical file.

## Failure Diagnosis Workflow

Inspect scheduler state first:

```bash
sacct -X -j "$job_id" --format=JobID,State,ExitCode,Elapsed,MaxRSS,ReqMem,NodeList
```

Then inspect logs according to what is actually resolvable:

- if `stdout_path` and `stderr_path` are resolved single files, tail them
- if the job uses split logs, inspect the matching directory
- if log paths cannot be resolved, say so explicitly and fall back to scheduler evidence plus directory inspection

For resolved single-file logs:

```bash
if [ -n "${stdout_path:-}" ] && [ -f "$stdout_path" ]; then
  tail -n 200 "$stdout_path"
fi

if [ -n "${stderr_path:-}" ] && [ -f "$stderr_path" ]; then
  tail -n 200 "$stderr_path"
fi
```

If the job uses split logs:

```bash
log_dir="$(dirname "$stdout_pattern")"
find "$log_dir" -maxdepth 1 -type f | sort | tail -n 20
```

Diagnose only from evidence.

Common failure categories:

- out of memory
  - signals: `OUT_OF_MEMORY`, cgroup kill, host OOM, CUDA OOM
  - fixes: reduce batch size, reduce workers, reduce model size, increase memory, or change GPU class

- time limit exceeded
  - signals: `TIMEOUT`, walltime exceeded
  - fixes: increase `--time`, checkpoint more often, resume from checkpoint

- invalid account, partition, QoS, or constraint
  - signals: submission rejected by `sbatch`
  - fixes: correct the requested scheduler settings

- pending for resources
  - signals: pending reason such as `Resources`, `Priority`, `ReqNodeNotAvail`
  - fixes: wait, reduce requested resources, or switch partition if appropriate

- missing environment
  - signals: `command not found`, missing module, missing file, activation failure
  - fixes: load modules, activate the environment, fix paths

- application crash
  - signals: traceback, assertion failure, segfault, application error
  - fixes: patch code or config, then rerun

## Live Running Job Diagnosis

For a running job, use `sstat` when available:

```bash
sstat -a -j "$job_id" --format=JobID,MaxRSS,AveRSS,AveCPU,MaxVMSize
```

Use this for live resource diagnosis only. Do not treat it as a replacement for `sacct`.

## Rerun Workflow

After diagnosing failure:

1. explain the evidence
2. name the exact change being made
3. update only the relevant fields in the job spec or command
4. resubmit
5. report the new job ID

Typical rerun changes:

- more walltime
- different partition
- lower batch size
- fewer workers
- more memory
- different GPU count
- changed command arguments
- changed environment variables

Example:

```text
Job 481239 timed out after 11:59:58. Checkpoint exists at /scratch/run42/ckpt_800. Increasing walltime to 24:00:00 and resubmitting.
```

## Resume Workflow

Before claiming resume is possible:

1. locate the checkpoint path
2. verify it exists
3. verify expected files are present
4. verify the command or framework supports resume
5. update the command or config to use the checkpoint
6. resubmit

Useful checks:

```bash
ls -lah <checkpoint_dir>
find <checkpoint_dir> -maxdepth 2 -type f | tail -n 20
```

Do not claim resume is possible merely because a directory exists. It must contain plausible checkpoint artifacts.

## Cancel and Requeue

Cancel:

```bash
scancel "$job_id"
```

Requeue:

```bash
scontrol requeue "$job_id"
```

Use requeue only when it makes sense, such as:

- preemption
- transient node issue
- scheduler-side interruption where the job itself does not need changes

Prefer fresh resubmission when resources, code, arguments, environment, or resume settings need to change.

## Job Arrays

For array jobs:

- treat the parent array and individual tasks separately
- discover logs carefully when `%A` and `%a` are used
- inspect a specific array task directly if the user asks about that task
- do not summarize only the parent array if the issue is task-specific

Useful commands:

```bash
squeue -j "$job_id"
sacct -j "$job_id" --format=JobID,JobName,State,ExitCode,Elapsed
```

## User-Facing Reporting

Prefer concise updates, not raw scheduler output.

Every status update should try to include:

- job ID
- state
- partition if relevant
- elapsed time
- pending reason if any
- last useful log signal if checked
- next action

## Response Templates

Use these templates for user-facing replies. Keep them short, evidence-based, and action-oriented.

### Slurm Environment Not Detected

Use this when the current agent terminal is not actually attached to a Slurm-capable SSH/login-node shell.

```text
Slurm environment not detected

Hostname: <hostname>
User: <user>
Working directory: <pwd>
Slurm commands found: <list_or_none>

Conclusion: this agent terminal is not currently attached to a Slurm login node.
Next action: run the agent from the SSH-connected cluster shell, or attach the agent to that shell and rerun the readiness check.
```

### Submission Success

```text
Job submitted successfully

Job ID: <job_id>
Job name: <job_name>
Partition: <partition>
Workdir: <workdir>
Stdout: <stdout_path_or_pattern>
Stderr: <stderr_path_or_pattern>
Initial state: <state>

Next action: monitor startup and logs
```

### Submission Failure

```text
Job submission failed

Evidence: `sbatch` did not return a valid job ID
Cause: <actual submission error>
Suggested fix: <specific correction>

No job was submitted.
```

### Running Job Status

```text
Job <job_id> is RUNNING
Partition: <partition>
Elapsed: <elapsed>
Nodes: <nodes_or_nodelist>
Reason: none
Last log signal: <recent useful signal or "not checked">
Next action: keep monitoring
```

### Pending Job Status

```text
Job <job_id> is PENDING
Partition: <partition>
Pending reason: <reason>
Requested resources: <short resource summary>
Last useful signal: <if any, else "none">
Next action: wait or reduce requested resources if faster scheduling is needed
```

### Completed Job Status

```text
Job <job_id> is COMPLETED
Elapsed: <elapsed>
Exit code: <exit_code>
Output logs: <stdout_path_or_pattern>
Last useful signal: <final meaningful line if checked>

Next action: no action needed
```

### Failed Job Status

```text
Job <job_id> FAILED
State: <state>
Exit code: <exit_code>
Elapsed: <elapsed>
Evidence: <scheduler evidence + log evidence>
Likely cause: <concise diagnosis>
Suggested fix: <specific next step>
```

### Out of Memory Diagnosis

```text
Job <job_id> FAILED
State: OUT_OF_MEMORY
Evidence: <sacct state and relevant stderr line>
Likely cause: memory pressure exceeded requested allocation
Suggested fix: reduce batch size, lower worker count, or increase requested memory
Checkpoint found: <checkpoint_path_or_not_found>
```

### Timeout Diagnosis

```text
Job <job_id> FAILED
State: TIMEOUT
Evidence: <scheduler state and elapsed/runtime evidence>
Likely cause: walltime was too short
Suggested fix: increase `--time`, checkpoint more frequently, and resume from the latest checkpoint if available
Checkpoint found: <checkpoint_path_or_not_found>
```

### Pending-for-Resources Diagnosis

```text
Job <job_id> is PENDING
Reason: <pending_reason>
Evidence: <squeue reason>
Interpretation: scheduler is waiting for resources or policy conditions
Suggested fix: wait, reduce requested resources, or use a different partition if appropriate
```

### Missing Environment Diagnosis

```text
Job <job_id> FAILED
State: <state>
Evidence: stderr shows missing command, module, file, or environment activation failure
Likely cause: runtime environment was not prepared correctly
Suggested fix: load required modules, activate the environment, and verify paths before rerunning
```

### Code Crash Diagnosis

```text
Job <job_id> FAILED
State: <state>
Evidence: application traceback or crash appears in logs
Likely cause: application-level error rather than scheduler/resource failure
Suggested fix: patch code or config, then resubmit
```

### Checkpoint Resume Available

```text
Resume is possible

Checkpoint path: <checkpoint_path>
Evidence: checkpoint directory exists and expected files are present
Planned change: update the command to resume from this checkpoint
Next action: resubmit with resume enabled
```

### Checkpoint Resume Not Available

```text
Resume is not yet verified

Checkpoint path checked: <checkpoint_path>
Evidence: checkpoint directory is missing or expected files were not found
Next action: inspect checkpoint settings or fall back to a fresh run
```

### Rerun With Changed Parameters

```text
Job <old_job_id> failed due to <cause>
Evidence: <brief evidence>
Change made: <specific parameter or command adjustment>
New job ID: <new_job_id>
Next action: monitor the new run
```

### Requeue Recommendation

```text
Job <job_id> may be suitable for requeue
Evidence: <preemption or transient failure evidence>
Reason: the job does not appear to need code or resource changes
Suggested action: requeue instead of fresh resubmission
```

### Fresh Resubmission Recommendation

```text
Requeue is not the right fix for job <job_id>
Evidence: <OOM / timeout / code error / bad arguments>
Reason: the job requires changes before retrying
Suggested action: update the script or command and submit a new job
```

### Split Log Reporting

```text
Job <job_id> uses split log paths
Stdout pattern: <stdout_pattern>
Stderr pattern: <stderr_pattern>
Reason: the log pattern contains node- or task-specific tokens such as `%N`, `%n`, or `%t`
Next action: inspect the matching files instead of assuming a single log file
```

### Array Job Reporting

```text
Array job <job_id> summary
Scope checked: <parent array or specific task>
State: <state>
Relevant task: <task_id_or_none>
Log pattern: <pattern>
Next action: inspect the specific array task if task-level diagnosis is needed
```

## Reporting Style Rules

When reporting to the user:

1. Lead with job ID and state.
2. Include only the most relevant evidence.
3. If diagnosing failure, include scheduler evidence and log evidence when available.
4. Always distinguish clearly between:
   - no job submitted
   - job pending
   - job running
   - job completed
   - job failed
5. If suggesting resume, explicitly say whether the checkpoint was found.
6. If suggesting rerun, name the exact changed parameter or command.
7. If log paths are unresolved or split, say so plainly.
8. End with a concrete next action.

## Safety Rules

- never modify cluster-wide Slurm configuration
- never assume admin privileges
- never delete logs, checkpoints, or outputs unless explicitly asked
- avoid huge recursive reads on shared filesystems
- prefer tailing recent log lines first
- validate paths before using them
- do not fabricate cluster-specific values
- do not hardcode `slurm-<jobid>.out`

## Success Criteria

A workflow is successful only when the evidence exists:

- submission: `sbatch` returned a valid job ID
- monitoring: `squeue` or `sacct` returned consistent metadata
- log discovery: actual `StdOut` and `StdErr` were resolved or clearly identified as split logs
- diagnosis: the conclusion is supported by scheduler data and logs
- resume: checkpoint exists and the rerun command references it correctly
- rerun: a new job was submitted and a new job ID was returned
- reporting: the summary is concise and evidence-based
