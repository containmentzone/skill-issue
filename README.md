# skill-issue

they told me i had to use this thing so i made it slightly less obnoxious to work with

## Install

### Claude Code

```
/plugin marketplace add containmentzone/skill-issue
/plugin install skill-issue@skill-issue
```

The plugin has no `version` field, so every commit to `main` is a new version. To receive updates automatically, turn on auto-update for this marketplace in `/plugin` under Marketplaces. Otherwise run `/plugin marketplace update skill-issue`.

### Pi

```
pi install git:github.com/containmentzone/skill-issue
```

Add `-l` to install into `.pi/settings.json` for the current project. Run `pi update git:github.com/containmentzone/skill-issue` to pull newer commits from `main`.

### Antigravity

```
agy plugin install https://github.com/containmentzone/skill-issue
```

The command installs the plugin into `~/.gemini/config/plugins/skill-issue`. From a local clone, run `agy plugin install .`.

## Skills

| Skill | Loaded |
|---|---|
| `aura-ground-rules` | automatically, when writing code, comments or commits |
| `go-conventions` | automatically, for Go routing, package layout and dependency choices |
| `go-fiber` | automatically, in Fiber services |
| `go-fx` | automatically, when wiring components with uber fx |
| `go-slog` | automatically, for Go logging |
| `go-testing` | automatically, for Go tests |
| `review-style` | automatically after drafting prose, or via slash command |
| `i-have-adhd` | only via slash command |

Slash commands depend on the client: `/skill-issue:<name>` in Claude Code, `/skill:<name>` in Pi, and `/<name>` in Antigravity.

## Checking changes

```
claude plugin validate .
agy plugin validate .
```

CI runs `claude plugin validate .` on every pull request.
