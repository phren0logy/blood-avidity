---
name: avidity-blood
description: Use when changing ranking or evaluating search results.
---

# Working on Avidity

Read the [ranking design](../../../DESIGN.md) and [scope](../../../docs/weftbook.md).
Rank only supplied candidates. Keep file access, permissions and model
loading outside this library. Compare results with independently worked
examples, including ties. If the candidate set is incomplete, report the
scope and avoid claiming complete coverage.

Follow [project instructions](../../../AGENTS.md) for the installed Blood
skill and verification steps. This guide grants no access.

Use the target workspace's `workspace.blood` pin. Check `blood --version`
and read the matching installed release skill after verifying its `.version`.
Leave overrides and host defaults alone. Change pins only for an explicit
upgrade following [project instructions](../../../AGENTS.md).
Check both the root and `lab/interop`.
