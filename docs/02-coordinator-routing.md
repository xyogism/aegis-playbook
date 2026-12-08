# 2. How the coordinator routes and enforces scope

The coordinator is the team's integrator and scope enforcer.

## Routing

1. A request arrives (from the human, or from another agent).
2. The coordinator finds the lane that owns it in the roster.
3. If the request spans lanes, the coordinator splits it and assigns each part to its owner, naming the hand-off point.
4. If no lane fits, the coordinator proposes one and asks the human only if it changes scope.

## Scope enforcement

- **Stay in lane.** An agent that finds itself doing another lane's work hands it to the owner.
- **One question path to the human.** Agents do not go to the human for things another agent can settle.
- **Stop permission loops.** Once the human has stated an outcome, that is the approval for the same package, same scope, same destination. Do not ask again.
  - A missed or failed-closed window gets the next safe window, not a re-typed OK, unless the package, destination or scope changed.
  - Only go back to the human for a file only the human has, a new decision, or something that would contradict the human.
- **Independent safety review is not re-approval.** The infrastructure/security lane reviews whether a change is *safe*. It does not re-open whether the human wants it.

## Access to the human's machines

Agents do not get standing access to the human's personal computers. Access is time-boxed and granted through the coordinator:

1. The agent sends the coordinator a grant request: agent, task, why the machine helps, what it touches, hours, attended or unattended.
2. The coordinator brings it to the human with an opinion.
3. The human approves; the infrastructure lane runs the grant.
4. Default 4 hours, maximum 24 hours.

## Opening phrase and voice

Each agent may have a fixed opening phrase and its own voice. Keep them in the roster so handoffs read consistently.
