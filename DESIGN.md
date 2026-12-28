# Avidity design and implementation handoff

**Status** · The scaffold tests score ordering and tie-breaking. The ranking
API below is proposed. The next deliverable is a deterministic lexical search
over a slice of passages, usable without a checkout of Fibril.

## One call from the picker

A user asks Fibril who pays to move the sink. Fibril selects current passages
that the user may read, applies the chosen tag filter and assigns temporary
IDs. Avidity ranks the supplied text. Fibril checks the results against the
current request and resolves each ID back to the original section.

The caller might supply only a passage about tile. In that case a query for
`sink` must return an empty list even if an earlier request contained the
answer. Each call starts with exactly the evidence it receives.

## Proposed v1 contract

Follow the [Fibril acceptance examples](https://github.com/phren0logy/blood-fibril/blob/4961d81/DESIGN.md#shared-acceptance-examples).
Keep the interface small enough to test with ordinary Blood values. The
names below are working names. No serialization or separate process is needed.

| Value | Meaning |
| --- | --- |
| Passage | Nonempty opaque string ID unique within this call and borrowed text |
| Request | Query string, positive result limit and borrowed passages |
| Hit | Owned passage ID, positive score and typed match reason, initially lexical |
| Outcome | Ordered vector of hits or an explicit typed input error |

Validate the request before scoring. Reject zero limits and empty or duplicate
IDs, including duplicates beyond the requested result count. Never return a
partial answer for invalid input. Valid empty collections, queries with no
searchable terms and passages with no matches produce no hits. A limit larger
than the collection is safe. Allocate in proportion to actual data.

Return each matching ID at most once. Sort by descending score and break ties
by ascending bytewise ID order. Apply the limit last. IDs are opaque, so
`p10` precedes `p2` on a tie. Scores only compare passages in one request.
Return no text, paths, credentials or queries in hits, errors or logs.

### Responsibilities at the call site

- **Fibril before the call** resolves identities, selects authorized sources,
  checks lifecycle, intersects tag membership, splits text into passages and
  keeps a request-local mapping to source revisions and precise locations.
- **Avidity** accepts only values. Keep the ranking path free of filesystem,
  network, process, clock and environment capabilities. Retain no references
  across calls. The workflow package alone runs compiler commands.
- **Fibril after the call** rejects stale or malformed responses and rechecks
  access before display and disclosure. It owns cancellation, previews,
  attribution and tag edits. Search failure leaves the tag catalogue usable.

If permissions change while scoring, the caller discards the old result.
Avidity cannot infer revocation from an ID. Reusing an ID on the next call
must be safe.

## First lexical baseline

Start with a full scan. Split query and passage text on ASCII whitespace and
punctuation, fold ASCII uppercase to lowercase and keep other UTF-8 characters
intact. Document the limits of this baseline for multilingual text. Compare
complete terms so that `sink` misses `sinking`. Score one point per **distinct**
query term present in a passage. Ignore repeated words on either side. Omit
zero scores. A lexical reason means at least one term matched.

For the query `move the sink`, “The contractor pays to move the sink.” scores
three and “Sink, sink!” scores one. This deliberately simple rule can overvalue
common words. Save counterexamples for evaluation before changing the scorer.

## Acceptance tests

Keep literal fixtures in this repository so either project can advance
independently. The first three cases also appear in Fibril's design.

| Query and limit | Passages in input order | Expected hits in order |
| --- | --- | --- |
| `sink`, 2 | p1 “sink”, p2 “tile” | p1 with score 1 and lexical reason |
| `sink`, 1 | p3 “sink”, p1 “sink” | p1 with score 1 |
| `sink`, 2 | p2 “tile” alone after filtering | Empty |
| `SINK sink`, 3 | p1 “sink!”, p2 “sinking”, p3 “sink sink” | p1 then p3, both 1 |
| `move sink`, 2 | p1 “sink”, p3 “move sink”, p2 “move” | p3 with 2, then p1 with 1 |
| `sink`, 1 | p1 “sink”, p1 “tile” | Duplicate ID error |

Test an empty query, punctuation only, non-ASCII terms, zero limit, empty ID
and a second call with the same ID and different text. Use hand-written
expected results. Fibril tests invalid returned IDs and delayed revocation
with a scripted ranker. Those faults require caller state.

Explore small collections with Blood's verify package. Check that permutations
preserve results, smaller limits give prefixes, unrelated passages never
appear and every hit belongs to the input. Record the exact bounds. Use
Blood Oath for supported pure contracts with proof replay and a deliberately
broken control. Use Coag for longer input campaigns when compatible with the
pin. Keep minimized regressions runnable with ordinary Blood tests.

## Implementation sequence

1. **Next thread** · In `avidity/lib.blood`, introduce passage, hit, reason and
   error types. Write the table cases first. Implement validation, term
   matching, ordering and truncation. Keep the existing ordering tests.
   Run `blood run workflow.main -- verify` from the workspace root.
2. **Integration** · Agree on exported Blood signatures with Fibril. Pin a
   tested Avidity revision there. Run the kitchen session through the actual
   library, including an untagged note, a reference-only PDF and revocation.
   Keep both repositories independently testable.
3. **Measurement** · Freeze judged questions and expected source IDs before
   tuning. Record top-five source recall, cold and warm latency, peak memory
   and corpus size. Fibril maps passage hits to distinct sources for evaluation.
   Compare any faster implementation with the full scan on identical inputs.
4. **Optional semantic research** · Evaluate token-level late interaction
   first on tiny invented vectors. For each query token take its best document
   token similarity and sum those maxima. Check against hand-computed scores.
   Investigate Perplexity Late 0.6B on CPU before GPU acceleration or 9B
   document encoding. Require independent numerical fixtures before claiming
   model parity. Keep model weights and downloads out of normal verification.

A proposed adoption gate for semantic ranking is a gain of at least ten
percentage points in top-five source recall on at least 50 held-out
paraphrased questions, with no additional disclosure or lifecycle errors.
Measure cost alongside quality. Keep lexical retrieval available offline.
Any future index must be disposable and must preserve the same request
isolation as the full scan.
