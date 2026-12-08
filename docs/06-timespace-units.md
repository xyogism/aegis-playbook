# 6. Timespace units: how the team states durations

Library and spec: [timespace-units](https://github.com/xyogism/timespace-units).

**Rule:** always express a duration in timespace terms. Count time by estimating the number of Bitcoin blocks, then also give the regular unit.

- 1 block is about 10 minutes. 6 blocks = 1 hour, 144 blocks = 1 day, 1,008 blocks = 1 week.
- Durations: **blocks first**, regular unit in parentheses. "about 36 blocks (6 hours)".
- Past events: "about 432 blocks ago (3 days)".
- Points in time: estimated block height, then the date/time. "around block 979,084 (Dec 6, ~12 PM CT)".
- Always mark estimates with "about" or "~". Real block times vary.
