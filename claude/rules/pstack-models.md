# pstack model configuration
# budget: Jev (auto)
# Claude Code aliases select Magpie groups; they do not name the model actually served.
# haiku -> group/pstack-explore; sonnet -> group/pstack-code; opus -> group/pstack-reasoning.
# The request uses high to keep reasoning enabled. Magpie's effort=auto classifier chooses
# the actual per-turn reasoning effort, mapped to the selected model's supported levels.
# Do not pin member-model effort, force max, or replace a role's alias with inherit-parent.

feature, refactoring: sonnet high
bug-fix: sonnet high
perf-issue: sonnet high
hillclimb: sonnet high
judgment and prose: opus high
hardest tasks: opus high
how explorer: haiku high
how explainer: opus high
why investigators: haiku high
why synthesizer: opus high
reflect tooling: sonnet high
reflect judgment, divergent, synthesizer: opus high
arena runners: sonnet high, opus high
arena cross-judge pool: opus high, sonnet high
swarm workers: sonnet high
architect runners: opus high, sonnet high
interrogate reviewers: opus high, sonnet high

## Routing constraints

- Use pstack's Claude Code adapter. Do not pass group IDs directly as the Agent tool's model argument.
- Explore uses Codex Luna for bounded lookups and Codex Terra for broad evidence gathering and requests at or above 250k tokens. Escalate difficult causal analysis to the reasoning role.
- Sonnet 5.6 leads code analysis, diagnosis, planning, reviews, alternative implementations, and tool-heavy integration. Opus 5.6 leads exceptional risk assessments. GPT-6.3 Astra leads difficult formal reasoning. GPT-6.2 Sol leads general implementation and Terra handles standard patch-and-test work. For writing, translation, and summarization in pstack-reasoning, Jev identifies the intent and Magpie tries GPT-6.3 Astra, Claude Opus 5.6, GPT-6.2 Sol, then Claude Sonnet 5.6.
- Model-family diversity is not guaranteed by different aliases: two groups can select the same model, and each group contains multiple families.
- Do not claim a cross-family judge ran unless the actual served models and their families are known. Skip that judge when its family requirement cannot be established.
- Mixed-group fallback may reach any ready member, including prose-oriented models after technical members fail. A successful response is not proof that the required technical capability was available; check the served route before accepting a high-risk review.
- The parent controls delegation count. Explicit fan-out or panel instructions determine how many agents run; the role configuration does not authorize extra agents by itself.
