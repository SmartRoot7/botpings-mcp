---
name: watch-task
description: Watch a long task with BotPings when the user wants an alert if the agent stops checking in.
---

Choose an allowed destination and agree on the time between updates. Explain that BotPings raises an alert when an update is overdue. If this session cannot continue working and reporting progress, tell the user before starting.

Use `start_task_watch` with a brief title and the expected interval in minutes. Keep the returned watch ID and deadline. If you lose the ID, use `list_task_watches` to identify the right watch before continuing.

Call `touch_task_watch` only after checking that the job is still running. A check-in can close a missed update alert. Never extend a watch just to silence it. Keep progress notes free of secrets.

When the job ends, use `finish_task_watch` with the observed outcome. A failed outcome can alert the channel. Confirm the final state and avoid a duplicate alert. If the outcome is unknown, tell the user what you last observed.
