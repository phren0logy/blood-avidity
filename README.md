# Avidity

Avidity is an experimental passage ranking library written in
[Blood](https://github.com/anomalyco/blood). Its first consumer is
[Fibril](https://github.com/phren0logy/blood-fibril), a local tag catalogue
and search picker.

Avidity can search text without a model and rerank candidates using
caller-supplied token vectors. Fibril decides which passages the user may
read and displays the results. Avidity ranks only those passages.
[Affinity](https://github.com/phren0logy/blood-affinity) can load a model
and supply vectors for the optional reranking step.

See the [Weftbook integration rules](docs/weftbook.md) before passing results
to another person, tool or device.

## What works today

- [`lexical`](avidity/lib.blood) counts distinct query terms present in
  each passage. It returns positive matches in descending score order,
  breaking ties by ascending bytewise ID. Repeating a word adds no points.
- [`maxsim` and `rerank`](avidity/maxsim.blood) score one document or a
  bounded pool. For each query token, MaxSim finds its best document token
  match and sums those scores. Negative matches count.
- The [integration tests](lab/interop/joint/axes.blood) exercise
  Affinity tokenization and projection with invented vectors. They verify
  the winning document and rejection of incompatible embeddings. The
  [trial evaluator](lab/interop/joint/trial.blood) separately checks
  whether retrieval found the target and whether reranking moved it up.

## What the experiments showed

On [50 invented festival questions](lab/festival.csv) over 25 passages,
lexical search placed the labeled passage first **12 times** and in the
first five **23 times** using the original IDs. Of the 27 misses at five,
15 tied at the cutoff but lost on ID order, six scored lower and six
shared no terms with the query.

Changing only the IDs in [25 rotations](lab/rotations.csv) moved the
top-five count between 22 and 32. Including every passage tied at fifth
covered 38 questions in every rotation, sometimes requiring more than
five results. On [nine separate unanswered questions](avidity/recall_tests.blood),
lexical search offered matches for all nine. A match alone is weak
evidence that a passage answers the question.

**Reranking can only recover passages in its candidate pool.** Even
keeping every positive lexical match left six festival targets out.
The [held-out trial](DESIGN.md#first-independently-judged-model-trial--proposed-protocol)
will compare ordering within the same pool of up to five candidates and separately
measure a full-pool ranking. The 12 repair questions and six controls
remain unscored pending independent model checks and a joint revision
freeze. The small CPU exercise below cannot establish general relevance gains.

See the [design](DESIGN.md) and [verification evidence](CLAIMS.md) for
the scoring contracts, performance measurements and rejected experiments.

See [How the phren0logy Blood projects fit together](docs/blood-ecosystem.md)
for independent uses and planned integrations.

## Try lexical search

With Blood 0.0.26 and Clang, create a disposable caller outside this
checkout. The package lives in the repository's `avidity` subdirectory.

```sh
blood new search_demo
cd search_demo
blood pkg add github:phren0logy/blood-avidity@425325bea4d0bc9102f62062579c7acbea3fbea2 --path avidity
```

These invented passages form the entire selected scope. In an application,
keep the mapping from each ID to the relative source, whole-file revision
and passage range outside Avidity. Recheck it before displaying source text.

Replace the generated `main.blood` with this example.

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

Run `blood test` to check the one-result limit, then `blood run` to print
each matching passage ID and its score.

```text
p2 3
p1 1
```

The first result matches all three distinct terms. Repeating “sink” earns
one point, and “sinking” misses because the match must be a whole term.
The tokenizer folds ASCII case and splits on ASCII whitespace and
punctuation. It leaves non-ASCII case and Unicode normalization unchanged.
The caller needs output access to print these rows. Avidity itself
requires no capabilities, model files or index.

## Rerank a bounded candidate pool

Use `lexical` with a wider limit than the number of results to display,
or supply another bounded pool of currently authorized documents. Match
each eligible ID to its document vectors, then call
`rerank(query: TokenView, limit: u64, candidates: [Candidate])`.
[The batch example](avidity/maxsim_tests.blood) borrows ID strings and
document storage for the call. The caller owns their alignment and lifetime.

Avidity checks the query, every ID and every document before scoring.
Zero limits, empty or duplicate IDs and invalid vectors fail the whole
request with InputError or VectorError. A valid empty pool returns no hits.
Each MaxSimHit owns its ID and carries a signed f64 score. Scores sort
descending, including zero and negatives, then by ascending bytewise ID.
Only the final order is truncated. No lexical scores are mixed in.

## Verify locally

Use Blood 0.0.26 and Clang. From the workspace root, run

```sh
blood run workflow.main -- verify
```

This checks the workspace, runs uncached tests and lints both packages.
The library has no executable entry point. Tests use invented data.
The root has no package dependencies or lockfile. It needs no package fetch.

## Optional Affinity integration

The [joint lab](lab/interop/joint/axes.blood) checks two published
revisions. Its [lock](lab/interop/package.lock) includes Affinity and regex
only in this lab. Root verification stays independent.
On a cold cache, ordinary fetch obtains the provenance receipts needed by
frozen fetch. Stop if the tracked lock changes. If you set `BLOOD_DB`,
use a separate store for the lab because each store belongs to one workspace.

```sh
cd lab/interop
blood pkg fetch && git diff --exit-code HEAD -- package.lock && blood pkg fetch --frozen
blood check
BLOOD_NO_VERDICT_CACHE=1 blood test
BLOOD_NO_VERDICT_CACHE=1 blood test --engine vm
blood lint
```

When changing either [pin](lab/interop/joint/package.blood), regenerate the
lab lock with `blood pkg lock` and repeat the checks in a fresh clone.

### Time ranking without a model

From `lab/interop`, run the [two-document timing case](CLAIMS.md#two-full-documents--sampled)
with synthetic vectors. It needs no tokenizer or weights. The output gives
elapsed nanoseconds for one validated rerank of both documents.

```sh
mkdir -p .blood
blood build joint.main --opt 1 -o .blood/paraphrases
BLOOD_THREADS=4 nice -n 19 .blood/paraphrases window
```

### Replay the Unicode worker check

From `lab/interop`, use the cached `tokenizer.json` at the path below.
This [replay](CLAIMS.md#scoped-unicode-worker-replay--observed) checks the
recorded scoped requests, scores and previews, then counts tokens for an
exactly 4096-byte request. It loads no weights and runs no inference.

```sh
mkdir -p .blood
blood build joint.main --opt 1 -o .blood/paraphrases
.blood/paraphrases unicode
```

### Optional real CPU exercise

The [native program](lab/interop/joint/main.blood) uses three invented ASCII
queries and 12 notes. It reranks the lexical candidates and separately
searches the complete set of 12. The latter is an explicitly supplied
scope. An empty lexical result never grants access to more documents.

Run only with authorized local copies of `tokenizer.json`,
`model.safetensors` and `1_Dense/model.safetensors` under
`$HOME/.cache/blood-affinity/7bba8e7cf2075dec747fa8557f41eb90e70361ed/`.
Affinity checks all three files before encoding. The program downloads
nothing and reports errors instead of substituting lexical results.
The regular lab tests need none of these files.

The optional encoder applies Unicode 9 NFC. Before ranking, the program
checks both spellings of “café” in both roles and rejects the previous
embedding space. Recreate disposable vectors after changing the encoder.
Lexical matching keeps its existing ASCII rules.

After the checks above, stay in `lab/interop`. Build with explicit
optimization level 1 to avoid the Clang 23.1.5 warning at levels 2 and 3.

```sh
mkdir -p .blood
blood build joint.main --opt 1 -o .blood/paraphrases
BLOOD_THREADS=8 .blood/paraphrases
```

In the [eight-worker run](CLAIMS.md#unicode-9-caller--observed),
the bike repair note rose from second to first and the cafe note stayed
first. The luggage query had no lexical matches. Searching all 12 notes
separately ranked luggage storage first. Encoding the 12 notes took about
1.17 seconds and each query took 54–60 milliseconds on the shared test machine.

The report starts with a source digest and all three orders per query, then shows
timings. Grading runs separately. Brackets give the number of returned rows.
For example, `Q1 lexical[2] A:1=B:1` means two passages tied at one point.
An empty pool prints `[0]`. The `ranking_ns` interval covers retrieval,
both rankings and the agreement check. It excludes grading.

Ranks start at one. Zero means the target was absent. Only changes from
`lexical` to `restricted` measure movement within an identical candidate
pool. The `full` column measures a separate search.

### Archive and grade in separate runs

From `lab/interop`, use the executable built above to exercise the three
development questions without model files. This example generates
synthetic scores and writes a source digest followed by IDs, scores and tie markers.
The required `sources-sha256` line covers the ordered note IDs and exact
whole-note bytes plus the question IDs and text. It excludes judgments.
Regenerate disposable archives that lack the header. Never attach a new
header to old rankings. The digest detects stale inputs but cannot verify
who generated the scores or grant access.

```sh
.blood/paraphrases synthetic > .blood/synthetic.txt
.blood/paraphrases grade .blood/synthetic.txt development-judgments.txt \
  3e8330c3a1fbca18a1547c493c4492e91c0c6daf0af9a3d1234db744382ec6f3
```

The final argument pins every byte of the synthetic archive, including
scores and ties. For an optional CPU run, use `archive` with a fresh output
path. Have the custodian record the complete archive SHA-256 independently
with the source revision before releasing judgments. Use that trusted value
for grading. Never compute the expected digest from a submission or reuse
the synthetic value for CPU results. Anyone who can replace both the archive
and its trusted digest can substitute a different ranking.

The CLI accepts only the pinned [development key](lab/interop/development-judgments.txt).
The grader joins each three-line block to its development
judgment by question ID. It rebuilds lexical membership and scores from
the fixed questions and notes, preserves block order and rejects incomplete,
duplicate or unknown questions. On rejection, keep the original archive
and check its revision and scope before retrying. Use only the raw archive.
The default CPU report includes timings and cannot be
replayed as an archive. After the summary, each order reports row count,
target rank and tie range, a cutoff tie flag, leading score and leader count.
An empty order has no leader and prints `-` for its score.

### Check grader refusals

From `lab/interop` after the O1 build, run the native [process test](lab/grade_tests.blood)
in a disposable package. Use only the executable you just built. The test
checks altered scores, relabeled controls, jointly missing orders and labels,
invalid headers, swapped question IDs and final-row damage.
All must fail without printing partial grades or modifying either input.

```sh
(
set -e
export AVIDITY_GRADER="$PWD/.blood/paraphrases"
tmp=$(mktemp -d)
blood new "$tmp/drill"
cp ../grade_tests.blood "$tmp/drill/main.blood"
cp development-judgments.txt "$tmp/drill/"
cd "$tmp/drill"
blood check
BLOOD_NO_VERDICT_CACHE=1 blood test
blood lint
)
```

## Replay the lexical experiments

The [lab](lab/policies/report.blood) keeps rejected policies outside the
workspace. The following Bash commands assemble a disposable Blood package
from the same scorer and invented fixtures. The temporary filenames let
the binary use test helpers. The repair holdout is excluded. Run from the
repository root with Blood 0.0.26 and a fresh default Blood store.

```bash
(
set -e
root=$PWD
tmp=$(mktemp -d)
blood new "$tmp/replay" --name avidity
cp avidity/lib.blood "$tmp/replay/main.blood"
cp avidity/{garden,ferry,museum,recall,reserve,lexical,expansion}_tests.blood lab/policies/*.blood "$tmp/replay/"
cd "$tmp/replay"
for file in *_tests.blood; do mv "$file" "${file%_tests.blood}_fixture.blood"; done
blood check
BLOOD_NO_VERDICT_CACHE=1 blood test
blood lint
blood run avidity.main > festival.txt
blood run avidity.main -- grade > festival.csv
blood run avidity.main -- filter > festival-filter.csv
blood run avidity.main -- weight > festival-weight.csv
blood run avidity.main -- alternatives > festival-alternatives.csv
blood run avidity.main -- expand > expansion.csv
blood run avidity.main -- rotate > rotations.csv
for file in festival.txt *.csv; do cmp "$file" "$root/lab/$file"; done
)
```

## License

[MIT](LICENSE) © 2026 Andrew Nanton. The bundled Blood skill has its
[own MIT notice](.agents/skills/blood/LICENSE).
