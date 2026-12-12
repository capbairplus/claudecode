---
name: schtasks-once-refires-2359
description: On .161, a training started with schtasks /sc once /st 23:59 plus /run fires a SECOND time at 23:59 that day — delete the task right after /run
metadata:
  type: feedback
---
If you start a remote job (e.g. kohya training on .161) with `schtasks /create /sc once /st 23:59 /ru SYSTEM` and then `schtasks /run`, the task does not stay dormant. It **fires again at 23:59 on the day it was created** and restarts the whole job.

On 2026-12-11 this happened with ohb_style_v4_train and ohb_style_v4_resume. Both re-ran at 23:59, together with ComfyUI, and filled RAM to 1GB free with the GPU at 100%. A ComfyUI test image that normally takes 70s took 1002s. They would also have overwritten the existing checkpoints, but I caught them before the first save.

**Why:** with `/sc once`, `/st` is a real trigger time. `/run` only adds an extra run; it does not consume that trigger.

**How to apply:**
- After `schtasks /run`, wait until the process is up, then run `schtasks /delete /tn <name> /f`. A running instance survives deleting its task.
- Or create the task with `/sd` set to a past date.
- When a remote machine is unexpectedly slow, identify the processes by their command line before blaming other users.

Related: [[comfy-161-shared-machine-gpu]], [[codex-on-161-via-ssh]].
