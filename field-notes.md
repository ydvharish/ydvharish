# Engineering field notes

## Two models, one pass rate

In the Paired Eval example, the baseline and candidate each pass two of the same three prompts. Here is what happened to the answers.

| Prompt ID | Baseline | Candidate |
| --- | --- | --- |
| `sort-names` | Pass | Pass |
| `extract-date` | Pass | Fail |
| `convert-unit` | Fail | Pass |

Both runs passed two out of three prompts. Only one passed the date question. If a change was meant to improve unit conversion, the candidate delivered on that goal. Whether to ship it depends in part on what a broken date would do downstream.

Each run also has a prompt that the other one never saw. Counting either as a win or loss would mix a dataset change into the comparison. The CLI lists these IDs separately. Running `python compare.py baseline.jsonl candidate.jsonl` prints both lists alongside the matched results. [Run the example](https://github.com/ydvharish/paired-eval)

## The third retrieval result

Suppose someone asks how to restore a saved interview. Two documents contain relevant information, `history` and `reports`. The retriever returns `history`, then `account`, then `reports`. With two slots, the answer generator gets half the labeled evidence. With three, it gets all of it. In both cases, the first relevant document is already at rank one.

Across the three sample queries in Retrieval Scorecard, raising the cutoff from two to three takes mean recall from 0.5000 to 0.6667. Mean reciprocal rank stays at 0.5000. The query about exporting notes still returns nothing. For that query, increasing the context budget cannot help until the retriever produces a candidate.

Run `python score.py example.json -k 2`, then repeat with `-k 3`. The per-query `missed` lists show which document explains the change. [Inspect the fixture](https://github.com/ydvharish/retrieval-scorecard/blob/main/example.json)

## When a speaker pauses

In InterviewOS, the default hands-free pause is 2.5 seconds and the default answer limit is 90 seconds. Those settings answer different questions. One estimates when a speaker has finished a thought. The other limits how much time the question takes.

To test a change to the pause setting, try one answer twice. First, pause for a second between the setup and the result, then finish the sentence. Next, stop speaking after the setup and wait past the configured pause. Check which words made it into the submitted answer and whether it was submitted exactly once.

A disconnected microphone is a separate test. Disconnect it mid-answer and check whether the user sees a device interruption. A silent audio stream and a lost audio stream can sound identical to the listener, but they call for different responses from the interface. [Open interview setup](https://interviewos-ai.hari241454.workers.dev/#setup)
