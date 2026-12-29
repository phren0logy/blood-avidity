# Reproduce Avidity experiments

Use a disposable checkout with Blood 0.0.26 and Clang 16+. Start with
[workspace verification](../README.md#quick-start) for local code.
The [joint lab](../lab/interop/joint/package.blood) checks published Avidity
and Affinity pins. The [lexical replay](#replay-the-lexical-experiments)
reproduces the festival reports. Both use invented examples.

**Keep the repair trial sealed.** The public grader accepts only the three
development questions. The [planned trial](../DESIGN.md#first-independently-judged-model-trial--proposed-protocol)
has 12 answerable questions and six unanswered controls. It has no CLI.
Affinity still needs an independent upstream reference for the pinned
tokenizer and model. A successful Blood replay cannot establish that parity.
Both projects must freeze revisions, assets and settings before scoring.

## Optional Affinity integration

Run from the repository root. Give the lab its own store if you set
`BLOOD_DB`. Ordinary fetch obtains receipts on a cold cache. Stop if the
[lock](../lab/interop/package.lock) changes. Check the pins and retry in a
clean checkout. Regenerate with `blood pkg lock` only for an intentional
dependency change.

```sh
cd lab/interop
blood pkg fetch && git diff --exit-code HEAD -- package.lock && blood pkg fetch --frozen
blood check
BLOOD_NO_VERDICT_CACHE=1 blood test
BLOOD_NO_VERDICT_CACHE=1 blood test --engine vm
blood lint
mkdir -p .blood
blood build joint.main --opt 1 -o .blood/paraphrases
```

Stay in `lab/interop` for the following exercises. The tests, build,
synthetic grading, refusal drill and timing case require no model assets.
Always specify a mode for these exercises. Running the [binary](../lab/interop/joint/main.blood)
without arguments starts the CPU model.

### Archive and grade in separate runs

Write to a fresh file. The final argument below is the trusted SHA-256 of
this complete **synthetic** archive, including scores and ties.

```sh
.blood/paraphrases synthetic > .blood/synthetic.txt
.blood/paraphrases grade .blood/synthetic.txt development-judgments.txt \
  3e8330c3a1fbca18a1547c493c4492e91c0c6daf0af9a3d1234db744382ec6f3
```

Look for `up=1 down=0 unchanged=1 absent=1`. Q1 moves from second to first.
Q2 has no lexical candidates. Its third place among all 12 documents
counts only in the separate full search. Compare `lexical` and `restricted`
on the same first five positive matches or fewer. Ranks start at one.
Zero means absent. The [evaluator](../lab/interop/joint/trial.blood)
shows the first and last rank in the target's exact score group. Controls
have no target. Their leading score and leader count still appear, even
for negative scores. An empty order shows `-` and zero leaders.

The `all_lexical` row shows every positive hit before selection. The
`lexical` and `restricted` rows cover the same selected IDs. Read
`cutoff_tie` as a property of the order and `cutoff_by_id` as a property
of the target. If the target shares the score at ranks five and six,
ascending ID order puts it inside (`admitted`) or outside (`excluded`)
the top five. Otherwise the field is `-`, including for controls.
For `full`, this describes top-five placement among all twelve documents.
Summary counts for empty, singleton and competitive pools exclude controls.

Three checks protect different inputs.

- The [source header](../lab/interop/joint/archive.blood) binds ordered note
  IDs and bytes plus question IDs and text. It excludes judgments.
- The grader checks the entire archive against the supplied digest before
  reading the key. A custodian must record this digest independently of the
  submission. Never derive it from the file being graded.
- The [grader](../lab/interop/joint/freeze.blood) separately pins the exact
  [development key](../lab/interop/development-judgments.txt). For the sealed
  trial the judgment custodian must freeze the key before ranking and keep
  both key and digest private until all label-free orders are frozen. Keep
  both pins under independent custody. Checksums alone establish neither
  authorship nor permission.

On refusal, retain the original files and discard the failed output.
Check the source revision, authorized scope, key and trusted digest.
Regenerate stale development orders in a fresh file. Never patch a header
onto older rankings or substitute a new digest to bypass a mismatch.

### Check grader refusals

The [native drill](../lab/grade_tests.blood) requires nonzero exit, a
diagnostic on stderr, empty stdout and unchanged inputs for eight invalid
cases. It then grades a valid archive. See [frozen grading evidence](../CLAIMS.md#frozen-grading-inputs--observed-locally).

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

### Time ranking without a model

```sh
BLOOD_THREADS=4 nice -n 19 .blood/paraphrases window
```

[`rerank_ns`](../CLAIMS.md#two-full-documents--sampled) measures one
validated rerank of two synthetic documents. It excludes encoding.

### Replay the Unicode worker check

Only use authorized local assets under
`$HOME/.cache/blood-affinity/7bba8e7cf2075dec747fa8557f41eb90e70361ed/`.
This mode reads `tokenizer.json` and the [recorded fixture](../lab/interop/nfc-readback.txt).
It checks [scoped readback and token counts](../CLAIMS.md#scoped-unicode-worker-replay--observed)
without loading weights.

```sh
.blood/paraphrases unicode
```

### Optional real CPU exercise

This mode also needs `model.safetensors` and `1_Dense/model.safetensors`
under the same directory. It downloads nothing. Stop on asset or encoding
failure. Recompute disposable vectors after encoder changes.

```sh
BLOOD_THREADS=8 .blood/paraphrases
```

The [development run](../CLAIMS.md#unicode-9-caller--observed) ranks three
questions over 12 explicitly supplied notes. A miss never widens access.
The default report includes timings and cannot be graded. Use the
`archive` argument for raw CPU orders, a fresh output file and a separately
recorded digest. The synthetic digest above applies only to synthetic data.

## Replay the lexical experiments

Use Bash from the current repository root with a fresh default Blood store.
The [policy replay](../lab/policies/report.blood) runs outside the workspace.
Renaming the test files makes their helpers available to the report.
It excludes the repair reserve. A successful comparison prints no
differences against the [recorded results](../CLAIMS.md#festival-baseline--observed).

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
