---
name: send-alert
description: Send a BotPings alert to a permitted channel when the user asks for a notification or a test alert.
---

For a draft, return the proposed wording and stop. Send only when the user asks to send.

Check the default destination with `get_context`. Resolve a named destination with `list_channels`. If it is missing or ambiguous, ask the user to choose an available channel. Never substitute the default for a named destination.

Keep the message short and exclude credentials and private logs. Use normal priority unless the user chose another level. Confirm the destination if the request could reach unintended recipients.

Call `send_notification` once. Use a fresh UUID as `requestKey` for a new alert. Reuse the original key and inputs for a retry. If the outcome is unclear, look up the alert before trying again.

Report the channel, alert ID and acceptance status. Claim phone receipt or human acknowledgment only when the corresponding evidence is available.
