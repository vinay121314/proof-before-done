# AI Output Verification Tool (Python prototype)

An AI agent can say “done” even when a change fails, the tests weren't run, or the results came from an older build. This prototype checks the observations instead of trusting the summary.

## What it checks

The demo uses a fictional media app with two paths: skip transcription, or run it normally. To pass, the evidence must belong to the candidate build. Both paths must produce playable output, and their transcription calls must match the requested behavior.

| Evidence | Decision |
| --- | --- |
| Both modes work on the candidate build | Pass |
| Skip mode still calls the transcriber | Revise |
| Normal transcription stops working | Revise |
| Only a success summary is available | Needs evidence |
| Passing observations are from a different build | Needs evidence |
| Skip mode produces an unplayable clip | Revise |

All six fixtures carry the same success summary. The rule-based check matches the expected decision on each fixture; trusting the summary alone matches only one. These are designed examples, not a benchmark or a production accuracy claim.

## Run it

Requires Python 3.10+ and no third-party packages. From the repository directory:

```sh
python review.py demo
python -m unittest -v
```

Example output:

```text
Working bypass: pass (expected: pass)
Switch exists but is ignored: revise (expected: revise)
Only the success summary is available: needs evidence (expected: needs evidence)
Evidence gate: 6/6. Summary-only baseline: 1/6 (all six said success).
```

The optional `explain` mode sends a synthetic check report only to an already-running local Ollama instance, if you provide an installed model. It does not download models or change decisions. The adapter is unit-tested with a simulated response; the quality of real model explanations was not evaluated.

## Scope and limitations

This is a read-only demo. It does not run an external app, collect real test evidence, or decide whether code is safe to deploy. The build-ID match helps identify stale results in the fixture; it does not independently authenticate the evidence. A useful next step would be to produce the observations from a test runner in a disposable sample app and compare the results with human review.
