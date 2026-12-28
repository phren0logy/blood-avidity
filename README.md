# Avidity

Avidity is an experimental passage ranking library written in
[Blood](https://github.com/anomalyco/blood). Its first consumer is
[Fibril](https://github.com/phren0logy/blood-fibril), a local tag catalogue
and search picker.

Avidity ranks caller-supplied passages with a deterministic, model-free
[lexical search](avidity/lib.blood). A separate [MaxSim scorer](avidity/maxsim.blood)
accepts synthetic or caller-supplied token vectors. See the [design](DESIGN.md)
and [verification evidence](CLAIMS.md).

See [How the phren0logy Blood projects fit together](docs/blood-ecosystem.md)
for independent uses and planned integrations.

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

The [joint lab](lab/interop/joint/axes_tests.blood) checks two published
revisions. Its [lock](lab/interop/package.lock) includes Affinity and regex
only as test dependencies. Root verification stays independent.
On a cold cache, ordinary fetch obtains the provenance receipts needed by
frozen fetch. Stop if the tracked lock changes. If you set `BLOOD_DB`,
use a separate store for the lab because each store belongs to one workspace.

```sh
cd lab/interop
blood pkg fetch && git diff --exit-code HEAD -- package.lock && blood pkg fetch --frozen
blood check
BLOOD_NO_VERDICT_CACHE=1 blood test
blood lint
```

When changing either [pin](lab/interop/joint/package.blood), regenerate the
lab lock with `blood pkg lock` and repeat the checks in a fresh clone.

## License

[MIT](LICENSE) © 2026 Andrew Nanton. The bundled Blood skill has its
[own MIT notice](.agents/skills/blood/LICENSE).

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
