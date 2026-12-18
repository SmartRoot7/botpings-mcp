---
name: check-alert
description: Check delivery, acknowledgment and resolution for a BotPings alert or look up a pending approval.
---

Use `list_notifications` to locate the alert if the user did not give an ID. Ask which alert they mean if multiple records match. Read the selected incident with `get_notification`.

Report what the records show. An accepted alert can still be waiting for delivery. A push provider can accept a request before the device reports receipt. A device receipt leaves human acknowledgment and resolution open. Treat missing evidence as unknown.

For a status question, stop after reporting the result. If the user explicitly asks to acknowledge, resolve or cancel an alert, use `request_notification_action` and explain that the owner must review it in BotPings. Check the decision with `get_approval_status`. Report a pending, denied or expired request accurately.
