# Avidity

Avidity is an experimental [Blood](https://github.com/anomalyco/blood)
library for ranking supplied passages. **Ordinary search is lexical.**
It needs no model, index, filesystem access or network access.

[Fibril](https://github.com/phren0logy/blood-fibril) calls Avidity with
authorized passages and request-local IDs. Avidity orders them before
pagination. Fibril rechecks access and the whole source revision before
showing evidence. The [library](avidity/package.blood) has no dependencies.

Fibril’s optional [local worker](https://github.com/phren0logy/blood-fibril/blob/cc1ebce6c465bec93e65bf74725bf502f7d2117b/lab/worker/package.blood)
and Avidity’s [joint lab](lab/interop/joint/package.blood)
each pin Affinity and Avidity separately. Affinity produces token vectors.
Avidity scores them with MaxSim. You can also supply compatible vectors
from another encoder.
See [how the Blood projects fit together](docs/blood-ecosystem.md).

## Quick start

From the workspace root with [Blood 0.0.26](workspace.blood) and Clang 16+
on your path, run the [lexical examples](avidity/lexical_tests.blood) and
then the [workspace checks](workflow/main.blood).

```sh
blood test avidity/lexical_tests.blood
blood run workflow.main -- verify
```

The examples check that `sink` finds “Sink!” and misses “sinking”. They
also cover a duplicate ID beyond the result limit and a fresh request
after filtering. The workflow checks both packages, runs uncached tests
and lints them. It checks the [recorded worker exchange](workflow/readback.blood)
and [replays the festival experiments](docs/experiments.md#replay-the-lexical-experiments)
in a temporary package. The root workspace has no dependencies to fetch.

## Try lexical search

For a standalone caller, start in a disposable directory outside this
checkout. This example uses a published revision of the library.

```sh
blood new search_demo
cd search_demo
blood pkg add github:phren0logy/blood-avidity@425325bea4d0bc9102f62062579c7acbea3fbea2 --path avidity
```

Replace the generated `main.blood` with this caller. The three invented
passages are the entire selection.

```blood
namespace search_demo

priv fn search(limit: u64) -> Vec<avidity.Hit> fails { avidity.InputError } {
    let passages = [
        avidity.Passage { id: "p1", text: "Sink, sink!" },
        avidity.Passage { id: "p2", text: "The contractor pays to move the sink." },
        avidity.Passage { id: "p3", text: "Sinking floor." }
    ]
    avidity.lexical("move the sink", limit, passages)?
}

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError, avidity.InputError } {
    for h in search(3)? {
        std.sys.Stdio.write_out("${h.id} ${h.score}\n")?
    }
}

test "limit one keeps the best match even when it appears second" {
    let hits = search(1)?
    assert hits.len() == 1 && hits[0].id == "p2" && hits[0].score == 3
}
```

Run `blood test` to check the one-result limit. Then `blood run` prints

```text
p2 3
p1 1
```

[`lexical`](avidity/lib.blood) counts distinct whole query terms after ASCII
case folding and splitting on ASCII whitespace and punctuation. Repeated
words score once. Only positive scores appear, highest first. Equal scores
use ascending bytewise ID order. The limit applies last.

## Handle a miss or refusal

- **No hits.** Keep the selection unchanged. Report that no terms matched
  within that selection. A miss cannot rule out an answer.
- **Stale result.** Keep each ID mapped to its relative source, revision
  and passage range. Discard results if the mapping, scope or access changed.
  Start a new request with freshly authorized passages.
- **Invalid request.** A zero limit, empty ID or duplicate ID rejects the
  whole call. Fix the input and retry. See the [contract](DESIGN.md#lexical-v1-contract).

Follow the [Weftbook rules](docs/weftbook.md) before displaying or sharing
results. Keep drafts and disputed claims out of current answers. A stable
source needs a separate, explicit decision to support a claim of approval.

## Optional reranking and evidence

[`maxsim` and `rerank`](avidity/maxsim.blood) use supplied token vectors.
[Bound the pool](DESIGN.md#supported-opt-in-reranking) before scoring.
Signed scores include zero and negatives. On a vector error, discard the
result and rebuild compatible inputs. Lexical search remains available
as a separate call.

Reranking cannot recover a passage missing from the pool. The lab compares
orders within the first five lexical hits. Fibril’s read-only desktop picker
offers a separate **Local model** action. Its experimental
[worker](CLAIMS.md#scoped-unicode-worker-replay--observed) sees the query
and text of all eligible passages under one tag, even with no lexical match.
It refuses more than eight passages or 4096 bytes of input.

Start the picker with `--worker ABSOLUTE_PATH` and `--notes` grants, then
use Ctrl+Enter on `#tag words` to request Local MaxSim. Fibril checks access
before sending passages, showing results and previewing a source. Enter
requests lexical search. A miss or failure never switches modes automatically.

On [50 invented festival questions](CLAIMS.md#festival-baseline--observed),
lexical search placed 23 targets in the first five. [Changing only the
IDs](CLAIMS.md#expansion-cost-and-id-sensitivity--observed) moved that
count between 22 and 32.

On [12 invented repair questions](CLAIMS.md#first-model-trial), MaxSim
reranking raised first-place matches from **7 to 10**. The lexical pool
missed two targets, which reranking could not recover. All six unanswered
controls returned results. An independent custodian graded the rankings,
but the judgments were already public and the ranking team had received
them. This small trial leaves lexical search as the default.

Use the [experiment guide](docs/experiments.md) to replay development
results and test grader refusals. The [upstream comparison](CLAIMS.md#independent-final-row-scoring--observed)
covers one input pair.

## License

[MIT](LICENSE) © 2026 Andrew Nanton. The bundled Blood skill has its
[own MIT notice](.agents/skills/blood/LICENSE).
