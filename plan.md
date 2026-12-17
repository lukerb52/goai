# Plan

this is the plan chatgpt gave me

## AI Slop

**I think your&#x20;**`goai`**&#x20;idea is worth building, but you don't need to build the coding agent itself.** You already have the right agent: **xibe, formerly Agentty**. Its project renamed `agentty` to `xibe` in December 2026, and it already supports non-interactive runs with prompts, tools, workspace selection, turn limits, timeouts, and JSON output.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://xibe.ai\&sz=32)

every release, added, changed, fixed+1



My recommendation is to make `goai` a **GPU-aware project scheduler and supervisor** that launches xibe for each project, rather than inventing another agent framework.

That gives you the workflow you described:

1. `goai` starts the local model server if it isn't already running.
2. It checks whether the GPU is available for background work.
3. It selects a project from your project table.
4. It launches xibe in that project's working directory with its assigned task.
5. It records progress, checks whether the task is complete, and schedules the next project.
6. It pauses or stops background work when you need the GPU.

## **Existing tools worth considering**

I found three projects that cover different parts of your idea. None is a perfect drop-in replacement.

**1. Sovereign Fleet**

Closest to your project scheduler idea

It has a persistent task queue, project worktrees, task dependencies, a dashboard, approval controls, and automated test gates. It is explicitly in beta.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



Limitation: it doesn't document a native xibe runner. Its external Grid runner interface could accommodate one. Its supplied service example uses systemd, so we'd need to supervise it with runit instead.

[Source and documentation](https://github.com/Sovgrid/sovereign-fleet?utm_source=chatgpt.com)

**2. GridCore**

Closest to GPU scheduling

This is particularly interesting for you. It supports Linux AMD GPUs using llama.cpp with Vulkan or ROCm. It distinguishes interactive and background inference, allowing background requests to yield to interactive work.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



Limitation: it schedules model inference, not entire coding projects. Its documented AMD hardware testing is on a Radeon Pro W7800, not your RX 590. It would need testing before relying on it.

[Source and documentation](https://github.com/w512/GridCore?utm_source=chatgpt.com)

**3. dibs**\
It manages job queues and GPU/CPU/RAM reservations for coding agents.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://opencode.terrychan.org\&sz=32)

GitHub



Limitation: it relies on systemd scopes, and its AMD support is explicitly untested on real hardware. I would rule it out for your Artix/runit setup.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://opencode.terrychan.org\&sz=32)

GitHub+1



[Source and documentation](https://github.com/andrewboldi/dibs?utm_source=chatgpt.com)

**My verdict:** Sovereign Fleet is worth considering if you want an existing task dashboard. GridCore is worth investigating if inference priority becomes important. For your exact combination, I'd build `goai` around xibe rather than install all three.

## **How I'd design&#x20;**`goai`

The main trick is to make `goai` a supervisor, not another coding agent.

## **goai**

LOCAL PROJECT WORKER

**Project queue**

Goals, priorities, working directories

**GPU monitor**

Availability, VRAM, activity

**xibe runner**

Runs tasks inside project worktrees

**Dashboard**

Logs, progress, pause, stop, review

**Local model server**

llama-websearch-sandbox / Ollama / other OpenAI-compatible server

One GPU worker at a time

### **First-run setup**

I'd make the first run interactive:

```
$ goai

Welcome to goai.

Which program starts your model server?
> /home/clmb/.local/bin/llama-websearch-sandbox

Server endpoint:
> http://127.0.0.1:8001

Model:
> Qwen3.5-9B-Abliterated

Checking server...
Model available.

Now enter your projects.
Paste a Markdown table:
```

For your Ollama example, it could accept `ollama serve` and its `11434` endpoint instead. xibe already supports custom OpenAI-compatible hosts and Ollama, so the runner doesn't need to implement model communication itself.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://xibe.ai\&sz=32)

xibe docs+1



### **Project table**

I'd let you paste something like this:

| Project    | Working directory       | Goal                                      | Priority |
| ---------- | ----------------------- | ----------------------------------------- | -------- |
| My website | `/mnt/projects/website` | Improve the site and fix outstanding bugs | 1        |
| My game    | `/mnt/projects/game`    | Implement the remaining gameplay systems  | 2        |
| My tools   | `/mnt/projects/tools`   | Improve documentation and add features    | 3        |

The wizard saves this configuration, so you don't need to re-enter it every time.

Each project should also be allowed to have a `GOAI.md` containing detailed instructions, architectural decisions, and its development backlog.

### **The work cycle**

I would use xibe's existing headless execution interface:

```
xibe --workspace "$PROJECT_DIR" \
     --provider 127.0.0.1:8001 \
     --model Qwen3.5-9B-Abliterated \
     run --json --save \
     --max-turns 60 \
     --timeout 1h \
     "$PROJECT_PROMPT"
```

These are supported xibe capabilities: unattended runs, JSON results, saved runs, resumption, configurable turn limits, and timeouts.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://xibe.ai\&sz=32)

xibe docs+1



The scheduler would:

1. Select the highest-priority eligible project.
2. Create or resume an isolated Git worktree.
3. Start xibe with that project's instructions.
4. Record its tool calls, progress, output, and errors.
5. Run the project's tests.
6. Save a checkpoint and continue later, or mark it blocked or complete.
7. Move on to the next project.

I would make it operate on one project at a time on your RX 590. Parallel coding agents would be counterproductive with your available VRAM.

## **The GPU interruption system**

This is the most important component to get right.

Your AMD driver exposes GPU utilization through:

```
/sys/class/drm/card1/device/gpu_busy_percent
```

The Linux kernel documents this interface for AMDGPU.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.kernel.org\&sz=32)

The Linux Kernel documentation



`goai` could monitor it and implement:

| Condition                      | Scheduler action                             |
| ------------------------------ | -------------------------------------------- |
| GPU busy before starting       | Wait                                         |
| GPU idle for 60 seconds        | Start background work                        |
| User presses Pause             | Stop dispatching new work                    |
| User requests GPU priority     | Suspend background work at a safe checkpoint |
| GPU driver becomes unavailable | Stop scheduling and report an error          |
| Project finishes               | Move to next eligible project                |

There is one important technical limitation: `gpu_busy_percent` measures total GPU activity, not which application caused it. While the background agent is using the GPU, the reading will naturally be high. So automatic preemption needs a foreground-priority signal or server-level request scheduler; simply watching utilization isn't enough.

I would provide these commands:

```
goai                 # Dashboard
goai start           # Start scheduler
goai pause            # Pause background work
goai resume           # Resume queue
goai next             # Show next project
goai status           # Show GPU and project status
goai stop             # Stop scheduler
```

And use a native runit service to supervise it continuously, rather than assuming systemd.

## **A few design decisions I'd insist on**

**Checkpoint rather than kill.** Let the current model request finish, stop at a safe agent-turn boundary, save progress, then resume later.

**Separate Git branches/worktrees.** Never have the overnight worker overwrite files you're currently editing. Don't automatically merge, push, deploy, or delete projects.

**Bound each work cycle.** A project should have measurable tasks and completion criteria, not an unlimited instruction to "keep improving everything." xibe's saved runs let us continue work without relying on one endless prompt.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://xibe.ai\&sz=32)

xibe docs



**Local-only dashboard.** Bind it to `127.0.0.1`, with a password or local authentication if remote access is later added.

## **My proposed first release**

I'd build `goai` in three stages:

| Release | Functionality                                                                               |
| ------- | ------------------------------------------------------------------------------------------- |
| 0.1     | First-run wizard, Markdown project table, server launcher, xibe execution, sequential queue |
| 0.2     | AMD GPU monitoring, pause/resume, checkpoints, project logs                                 |
| 0.3     | Web dashboard, runit integration, notifications, task approvals                             |

That avoids spending most of the initial development effort on a dashboard before we know the actual scheduling and interruption behavior is reliable.

**I recommend the custom&#x20;**`goai`**&#x20;approach, using xibe as its execution engine.** It is a much smaller and more maintainable project than writing another autonomous coding agent, and it can support your existing llama.cpp setup as well as Ollama or another backend later.
