# decision-brief

A skill that turns a pending decision into a decision brief you can act on. The brief leads with the ask and a recommendation, then gives the context, a concrete scenario, a visual, a graded evidence register, a decision matrix and an expert panel with a dissenter. Claude sizes the brief to how much the decision matters: Light, Standard or Deep.

The plugin holds three skills. `decision-brief` writes the brief and hands gathering to `decision-evidence` and recording to `decision-record`. Each of the two also works alone, for example to re-check an evidence register or to record a decision made in a meeting.

Ask "brief me on …", "help me decide …", "should we …" or "decision brief". The skill works with no setup. An optional `decision-brief-profile.md` in your project adds your organisation's rules: who decides, locale, sources, tripwires and channels.

| Part | Where |
|---|---|
| The brief: tiers, format, matrix, panel, visuals | [`skills/decision-brief/SKILL.md`](skills/decision-brief/SKILL.md) |
| Evidence: earlier decisions, gathering, register, grading | [`skills/decision-evidence/SKILL.md`](skills/decision-evidence/SKILL.md) |
| Recording: index row, record, next steps, outcome review | [`skills/decision-record/SKILL.md`](skills/decision-record/SKILL.md) |
| Starter profile (4 sections) | [`skills/decision-brief/assets/profile-starter.md`](skills/decision-brief/assets/profile-starter.md) |
| Full example profile (fictional bakery) | [`skills/decision-brief/assets/example-profile/`](skills/decision-brief/assets/example-profile/) |

Install steps for every channel, a worked example and the profile guide are in the [repository README](https://github.com/andreaspitzer/decision-brief#readme).

Licence: MIT.
