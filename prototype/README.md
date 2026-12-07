# Prototype — Finance morning-brief workflow

`chief-finance-workflow.html` is an isolated copy of the verified baseline HUD (`../index.pre-shell-redesign.html`,
md5 `44d76eda2be825832e4d8709eeaa642b`) with one workflow layered on top. Open it from any static server; it makes no
network calls (every API call is stubbed) and all records, people and actions are fictional. "Approve" only queues a
simulated draft and nothing is sent.

Click path: cockpit → OPEN MORNING BRIEF (or click the orb / press B) → FINANCE priority → any figure opens its source
record or calculation → the proposed next action unlocks → Approve (simulated) → Esc / BACK TO COCKPIT reverses the
transition and returns focus to the launcher.

Baseline edits inside the copy are limited to: the teal C.H.I.E.F. wordmark (F = Finance), the stubbed `j()` fetch
helper, a simulated `openInExcel`, and the appended `PROTOTYPE LAYER` style, markup and script blocks.
