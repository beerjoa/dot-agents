# Claude Code public settings

Claude Code uses [pstack](https://github.com/cursor/plugins/tree/main/harness/pstack)
with three dedicated [Magpie groups](../magpie/pstack-groups.public.json).
Superpowers is enabled alongside pstack; each keeps its own agent entry points.

## Included settings

- [`settings.public.json`](./settings.public.json) is a partial settings file:
  pstack's marketplace and plugin switch, model aliases, and group compaction settings.
- [`rules/pstack-models.md`](./rules/pstack-models.md) assigns every pstack role to
  a Claude Code alias. Magpie chooses the actual model and reasoning effort.
- [`agents/Explore.md`](./agents/Explore.md) and [`agents/Plan.md`](./agents/Plan.md)
  override the built-in agents and use the dedicated exploration and reasoning groups.
- The other seven definitions in [`agents/`](./agents/) preserve the general worker
  and Superpowers `sp-*` roles with their own Magpie groups. Keep them separate
  from the built-in overrides and pstack's `pstack:poteto-agent` delegate.

| Claude Code alias | Magpie group | Purpose |
| --- | --- | --- |
| `haiku` | `group/pstack-explore` | Luna for bounded lookup, Terra for broad evidence and long requests |
| `sonnet` | `group/pstack-code` | GPT-6.2 Sol for general implementation, Sonnet for tool-heavy integration and alternative implementations |
| `opus` | `group/pstack-reasoning` | GPT-6.2 Sol for analysis and planning, Sonnet for second opinions, Mistral Large 4 for prose, Astra for exceptional cases |

These aliases select groups, not actual Claude model families. The main session's
model is a separate choice and is not changed by the public subset.

## Applying the settings

Start with the [new-machine setup and safe-merge guide](../docs/SETUP.md).
Configure Magpie and provider authentication locally, then recreate the three
reviewed groups from [`pstack-groups.public.json`](../magpie/pstack-groups.public.json)
with `magpie group add`, `magpie group set`, and `magpie group rule add`.
Group members must be exposed before adding rules. Preserve all unrelated groups
and provider settings.

Install pstack and Superpowers in Claude Code:

```text
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
/plugin install superpowers@claude-plugins-official
```

Merge selected keys from `settings.public.json` into `~/.claude/settings.json`.
Do not replace that file. Preserve credentials, gateway address, hooks, permissions,
other plugins, and the main model. Merge `CLAUDE_CODE_MODEL_CAPABILITIES` as a
semicolon-separated map keyed by model ID, preserving other model entries; do not
replace the whole existing string with the three public entries. When Magpie manages the tier mappings, set them
through its CLI too, so a later sync retains the choices:

```sh
magpie claude haiku group/pstack-explore
magpie claude sonnet group/pstack-code
magpie claude opus group/pstack-reasoning
```

Copy `rules/pstack-models.md` to `~/.claude/rules/pstack-models.md`, and merge the
selected Explore and Plan definitions into `~/.claude/agents/`. Keep their names
unchanged to override the built-ins. Start a new Claude Code session to load the
role rule and plugin settings, then use `/pstack:poteto-mode` for a pstack task.

For Superpowers, install the corresponding `sp-*` definitions in `~/.claude/agents/`
and copy the three files from [`commands/`](./commands/) into `~/.claude/commands/`.
Compare any same-name files before replacing them; leave unrelated commands in place.
In a new Claude Code session, use:

- `/start-plan <spec path>` — write, self-review, and commit a plan from an approved design.
- `/start-build <plan path>` — execute an approved plan with task workers and independent reviews.
- `/start-build-native <plan path>` — execute an approved plan in the current session with a final review.

A path may contain spaces. If omitted, the command uses the last approved input
only when it can identify it unambiguously.

If rerunning `/pstack:setup-pstack`, preserve the alias mapping and Jev policy.
The standard setup command offers fixed starting budgets; this configuration
instead lets Jev decide actual effort. `high` in the role file merely keeps
reasoning enabled in requests. It is not a fixed effort for each served model.

## Routing and cost policy

All three groups use `classifier: typesafe/jev-latest`, `effort: auto`,
`routing: order`, and `affinity: turn`. Intent rules choose the first model to try;
other members remain fallback candidates. No member has a fixed effort suffix
or `use-effort` override. Jev selects actual effort within the model's support;
`max` is not automatically selected by the documented auto-effort ladder.

GPT-6.2 Sol handles code analysis, diagnosis, implementation, technical planning,
complex spec/plan review, and high-risk code review. Sonnet handles standard
spec and code review, tool-heavy integration, and second technical opinions.
Terra handles standard patch-and-test work. In `jev-auto`, Haiku leads short
text transformations and Mistral Large 4 leads longer prose and summaries.
GPT-6.3 Astra and Opus are reserved for exceptional risk or demonstrated difficulty.
Terra handles broad discovery in `pstack-explore`, `explore`, and `sp-explorer`;
Sonnet handles factual verification in `pstack-reasoning`. Devin Gemini 4
Hydrogen is an optional fallback. The groups exclude OpenCode Go, Grok,
Antigravity, Zen, and MiniMax M3.1 Flash.

DeepSeek Flash and GLM Flash run through Mistral. GLM Flash is a lower-capability
alternative to GLM-5.3, not an identical model. Ordered fallback handles
unavailable quota and errors; it does not enforce a proactive spending cap.

Different aliases do not guarantee different model families. A strict cross-family
Arena judge requires checking the actual served routes, not just their alias names.
Mixed-group fallback can eventually select a prose-oriented model even after a
technical request's preferred candidates fail. Do not treat that as a high-risk
review passing; inspect the route and report unavailable capability when appropriate.

## Local dependencies and verification

Enable GPT-6.2 Sol and GPT-6.3 Astra in the connected Codex account before applying the
groups.

Check saved groups with `magpie group <id>` and plugin activation with
`claude plugin list`. Short gateway requests should verify both the requested
group and actual served model/effort in Magpie's routing records. A provider
connection test alone does not exercise the intent classifier.

Groups advertise a 350k context. Their effective Claude Code compaction window is
also 350k; Magpie may inherit that from the global setting instead of keeping
identical per-group entries. This does not increase a member model's native window;
long requests can narrow the eligible models or require earlier compaction.

The full local `settings.json`, provider credentials, plugin caches, account
records, routing histories, and backups remain private. The installation and
configuration format was checked with Claude Code 2.1.318 and pstack 0.15.36;
availability of individual model routes depends on the local accounts.
