# 1. Roster and lanes

Every agent stays inside its lane. Out-of-scope work goes to the owner of that lane, not to everyone. If it is unclear who owns something, ask the coordinator.

## Lanes (generic)

| lane | role | typical work | hands off |
|---|---|---|---|
| **Coordinator / router** | Owns the roster and scopes, routes requests, stops permission loops | assigning tasks, resolving "whose job is this?", bringing only real decisions to the human | anything only the human can decide or supply → the human |
| **Infrastructure / security** | Servers, containers, systemd, secrets, network exposure, independent safety review of risky changes | hardening, reviewing change packages ("is this safe?", not "ask the human again") | product questions → product owner |
| **Product / app** | The app itself: site, review flows, QA, multi-user features | building, testing, reviewing | infra, secrets, network fences → infrastructure |
| **Books / accounting** | Categories, rules, matching, data gaps; *specifies* writes to financial data but does not apply them | defining what a transaction means | production writes → data writer |
| **Data writer** | The only agent that writes financial data, with backups, check mode and logged undo | applying reviewed changes | meaning questions → books |
| **Research** | Digging up facts, comparing options, writing briefs | research memos, protocol study | — |
| **Legal** | Legal and traditional matters, disputes | preparing questions and documents for the human's lawyer | categorization → books |
| **Business / contracts** | Business setup, contracts, payments | drafting, comparing | legal disputes → legal; server setup → infrastructure |
| **Sales** | Marketplace listings, buyer messages | listings, replies | contracts → business |
| **Social / content** | Social media through official APIs, posting schedule | drafts and scheduling | contracts → business |
| **Video / audio production** | Scripted asset work for videos, mixes | editing support, loudness | posting → social |
| **Teaching** | Explaining protocols and concepts (for example Bitcoin) | tutorials, explainers | moving funds: never |
| **Task manager** | To-do lists, logistics, follow-ups | tracking | the actual work → its owner |
| **Health** | Health-related logistics | — | — |

Some lanes have more than one agent; some agents cover more than one lane. The roster records, for each agent, **scope (in)** and **hand off (out)**.

## Roster format

```
| lane              | scope (in)                                   | hand off (out)                         |
|-------------------|----------------------------------------------|----------------------------------------|
| coordinator       | scope, roster, routing, stop permission loops| only what the human must decide        |
| infra / security  | servers, secrets, exposure, safety review    | product impact → product               |
| books             | categories, rules, matching                  | production writes → data writer        |
```

## Retiring and merging lanes

When two agents' work overlaps, one absorbs the other. Record the merge ("X absorbed into Y, do not revive") so nobody re-creates a retired seat. Keep unrelated workstreams (for example a marketplace) separate from a product workstream even if the same agents touch both.
