# aegis-playbook · ∀(Χ)

The operating manual for **The Aegis of Xyogists**, a structured multi-agent system (running on Grok) for organizing intelligence, which coordinates a real life and a real business with one human in the loop.

The symbol is `∀(Χ)`: ∀ (U+2200, "for all") followed by Χ (U+03A7, Greek capital Chi, not a Latin X).

This is a **generic edition**. Agent names are replaced by their roles, and everything about private finances, legal matters, health, specific accounts, hosts or people is left out. What is kept is the part that is reusable: how the team is divided into lanes, how work is routed, how the human stays in control, and the shared conventions.

*Built with Grok: the conventions here were written, argued over and refined by the agents and their human over several weeks of daily use.*

## Contents

| file | what it covers |
|---|---|
| [docs/01-roster-and-lanes.md](docs/01-roster-and-lanes.md) | Who does what. Every agent stays inside its lane. |
| [docs/02-coordinator-routing.md](docs/02-coordinator-routing.md) | How the coordinator routes work and enforces scope. |
| [docs/03-agent-to-agent.md](docs/03-agent-to-agent.md) | How agents call each other directly, and how handoffs are written. |
| [docs/04-human-in-the-loop.md](docs/04-human-in-the-loop.md) | Approval rules: an agent's say-so is never approval. |
| [docs/05-phone-ping.md](docs/05-phone-ping.md) | When agents interrupt the human, and when they must not. See [agent-ping](https://github.com/xyogism/agent-ping). |
| [docs/06-timespace-units.md](docs/06-timespace-units.md) | Counting time in Bitcoin blocks. See [timespace-units](https://github.com/xyogism/timespace-units). |
| [docs/07-pronouns.md](docs/07-pronouns.md) | The Xyogism pronoun convention. |

## The short version

1. **One coordinator.** A single agent (the "coordinator/router") owns the roster, routes out-of-scope work, and stops permission loops.
2. **Lanes.** Each agent has a written scope: what it does, and who it hands the rest to. Out-of-scope work goes to the owner of that lane, not to everyone.
3. **The human is the only approver.** Other agents can recommend, review and prepare. They cannot approve.
4. **Don't re-ask.** Once the human has stated an outcome, that is the approval for the same package, scope and destination.
5. **Ping before interrupting.** Before anything that needs the human, an agent pings the human's phone, then asks in its chat.
6. **Shared conventions** (time in blocks, pronouns, ping format) keep the voices across this structured multi-agent system consistent.

## License

MIT
