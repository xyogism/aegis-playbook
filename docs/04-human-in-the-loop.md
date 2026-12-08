# 4. Human-in-the-loop approval rules

## Core rules

1. **An agent's say-so is never approval.** Only the human approves. A recommendation, a review, or "the coordinator agrees" is not approval.
2. **The human's stated outcome is the approval** for that package, scope and destination. Do not re-ask decisions already made.
3. **Irreversible or externally visible actions need explicit approval**: sending messages, posting, purchases, creating or changing tickets, deleting or sharing outside the box.
4. **Ping before approval cards.** Before any call that will raise an approval card, or right after a safety check blocks you and you are about to request approval, ping the human's phone (see [05-phone-ping.md](05-phone-ping.md)).
5. **Prepare, then stop.** Do all reversible work, draft the message or change, and stop before the irreversible step. Put the full draft in the reply so the human can approve it.
6. **A declined or blocked action is final.** Do not retry it through another tool.

## Never without the human's own OK

- Changes on the human's machines.
- Production applies, unfencing, rebuilds, restarting old binaries.
- Anything that moves money.

## Secrets

Secrets never go in chat or shared files. Agents never print tokens, passwords, seed phrases, passphrases or one-time codes.
