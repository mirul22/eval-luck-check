# eval-luck-check

[![CI](https://github.com/mirul22/eval-luck-check/actions/workflows/ci.yml/badge.svg)](https://github.com/mirul22/eval-luck-check/actions/workflows/ci.yml)

Compares two saved AI eval runs, question by question: what your change fixed, what it broke, and whether it could all be luck.

Both of these runs scored 28 out of 36, so it looks as if nothing changed. In fact, three questions got fixed and three broke:

```
$ eval-luck-check demo/search-english.jsonl demo/multi-english.jsonl --pass citation_correct
Passed: 28/36 -> 28/36
Fixed:  3  Q09, Q32, Q42
Broke:  3  Q16, Q24, Q39
Can't tell: if the change did nothing, luck alone would break at least 3 of the 6 changed questions 66% of the time.
```

It only reads the two files. It never calls a model, so it needs no API key. It's written in [Blood](https://github.com/anomalyco/blood), a new language that is still in early pre-alpha.

## Three real changes

The `demo` folder has runs from [strata-ops-copilot](https://github.com/mirul22/strata-ops-copilot), which answers questions from house rules and by-laws and cites its sources. The files hold only question ids and whether each answer cited the right source first.

| Change | Before | After | Fixed | Broke | Verdict |
|---|---|---|---|---|---|
| Document title added to every chunk | 4/22 | 17/22 | 13 | 0 | Better |
| gpt-6.3-astra instead of gpt-4.1-mini | 32/36 | 35/36 | 3 | 0 | Can't tell |
| Multilingual embedding model, no score cut-off | 28/36 | 28/36 | 3 | 3 | Can't tell |

The second row is easy to get wrong. The bigger model put the right source first in three more answers and broke none. But when three questions change by luck, all three are fixes 1 time in 8. That's thin evidence for a model that [costs about 20 times as much](https://github.com/mirul22/strata-ops-copilot/blob/main/docs/eval-report.md#run-9-same-prompt-on-gpt-63-astra-as-a-ceiling).

## Install

You need [Blood](https://github.com/anomalyco/blood#get-started) 0.0.28, on Linux or on a Mac with Apple Silicon. If you have another version, `blood toolchain install 0.0.28` adds this one next to it.

```sh
git clone https://github.com/mirul22/eval-luck-check.git
cd eval-luck-check
blood build -o eval-luck-check
```

That makes a single program, `eval-luck-check`. Put it anywhere on your `PATH`.

## Use

Save each run with one JSON object per line. Each line needs an `id` and a field that is true or false:

```json
{"id": "Q1", "correct": true}
{"id": "Q2", "correct": false}
{"id": "Q3", "correct": null}
```

Use `null`, or leave the field out, when the check doesn't apply to a question. Other fields are ignored. Then name the field with `--pass`:

```sh
eval-luck-check before.jsonl after.jsonl --pass correct
```

If your run is one big JSON file, [jq](https://jqlang.org) can turn it into lines:

```sh
# a list called "results"
jq -c '.results[]' run.json > run.jsonl

# the same list, when the id and the result have other names
jq -c '.results[] | {id: .question_id, correct: .scores.correct}' run.json > run.jsonl
```

| Exit code | Meaning |
|---|---|
| 0 | Better, no change, or can't tell |
| 1 | Worse, or more questions broke than `--max-broken` allows |
| 2 | Something is wrong with the files or the command, so there is no verdict |

So a small drop doesn't fail a CI job, because saying worse takes at least 5 broken questions. Add `--max-broken 0` to fail the job when anything broke at all, luck or not.

## How it decides

A question with the same result in both runs says nothing about the change, so only the others count. If the change did nothing, each of those is as likely to be fixed as broken, like a coin flip. The program works out how often coin flips would favour the same side by at least as much. With 5 fixed and none broken, that means all 5 flips landing on "fixed", which happens 1 time in 32, or about 3%. Under 5%, it says better or worse. Otherwise, it can't tell.

This is the exact, one-sided form of [McNemar's test](https://en.wikipedia.org/wiki/McNemar%27s_test).

## Limits

- **"Can't tell" doesn't mean "no difference".** The smallest change it can call better or worse is 5 questions that all went the same way, so a small eval set only catches big changes.
- The 5% limit applies in each direction. A change that does nothing can still be called better or worse up to 10% of the time, so don't try ten versions and keep the one that comes out better.
- It treats questions as independent. If five of them are really the same question, it will be too sure.
- It compares one run of each version. If your model answers differently every time, it can't average repeated runs.
- Results are pass or fail. A score such as 0.7 is refused.
- If a question had a result before and has none after, it refuses to compare, so a run that crashed halfway can't look like an improvement. Questions that are new in the second run are listed but not counted.
- Blood changes a lot between versions, so this project is pinned to 0.0.28.

## Other tools

The idea isn't new. [evaldelta](https://github.com/gratycodes/evaldelta) and [evalgate](https://github.com/createNull/evalgate) are Python tools that do more: evaldelta also handles number scores and groups of related questions, and evalgate averages repeated runs. This one does a single job in a single small program.

To build the eval set in the first place, see the [evals chapter](https://github.com/mirul22/ai-engineering-field-guide/blob/main/chapters/02-evals.md) of my AI engineering field guide.

## Development

```sh
blood check
blood lint
blood test
```

The tests check the chances against exact fractions and run the three demo comparisons above.

## Licence

[MIT](LICENSE)
