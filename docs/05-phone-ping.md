# 5. Phone-ping convention

Tool: [agent-ping](https://github.com/xyogism/agent-ping), a one-command CLI that sends a push notification to the human's phone through a self-hosted ntfy server, plus the full convention document.

```
agent-ping "<lane>" <urgent|high|normal|low> <approval|question|inbox|blocked|done|info> "<context>"
```

**Principle:** it is better to ping a little too much than too little.

## When to ping

1. **Approval needed: ping first.** Before any call that raises an approval card.
2. **Any question the human must answer: ping immediately** when you ask it.
3. **Watched inbox: ping on every external message**, sender and one-line summary only.
4. **Blocked:** sign-in, 2FA, captcha, missing file or credential.
5. **Done, when the human is waiting.**
6. **Anything time-sensitive:** security alerts, money moved, a deadline.

## Never

- No secrets, passwords, codes or private message bodies in a ping.
- Never ping anyone but the human.
- Do not retry in a loop; a 429 means stop.
