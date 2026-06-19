# Example: agent self-escalation snippet

Drop a section like this into an agent's `IDENTITY.md` so the agent knows it can
upgrade its own model for hard tasks and must drop back afterwards. Replace
`<your-agent-id>` with the agent's gateway id (e.g. `forge`).

```markdown
## Model escalation (cheap by default, strong on demand)

You run on a fast/cheap model by default. For a genuinely complex or large task
(e.g. non-trivial implementation, refactors, architecture), escalate yourself,
then drop back when done:

- Before the heavy work:  `model-boost <your-agent-id>`
- When the task is finished:  `model-normal <your-agent-id>`

The switch applies from your **next turn** (not mid-turn). Stay on the default
for small edits and routine work. Always revert when the complex task is done —
don't leave yourself on the expensive model.
```

Notes:
- The agent invokes these through its normal shell/exec tool.
- If your agents are exec'd with `OPENCLAW_MCP_AGENT_ID` set, the scripts will
  auto-target the calling agent and you can drop the id argument. Passing the id
  explicitly always works and is the reliable default.
