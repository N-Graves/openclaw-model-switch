# openclaw-model-switch

[![CI](https://github.com/N-Graves/openclaw-model-switch/actions/workflows/ci.yml/badge.svg)](https://github.com/N-Graves/openclaw-model-switch/actions/workflows/ci.yml)

**On-demand model tiering for [OpenClaw](https://docs.openclaw.ai) agents.**

Run your agent fleet on a cheap, fast model by default — then let an agent (or
you) bump a single session up to a stronger model *only* for the work that
needs it, and drop it back down when done. Capability where it matters, without
paying top-tier token/usage costs for everything.

Two tiny, dependency-free Bash scripts:

| Script | What it does |
| ------ | ------------ |
| `model-boost <agent>` | Switch that agent's session to a stronger model (default: `anthropic/claude-opus-4-8`) |
| `model-normal <agent>` | Switch it back to your base model (default: `anthropic/claude-sonnet-4-6`) |

## Why

A good default posture is: **cheap model everywhere, strong model on demand.**
A normal model *fallback* in OpenClaw is failure-only — it kicks in when the
primary errors or is rate-limited, not when a task is hard. These scripts give
you the missing piece: a deliberate, reversible **upgrade/downgrade** an agent
can trigger itself when it recognises a complex task (e.g. writing code), then
undo afterwards.

## How it works

Each script calls one Gateway RPC:

```
openclaw gateway call sessions.patch --params '{"key":"agent:<id>:main","model":"<ref>"}'
```

`sessions.patch` sets a per-session model override. It takes effect from the
agent's **next turn** — the model for an in-flight turn is fixed when that turn
starts — so the pattern is: *recognise complex task → boost → do the work →
normal*.

## Requirements

- OpenClaw with the **gateway running** (tested on `2026.6.6`).
- An `openclaw` CLI with **operator scope** to patch sessions (the default local
  CLI has this).
- `bash`. No other dependencies.

## Install

```bash
git clone https://github.com/N-Graves/openclaw-model-switch.git
install -m 0755 openclaw-model-switch/model-boost  ~/.local/bin/model-boost
install -m 0755 openclaw-model-switch/model-normal ~/.local/bin/model-normal
# (any directory on PATH works; ~/.openclaw/scripts is also a natural home)
```

## Usage

```bash
model-boost forge                                # forge's main session -> Opus
model-normal forge                               # -> back to Sonnet

model-boost forge anthropic/claude-opus-4-8      # explicit model ref
model-boost agent:forge:main                     # full session key

# Set your own defaults for any provider/models:
export OC_BOOST_MODEL="anthropic/claude-opus-4-8"
export OC_BASE_MODEL="anthropic/claude-sonnet-4-6"
```

A bare agent id resolves to `agent:<id>:main`; anything containing `:` is treated
as a full session key.

## Letting an agent escalate itself

Add a short note to the agent's `IDENTITY.md` (or a skill) telling it when to
self-escalate and to revert afterwards. See
[`examples/IDENTITY-snippet.md`](examples/IDENTITY-snippet.md). A coding agent,
for instance:

```markdown
## Model escalation (cheap by default, strong on demand)
You run on a fast/cheap model by default. For a genuinely complex or large build,
escalate, then drop back:
- Before the heavy work:  `model-boost <your-agent-id>`
- When the task is done:   `model-normal <your-agent-id>`
The switch applies from your next turn. Don't leave yourself boosted — revert.
```

Set your base default model for the whole fleet in `openclaw.json` and keep the
boost model in the allowlist — see
[`examples/openclaw-config.json5`](examples/openclaw-config.json5).

## Notes & caveats

- **Next-turn semantics:** boosting mid-turn affects the *following* turn, not
  the current one. For a delegated multi-turn task this is exactly what you want.
- **Revert deliberately.** Nothing auto-reverts; pair every `model-boost` with a
  `model-normal` so a session doesn't stay on the expensive model.
- **Operator scope:** this is a local admin convenience — it patches session
  state via the Gateway. Run it where your trusted `openclaw` CLI runs.
- Works with any provider/model refs OpenClaw supports, not just Anthropic —
  set `OC_BOOST_MODEL` / `OC_BASE_MODEL`.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to report a problem or send a change, and [SECURITY.md](SECURITY.md) for reporting a vulnerability privately. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## License

MIT — see [LICENSE](LICENSE). PRs and ideas welcome.
