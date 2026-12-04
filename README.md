# skill-issue

they told me i had to use this thing so i made it slightly less obnoxious to work with

## Install

```
/plugin marketplace add containmentzone/skill-issue
/plugin install skill-issue@skill-issue
```

The plugin has no `version` field, so every commit to `main` is a new version. To receive updates automatically, turn on auto-update for this marketplace in `/plugin` under Marketplaces. Otherwise run `/plugin marketplace update skill-issue`.

## Skills

| Skill | Loaded |
|---|---|
| `aura-ground-rules` | automatically, when writing code, comments or commits |
| `go-conventions` | automatically, for Go routing, package layout and dependency choices |
| `go-fiber` | automatically, in Fiber services |
| `go-fx` | automatically, when wiring components with uber fx |
| `go-slog` | automatically, for Go logging |
| `go-testing` | automatically, for Go tests |
| `review-style` | automatically after drafting prose, or `/skill-issue:review-style` |
| `i-have-adhd` | only via `/skill-issue:i-have-adhd` |

## Checking changes

```
claude plugin validate .
```

CI runs the same check on every pull request.
