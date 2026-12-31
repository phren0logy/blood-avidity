# Avidity

Avidity puts passages of text in order of how well they match a question.
Give each passage a unique identifier (ID) for this search. Avidity returns
the matching IDs and their scores, best first.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/media/avidity.png">
  <img src="docs/media/avidity.webp" width="960" alt="Two notes tie for “keys”. Importing the bike tag with alias cycle gives no matches for #cycle keys. After you tag the bike note in Fibril, Avidity ranks one passage, “Bike keys in the blue bowl.”">
</picture>

[Watch with sound (MP4, 20 seconds, 1.3 MB)](docs/media/avidity.mp4?raw=true)

Open two notes in [Fibril](https://github.com/phren0logy/blood-fibril)
and search for `keys`. Avidity counts one matching word in each note.
The house note comes first because its ID, `p1`, sorts before `p2`.

Now import the tag `bike` with its other name, `cycle`. Searching for
`#cycle keys` finds nothing until you tag the bike note locally. Repeat
the search and Fibril sends just the bike passage to Avidity. It still
scores one point for `keys`. **Fibril decides which passages you can
search. Avidity ranks the passages it receives.** See the
[picker checks](CLAIMS.md#a-tag-file-and-two-tied-excerpts--observed).

Avidity is an experimental library for programmers using
[Blood](https://github.com/anomalyco/blood), an early-stage programming
language. Your program finds the passages and decides who may see them.
Use invented text while trying it out.

**Ordinary search matches words.** It needs no model, cannot read files or use
the network, and the [library](avidity/package.blood) has no runtime
package dependencies. An optional second step can reorder passages using numbers from a
language model that you run separately.

## Quick start

To build Avidity or run the example, install Blood and Clang 16 or later.
Follow Blood's [setup steps](https://github.com/anomalyco/blood#get-started)
and use the release pinned in both workspace manifests. On a trusted POSIX
checkout, install it before offline checks without changing the host default.

To rank your own passages, skip to [Try lexical search](#try-lexical-search).
You can run that example without cloning this repository.

To check or change Avidity itself, clone the repository and fetch the
[test dependency](package.lock). The first fetch fills the local cache.
If it changes the lockfile, the commands stop and show the diff.
Otherwise the frozen fetch verifies the cached dependency before running
the [word search tests](avidity/lexical_tests.blood).

```sh
git clone https://github.com/phren0logy/blood-avidity.git &&
cd blood-avidity &&
blood toolchain install 0.0.27 &&
blood --version &&
blood pkg fetch &&
git diff --exit-code HEAD -- package.lock &&
blood pkg fetch --frozen &&
blood test avidity/lexical_tests.blood
```

The last line should report `passed=19 failed=0`. The examples check, for
instance, that `sink` finds “Sink!” and misses “sinking”.

## Verification

To check the two workspace packages, run the [workflow](workflow/main.blood).
Run `blood run workflow.main -- verify` or build and launch it separately
as shown below. The workflow prints both compiler identities and stops
before the replay tests if the temporary package uses a different compiler.

```sh
mkdir -p .blood &&
blood build workflow.main -o .blood/verify-pin &&
.blood/verify-pin verify
```

This tests both packages and looks for style problems. It also checks a
[recorded exchange with a model program](workflow/readback.blood) and
[repeats the festival experiments](docs/experiments.md#replay-the-lexical-experiments)
in a temporary package. Only the tests use Blood's `verify` package to
[check word boundaries](CLAIMS.md#scanner-cursor-and-utf-8-boundaries).

## Try lexical search

“Lexical” means matching by words. This example is a complete program that uses
a published version of the library. You do not need a copy of this repository.
Start in a disposable directory outside it. The last command downloads Avidity.

```sh
blood new search_demo
cd search_demo
blood pkg add github:phren0logy/blood-avidity@48a96e401df92e744a0f931175160291012e0e4a --path avidity
```

Replace the generated `main.blood` with this. The three invented passages are
all that Avidity will see.

```blood
namespace search_demo

priv fn search(query: str, limit: u64) -> Vec<avidity.Hit> fails { avidity.InputError } {
    let passages = [
        avidity.Passage { id: "p1", text: "House keys by the door." },
        avidity.Passage { id: "p2", text: "Bike keys in the blue bowl." },
        avidity.Passage { id: "p3", text: "Last train at six." }
    ]
    avidity.lexical(query, limit, passages)?
}

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError, avidity.InputError } {
    for query in ["keys", "bike keys"] {
        std.sys.Stdio.write_out("$query\n")?
        for h in search(query, 3)? {
            std.sys.Stdio.write_out("${h.id} ${h.score}\n")?
        }
    }
}

test "adding bike breaks the tie and removing it restores both results" {
    let tied = search("keys", 3)?
    assert tied.len() == 2 && tied[0].id == "p1" && tied[1].id == "p2"
    assert tied[0].score == 1 && tied[1].score == 1
    let best = search("bike keys", 1)?
    assert best.len() == 1 && best[0].id == "p2" && best[0].score == 2
    assert search("keys", 3)? == tied
}
```

Run `blood test` to check the tie, the one-result limit and the return to
the original search. Then `blood run` prints

```text
keys
p1 1
p2 1
bike keys
p2 2
p1 1
```

**The first row changes meaning.** After you remove `bike`, the first row
refers to the house keys again. Clear the previous preview when the query
changes. If searches run asynchronously, give each request a fresh ID and
ignore replies to earlier requests, even when the query text repeats.
Resolve the selected passage ID within the current request and recheck
access before displaying the text.

[`lexical`](avidity/lib.blood) splits questions and passages at whitespace,
ASCII punctuation and [common typographic marks](DESIGN.md#word-boundaries).
For example, `saffron` matches “saffron” inside curly quotes and `tile`
matches `sink—tile`. Search ignores simple case differences, so `café`
finds `CAFÉ`. Accents still matter. Plain `cafe` misses both, and an
`e` followed by a separate accent still differs from `é`.
Each distinct word of the question counts once, however
often it appears. Passages with no matching word are left out. Equal scores are
ordered by ID, comparing bytes. The limit applies last. Keep the original
passage and its byte range for display. Case folding can change the length
of a word, and two IDs that look alike can have different bytes.

## Handle a miss or refusal

- **No hits.** Say that no words matched in the passages you searched. This
  does not show that the answer is absent. Do not widen the selection to compensate.
- **The source changed.** Your program must remember which file, version and
  range each ID stands for. If any of these changed, or access did, discard the
  results and start again with passages the user may still see.
- **Invalid request.** A zero limit, an empty ID or a duplicate ID rejects the
  whole call. Fix the input and retry. See the [contract](DESIGN.md#lexical-v1-contract).

A high score means the words match. It does not mean the passage is correct,
current or approved. The [rules for showing and sharing results](docs/weftbook.md)
cover drafts and disputed claims. They come from Weftbook, a separate set of
rules for shared notes. You do not need its repository.

## Reorder results with a model

This step is optional. Some language models turn each piece of a text into a
**vector**, a list of numbers. [`maxsim` and `rerank`](avidity/maxsim.blood)
compare the vectors of a question with those of each passage. For every piece
of the question, MaxSim takes its best match in the passage and adds these up.

Avidity does not run a model. You supply the vectors, and both sides must come
from the same model setup. [Affinity](https://github.com/phren0logy/blood-affinity)
is a separate Blood library that can produce them. This repository's
[joint lab](lab/interop/joint/package.blood) shows the two together.

- [Limit how many passages you score](DESIGN.md#supported-opt-in-reranking).
- Scores can be zero or negative, and those passages are kept.
- If a vector is invalid, discard the result and rebuild the inputs. Word
  search is a separate call and still works.
- Reordering cannot bring back a passage that was never in the list.

### What the trials found

Word search remains the default. The trials are small and use invented text.

| Trial | Result |
| --- | --- |
| [50 festival questions](CLAIMS.md#festival-baseline--observed) | Word search put 23 of the wanted passages in the first five. [Changing only the IDs](CLAIMS.md#expansion-cost-and-id-sensitivity--observed) moved that between 22 and 32, because IDs settle ties. |
| [12 repair questions](CLAIMS.md#first-model-trial) | Reordering raised the number in first place from **7 to 10**. Two wanted passages were not in the list to reorder. |
| Six questions with no answer, in the same trial | Every one still returned results. A result does not mean there is an answer. |

An independent custodian graded the repair trial. The answers were already
public and the ranking team had received them, so it was not a blind test. The
[upstream comparison](CLAIMS.md#independent-final-row-scoring--observed) found
that two ways of computing MaxSim gave the same score on vectors from the
original model for one pair of texts. For that same invented pair, the
[native CPU comparison](CLAIMS.md#native-cpu-score-comparison) found a
score difference below 0.000000084. One pair cannot tell us whether
two encoders will rank a list of passages in the same order.

To repeat the development results and test the grader's refusals, use the
[experiment guide](docs/experiments.md).

## Where other projects fit

Avidity does not need any other project. One application uses it now.

[Fibril](https://github.com/phren0logy/blood-fibril) is a catalogue that tags
files and searches notes the user allows. It gives Avidity permitted passages
under temporary IDs. It checks access and the whole source file again before
showing a result.

For [local search in Fibril’s picker](https://github.com/phren0logy/blood-fibril/blob/962cd6a/docs/picker.md#optional-local-search),
start the picker with `--worker ABSOLUTE_PATH` and name the allowed files
with `--notes`. Type `#tag words` and check that **Local model** is selected.
Press Ctrl+Enter on Linux or Command+Return on macOS. Online and combined
searches also send the question and passage text to the configured service.

The local program receives the question and all permitted passages under
that tag, even those that share no word with it. The picker rejects requests
over eight passages or 4,096 bytes before sending them. Press Enter or Return
to search by words. A miss or failure never switches methods automatically.
Fibril's [Blood version of that program](https://github.com/phren0logy/blood-fibril/blob/cc1ebce6c465bec93e65bf74725bf502f7d2117b/lab/worker/package.blood)
uses Affinity and Avidity. See the [recorded check](CLAIMS.md#scoped-unicode-worker-replay--observed).

See [how the five Blood projects fit together](docs/blood-ecosystem.md), the
[design](DESIGN.md), the [evidence and its limits](CLAIMS.md) and the
[contributor instructions](AGENTS.md).

## License

[MIT](LICENSE) © 2026 Andrew Nanton.
