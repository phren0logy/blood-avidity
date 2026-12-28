This is a Blood workspace (`workspace.blood` lists member packages).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

Read the [pinned Blood skill](.agents/skills/blood/SKILL.md) before editing
code. Prefer the installed compiler's guide if upstream guidance differs.
Use idiomatic Blood for implementation, tests, dependencies and automation.
Check the standard library and first-party packages first.

Start new projects with `blood new`. Pin the compiler, include its complete
`share/skill` under `.agents/skills/blood/` with the upstream license and add
these conventions to the generated AGENTS.md. Consult `blood guide upgrading`
and use Blood's upgrade tooling when changing the pin. Refresh the skill too.

Keep ranking independent of filesystem, network, app state and grants.
Use invented passages, disposable data and independent expected results.
Start fresh after model changes. Avoid migrations and compatibility shims.
Add named regressions. Use verify for finite models, Blood Oath for supported
contracts and Coag for extended campaigns with compatible toolchains.
Run `blood run workflow.main -- verify` at the workspace root before finishing.
