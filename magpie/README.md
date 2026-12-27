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
- `pstack-reasoning`: Sonnet 5.6 leads ordinary analysis, diagnosis, planning,
  review, and factual checks. Opus 5.6 leads exceptional risk assessments,
  Astra leads difficult formal reasoning and prose tasks. For writing,
  translation, and summarization, Jev identifies the intent and Magpie tries
  GPT-6.3 Astra, Claude Opus 5.6, GPT-6.2 Sol, then Claude Sonnet 5.6.
  This order comes from a blind Jev evaluation of three Korean tasks per
  model, averaging accuracy, style, and instruction following equally.
  The mean scores out of 4 were 3.634, 3.580, 3.567, and 3.566 respectively.

All 13 groups use `routing: order`, automatic Jev effort, and turn affinity.
A matching rule sets the first model and its ordered alternatives. The three
Pstack groups advertise a 350k context.
No member effort is pinned. The exported groups exclude OpenCode Go, Grok,
Antigravity, OpenCode Zen, and MiniMax M3.1 Flash. Terra also handles broad
read-only discovery in `explore` and `sp-explorer`.

Sonnet 5.6 leads analysis and planning in `jev-auto`, complex spec reviews,
high-risk code reviews, and general root-cause diagnosis. Opus 5.6 leads
high-stakes architecture planning and the most demanding spec audits, with
Astra 6.3 next. GPT models lead implementation and the 250k-token rules.
`jev-auto` uses Haiku first for short text transformations and Mistral Large 4
first for longer prose and summaries.

All DeepSeek Flash and GLM Flash group routes use Mistral. Rule alternatives
provide coverage when a provider has no ready quota or fails; they do not
configure a proactive low-quota threshold. GLM Flash is a lower-capability
alternative to GLM-5.3, not the same model.

The configuration files are independent partial subsets; merge selected groups
by ID, never replace the local provider configuration with either file.

The public groups exclude Devin.

[Artificial Analysis](https://artificialanalysis.ai/models) reported the
following results on 2026-12-26. Costs are USD per Intelligence Index task
at high effort. The coding scores use max effort. Jev selects effort per turn.

| Model | Intelligence Index v5.1.1 (high) | Cost (high) | FrontierCode-AA 2.0 (max) | Terminal-Bench 4.1 (max) |
| --- | ---: | ---: | ---: | ---: |
| Claude Opus 5.6 | 59 | $2.20 | 51% | 74% |
| GPT-6.3 Astra | 58 | $2.39 | 48% | 66% |
| Claude Sonnet 5.6 | 54 | $1.42 | 49% | 63% |
| GPT-6.2 Sol | 48 | $0.65 | 44% | 60% |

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
