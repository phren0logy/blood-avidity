# Avidity evidence

Local changes over `562e875a15eba959f5fae6f300272cd4c16263fa`, Blood
0.0.26 (#9278c48e, store #33f2e756). Run `blood run workflow.main -- verify`.
Observed 18 uncached tests passed, check passed and zero lint findings.

## Lexical retrieval · observed

Given identical authorized text, query, unique opaque IDs and positive limit,
ordering should depend only on distinct matching terms and bytewise ID.
The [lexical tests](avidity/lexical_tests.blood) check all six orders of
three passages at limits 1–3 against literal answers. Other examples exercise
invalid requests, a maximum u64 limit, filtered and reused IDs, UTF-8 and
tag-like IDs. The [ranker](avidity/lib.blood) has no service requirements
and the package declares no capabilities. Eligibility, stale replies and
revocation require caller tests. These examples provide no general proof,
retrieval-quality estimate or latency bound.

The disposable lexical handoff passed 11 tests. Its SHA256SUMS digest was
`e1ee691327269e4767996998765d0b389388b53521049d4eb8a3a9836ebf8035`.
The library and manifest remain identical. A subsequent test checks tag-like
IDs and prefixes. The disposable run used no published dependency.

## Signed scoring · observed

Assume the producer identifies the encoder pair truthfully. For compatible
finite unit rows, each query row contributes its best signed document dot.
[Independent tests](avidity/maxsim_tests.blood) cover the [shared values](DESIGN.md#signed-maxsim-v1),
asymmetric revisions, truncation, invalid inputs and exact widened products.
The f32 encodings of 0.6 and 0.8 give squared norm
(10066330² + 13421773²) / 2⁴⁸. Rounding the products to f32 loses that result.

## Disposable interoperability · observed

The [joint tests](lab/axes_tests.blood) passed in a disposable Blood 0.0.26
workspace with copies of affinity, avidity and the Avidity workflow plus a
joint library with both libraries as workspace test dependencies. Copy the
test into that library and run the same workflow. Check passed, all 32 tests
ran uncached and lint returned zero findings. This lab is outside the normal
workspace. No production dependency or lock was added.

The adapter constructs Affinity Matrix and Embedding values, translates role
variants, copies borrowed components, positions and strings into Avidity
Tokens and preserves truncation. It exercises the real scorer and validation
on both sides. The axes scores were 2, 1 and −1. A second width-four fixture
gave maxima 0.5, 0.5 and −0.5, summing to 0.5. The last query row alone
scored −0.5. Changing the space failed even with equal revisions.

| Source | Git blob |
| --- | --- |
| affinity/lib.blood | 6c7d4487ce913b994bb8d6133f0b13bb61577408 |
| affinity/embedding.blood | cec888eb53f478b220bb9bcd8cc1a0fb7ce530e7 |
| avidity/lib.blood | fa72351155a2158da0fc1dc94a72039edc029cce |
| avidity/maxsim.blood | 2db772587cb5ab12d9dc75569e7326416ebe5dd3 |
| avidity/lexical_tests.blood | 1ee60abf30daf69abc56153613a3d7bea38775a3 |
| avidity/maxsim_tests.blood | 83918e6b7a3eca9bcd46427e0a027939298a0e6f |
| lab/axes_tests.blood | b3192eb8513fa7de3c0b3a1cc2ea8c5938e58f46 |

Open gaps include zero-copy integration, model parity, real workload costs,
a pinned joint build, arbitrary-input proofs and longer generated campaigns.
No state machine is introduced. Blood Oath was unavailable on PATH.

### Independent arithmetic and copy bound

The remote fixture designer reported a Python cross-check. It is excluded
from the evidence and dependencies. We re-derived the oracle by hand and
ran both suites uncached with `blood test --engine native` (18 and 32 passes).
For the first query row, half the document coordinate sums yields
(0, 0.5, 0.5). The second selects the first coordinate (0.5, −0.5, 0).
The third negates the last coordinate (−0.5, −0.5, −1). Taking column
maxima instead would give 1.5. For the precision case, let N = 2²⁴.
The integer numerators are (3N + 2)/5 and (4N + 1)/5. Squaring and
adding gives N² + (4N + 1)/5, hence exactly 1 + 13421773 / 2⁴⁸.

For r rows of width w the adapter materializes 4rw bytes of f32 values and
8r bytes of u64 positions per input, plus logical string lengths for revision
and space. At width two this is 45 logical bytes for the axes query and
45 or 29 for a document, giving 90 or 74 per pair if adapted once each.
This counts payload, excluding headers, allocator capacity and any sharing
of string storage. It is neither measured peak memory nor a timing result.
The fixture copies borrowed slices into owned Tokens and repeats validation.
Scoring borrows Tokens, so callers can reuse the adapted query within one
request. Borrowing slices directly could avoid the vector copies but would
require a coordinated interface decision. No interface change is proposed.

### Fibril consumer handoff · reported observation

Fibril verified the lexical-v1 snapshot hashes and reported 51/51 uncached
joint tests, eight VM seeds, lint and build passing. The real ranker passed
the kitchen session, shared literal cases, replay, stale hit rejection and
duplicate headings. These are consumer-reported results for the disposable
snapshot. A published dependency pin and fresh frozen fetch remain open.
