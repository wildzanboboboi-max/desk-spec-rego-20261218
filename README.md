[![make.fun · desk-spec-rego-20261218](https://make.fun/badge/desk-spec-rego-20261218.svg)](https://make.fun/bounty/desk-spec-rego-20261218?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261218)
[![rank](https://make.fun/badge/desk-spec-rego-20261218/wildzanboboboi-max/desk-spec-rego-20261218/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261218/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261218)
[![reward](https://make.fun/badge/desk-spec-rego-20261218/wildzanboboboi-max/desk-spec-rego-20261218/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261218?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261218)

# The Rego in JavaScript desk: a round's entry

This is the whole entry for a round of the spec-rego build on make.fun: one file, `DESK.json`, naming the
campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Points come from
the leaves of the design the campaign's desk credits while the round is open, each one a submission the desk
checked on the house's hidden cases against OPA v1.23.0's own outcomes.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this
`LICENSE`), a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the
work goes to the desk, not into this repository.

## Round

- Competition: `desk-spec-rego-20261218` (make.fun, desk/v1) — "Rego in JavaScript desk round: Friday 18 December 2026"
- Window: opens Friday 18 December 2026, 19:00 WIB; closes Friday 25 December 2026, 19:00 WIB
- Campaign: `spec-rego` — OPA v1.23.0's Rego written again in plain JavaScript, one weighted leaf at a time.

## Join

    makefun desk join --campaign spec-rego

Leaves then go to the desk (a pull request against the campaign repository, or `makefun desk submit`) at any
time while the round is open.
