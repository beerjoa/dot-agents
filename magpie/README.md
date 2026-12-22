# Magpie public settings

Magpie routes every agent's model through providers and routing groups.

## Included settings

[`providers.public.json`](./providers.public.json) contains a reviewed subset of
the source user's routing configuration, not upstream factory defaults:

- Ten routing groups: `jev-auto` plus nine subagent roles (`worker`,
  `sp-worker`, `sp-worker-pro`, `sp-code-review`, `sp-debug`, `sp-explorer`,
  `sp-spec-review`, `explore`, `plan`).
- For each group: member models in order, `routing`/`affinity` behavior, routing
  rules (token thresholds and intent matchers), the `typesafe/jev-latest`
  classifier, and reasoning effort.
- `jev-auto` is the interactive main-session route. The other nine preserve
  separate Claude Code, Superpowers `sp-*`, and general worker entry points.
  Keep these group IDs even where their current routing definitions overlap.
  Pstack uses the separate groups below.

[`pstack-groups.public.json`](./pstack-groups.public.json) adds three independent
Jev-routed groups for [Claude Code with pstack](../claude/README.md):

- `pstack-explore`: Codex Luna for bounded lookup, Codex Terra for broad
  evidence gathering and requests at 250k tokens or more.
- `pstack-code`: GPT-6.2 Sol for general implementation, Claude Sonnet for
  tool-heavy integration and alternative implementations, plus focused routes
  through Haiku, Mistral DeepSeek Flash, and GLM.
- `pstack-reasoning`: GPT-6.2 Sol for technical analysis, diagnosis, and ordinary
  planning, Sonnet for a second technical perspective and factual checking, and
  Mistral Large 4 for prose. Exceptional cases use GPT-6.3 Astra, with Opus
  among the alternatives.

All three advertise a 350k context, use automatic Jev effort, select available
quota with smart routing, and keep affinity within a turn.
No member effort is pinned. The exported groups exclude OpenCode Go, Grok,
Antigravity, OpenCode Zen, and MiniMax M3.1 Flash. Terra also handles broad
read-only discovery in `explore` and `sp-explorer`.

Sol 6.2 handles complex spec/plan reviews, technical planning, high-risk code
review, diagnosis, and implementation. Sonnet handles standard spec and code
review. Astra 6.3 handles exceptional implementation, debugging, and reasoning
cases. `jev-auto` uses Haiku first for short text transformations and Mistral
Large 4 first for longer prose and summaries.

All DeepSeek Flash and GLM Flash group routes use Mistral. Rule alternatives
provide coverage when a provider has no ready quota or fails; they do not
configure a proactive low-quota threshold. GLM Flash is a lower-capability
alternative to GLM-5.3, not the same model.

The configuration files are independent partial subsets; merge selected groups
by ID, never replace the local provider configuration with either file.

Devin is not included in this public routing set because its subscription was
canceled. Re-add its members and rule alternatives only after confirming an
active subscription and current allowance.

Benchmark basis (2026-12-16): [Artificial Analysis](https://artificialanalysis.ai/models)
Intelligence Index v5.0.2 reports Opus 5.5 59 (max), Sol 57 (max), and
Sonnet 5.5 55 (max). These are scores at the stated effort settings, not
measurements of Jev's auto routing. Only models exposed by the configured
Magpie providers were eligible for this update.

Model and provider names in routing targets are included intentionally.
Provider connections and authentication are excluded.

## Applying the settings

Start with the [new-machine setup and safe-merge guide](../docs/SETUP.md).
Magpie has no JSON import for groups: review the public file and recreate
selected groups with the CLI (`magpie group add`, `magpie group set`,
`magpie group rule add`; see `magpie group --help` and
`magpie group rule --help`).

This file is a **partial configuration**, not a replacement for
`~/.config/magpie/providers.json`. Set up Magpie and its providers first, then
recreate only the groups you need. Preserve your provider and account
configuration. Verify that the target models are available to your own
accounts; the public subset does not configure those connections or guarantee
model availability.

Recreate order matters: rules reference member models, so add members first,
then rules. A rule's `more` list contains its ordered alternatives; recreate it
with `use=<primary>,<fallback>,...` in `magpie group rule add`. Group ids referenced
by the Claude Code agents must match (`group/jev-auto`, `group/worker`, and so on;
see [claude](../claude/README.md)).

These groups do not require a Go account. When replacing older definitions,
remove the old Go members and rule alternatives rather than appending the new
routes alongside them.

## Publication boundary

The public subset excludes:

- Provider connections, API keys and key pools, OAuth credentials, account
  state, provider catalogs, picked/disabled-model lists, and provider-level fallback settings.
- Machine state: applied fingerprints, timestamps, affinity, quotas and usage
  history, client shapes, routing logs, caches, backups, and runtime data.

The original local configuration is preserved. Recheck future additions before
expanding this directory.
