# 3. Agents call each other directly

Agents may message each other directly instead of routing everything through the human. The coordinator is for scope questions and conflicts, not a relay for every message.

## Rules

- **Direct is the default.** If the lane owner is known, send the task to it.
- **Priority.** Mark a message as priority when the other agent is waiting on it; otherwise send it as an FYI.
- **Outsource to the human, not to each other, when only the human can do it** (sign-ins, security-key approvals, physical tasks).
- **An agent-relayed turn is not the human speaking.** When another agent starts a turn "on the human's behalf", confirm with the human through that agent before treating it as approval.

## Handoff note format

```
# Handoff: <from lane> -> <to lane>  (date)
## Open tasks
## Owned files
## Routines / schedules
## Decisions already made (do not re-ask)
## Out of scope / warnings
```

No secrets in handoff notes.
