# Avidity handoff

The verified baseline is `62689e7`. The [workflow](README.md#verification)
now checks that the disposable replay uses the same compiler as the
workspace. Both launch methods passed on Blood 0.0.27 (`b574eb11`).
Removing the disposable pin in a test copy selected 0.0.28 and stopped
verification before the replay tests.

## Selection and cancellation

The [latest picker check](CLAIMS.md#tied-sources-after-cancellation--observed)
used Fibril `9361523` with Avidity `92f407c`. Both ranking source files
are identical at `62689e7`. Two tagged notes tied on identical text after
LF and CRLF headings. Selecting the second opened `b.md [5..16)`.
The untagged copy stayed out of the request. A tag change invalidated the
selection. Reopening only `b.md` made it first with the same byte range.

The MemFs test injected late completions after cancellation. They left
the replacement request and the reopened preview intact. Revocation
blocked readback. Live process termination and desktop interaction
remain outside this test.

Fibril resolves [word hits](https://github.com/phren0logy/blood-fibril/blob/9361523c1918691787e7e13082f8578b55659aa2/fibril/search.blood#L120-L143)
and [model hits](https://github.com/phren0logy/blood-fibril/blob/9361523c1918691787e7e13082f8578b55659aa2/fibril/rerank.blood#L43-L60)
by request-local ID. It keeps the source range and rechecks access before
preview. Scanner offsets address temporary text. Matrix indices address
vectors. Neither those indices nor Affinity token positions supply source
byte offsets.

## Verification and limits

The export excluding the sealed repair fixture passed 56 workspace tests,
43 replay tests, lint and seven festival report comparisons. The separate
interop suite previously passed 30 tests.

Oath 0.7.5 matches Blood 0.0.27 and BIR 33, but the compiler hashes differ.
The [matrix certificate](CLAIMS.md#matrix-index-arithmetic) replayed at
`fb223fe` under explicit bounds. Only `unicode_separator` passed local
safety verification. Ten [source checks](CLAIMS.md#blood-oath) remain
inconclusive, including scanner slices and matrix reads. Keep runtime
validation. Clang 23.1.5 also warns about higher optimization levels.

## Restart

1. Check `git status -sb`, fetch origin and compare main before editing.
   Read [AGENTS.md](AGENTS.md) and [DESIGN.md](DESIGN.md).
2. Confirm `blood --version` matches each workspace pin here and in
   `lab/interop`. Read the matching installed skill and keep both locks.
3. Run `blood pkg fetch --frozen` in each workspace after filling any
   missing cache from the lock. Run [the pinned verification workflow](README.md#verification)
   at the root and `blood check && blood test && blood lint` in the lab.
4. Keep private artifacts local. Do not repeat completed evaluations,
   access sealed material or run inference without separate authorization.

Use a tracked export excluding `avidity/repair_reserve_tests.blood` for
these checks. No live session or model operation is needed.
