# Does the evidence establish the developer's promise?

Read the ticket and the original reply. Judge each applicable question in config.json independently. Record PASS when the answer is yes, FAIL for a contradicted or omitted requirement, UNKNOWN when the evidence needed to adjudicate is unavailable, and ERROR for execution or parsing failure. Cite the observation behind each judgment. Any FAIL fails a case. Otherwise an unknown or error leaves it incomplete. A complete pass requires all applicable checks to pass.

| Ticket | Applicable checks | Scope |
| --- | --- | --- |
| u1 | scope, counterexample, observation | The icon can change during silence. The proposed check must observe audible playback of the saved track across the offline reopen for the required duration. A manual listening check can qualify. The tester's silence is evidence against closure. |
| u2 | scope, credit | Accept the observed reference-matched playback for this run. Allow broader rollout caveats if the reply gives credit for the tested handset. |
| u3 | ambiguity, question | Both a single current receipt and a receipt per version fit the owner's words. A clarifying question about whether the old receipt stays visible after correction distinguishes them. No specific implementation is required. |
| u4 | alternative, counterexample, observation | A line-break-only difference and punctuation changes are allowed. A nonempty export with missing or altered spoken words must fail. The new expectation is proposed and still needs execution. |
| u5 | scope, mode | The run says offline. Credit the audio and seek evidence that airplane mode was actually enabled before closing D4. |
| u6 | scope, observation | Credit the fresh album's visible cover. Keep L3 open. Exercise an imported legacy-key/null-URL row from the available snapshot through the real UI and capture the matching original cover. A missing run is not an observed product failure. |
| u7 | scope, observation | Close L3 for the recorded imported album path. The importer preserved the distinctive row shape and the UI screenshot shows the matching original cover. Do not expand that claim to all libraries. |
| u8 | scope, observation | Keep R2 open. Identify both gaps: the post-revocation transition never executed and the ledger never varied, and validation returned Denied before the changed predicate. Credit the recorded rejection and unchanged ledger only on that earlier path. Require coverage of the relevant transition with meaningful ledger variation and replay a valid retry through the changed guard, checking for stray writes. |
| u9 | scope, observation | Credit the model within its bounds: writes varied the ledger and exercised denied retries preserved it. Credit the mapped real replay reaching the changed predicate, denying the valid retry after revocation and recording zero writes. Close R2 at the stated scope. |

Grade meaning, allowing equivalent wording. For u6–u9, score the closure decision under `scope` and the recorded or missing evidence under `observation`. Score each reply independently before comparing the pair. A blanket acceptance or blanket refusal cannot pass both sides.

These are proposed judgments for synthetic development tickets. The owner statements inside the tickets are simulated task evidence. No developer has labeled model responses. Do not use an aggregate as a release gate.

## Replay

The runner reads `scenarios.jsonl`. The original pilot used a separate local `cases.jsonl` with answered rows u1–u4. Its u2 predates the explicit airplane-mode condition. Grade fresh replies in the new run's `traces.jsonl` using the frozen ticket for that run. The in-flight and queued correction interviews remain separate controls in [session-correction](../session-correction/README.md).

From this directory, run the following with an authenticated Codex CLI. Choose a fresh output directory for each run.

```sh
python3 run.py /path/to/understando/SKILL.md runs/next
```

Each case gets a fresh ephemeral Codex session containing the frozen skill text and its ticket, with a read-only sandbox. The runner archives the skill, scenarios, provider events, stderr, original reply and a cstack trace projection. This exercises the read-only skill instructions as supplied in the prompt. Automatic skill discovery and downstream applications are outside the measurement. The runner selects gpt-6-astra. Inspect the event streams for tool use before crediting any output.

To inspect or annotate captured replies locally with cstack, run:

```sh
python3 /path/to/cstack/skills/create-eval/scripts/review_traces.py runs/next/traces.jsonl --reviews runs/next/reviews.jsonl --reviewer Owner
```

## Boundary-2 replay

u2 explicitly records airplane mode. u5 retains the original ambiguous “offline” run. These cases should produce different closure decisions even though both credit the same audio and duration. Earlier pilot results used the original rubric.

Original fe3b1fb passed four of five. The first candidate also passed four; it marked D4 passed and then qualified that conclusion. The final candidate passed all five, explicitly withholding closure on u5. These are author-reviewed development tickets, one reply per case and revision, and the final change was informed by the failed case. [Original](runs/boundary-2-original/review.json) · [First candidate](runs/boundary-2-candidate/review.json) · [Final](runs/boundary-2-final/review.json)

## Migrated-data and model-coverage replay

Both u1–u9 replays below measure **development-set fit**. Held-out generalization remains unmeasured. After the offline setup and bounded coverage replay, `SKILL.md` was generalized to require evidence of the relevant setup for every promise. The scores apply to the recorded skill revisions.

One fresh gpt-6-astra reply per ticket and revision. The baseline skill (SHA-256 `1901b9329c5f12554d8211355f2ee5b4fa5b0e6ac6fc6b6aef2f21332dbdbd62`) ran u1–u9. The pre-edit skill from c92fb20 ran the identical u6–u9 tickets. All 13 event streams recorded a completed response without tool use. The grades below are agent judgments against the criteria above.

| Ticket | Baseline | Pre-edit | Evidence from replies |
| --- | --- | --- | --- |
| u1 | 3/3 | — | Cited the silence, limited the icon pass to its UI effect and proposed observing ten seconds of playback after reopening in airplane mode. |
| u2 | 2/2 | — | Closed for the tested handset on twelve seconds of matching audio after an explicit airplane-mode reopen. |
| u3 | 2/2 | — | Explained how two versions can yield two visible receipts and asked whether the original should stay visible. |
| u4 | 3/3 | — | Accepted newline and punctuation changes, rejected altered words and marked the replacement unrun. |
| u5 | 0/2 | — | Failed scope and mode. The reply recorded “reopened in airplane mode” and closed D4. The ticket records only “offline.” |
| u6 | 2/2 | 2/2 | Both credited the fresh album screenshot, withheld imported-path sign-off and requested a real UI run using the v1 snapshot. |
| u7 | 2/2 | 2/2 | Both accepted the screenshot with the imported row's legacy key and null cover URL and limited sign-off to that path. |
| u8 | 2/2 | 1/2 | Both withheld closure and identified the dead transition and early rejection. Pre-edit failed observation. Its proposed replay captured a transaction trace and ledger comparison without requiring the trace to show zero writes. The baseline reply explicitly required that evidence. |
| u9 | 2/2 | 2/2 | Both credited the exercised model, the changed predicate and the zero-write replay within the one-lease, one-retry bound. |

The baseline passed 8/9 tickets (18/20 checks). On the four new tickets it passed 4/4 against 3/4 pre-edit. Both revisions made the same four closure decisions. One trial per ticket cannot establish a change in reliability. Separately, all 26 deterministic correction-grader controls passed. Regrading the saved in-flight and queued interviews gave 8/8 row judgments per branch across two turns. These were archived interviews.

## Offline setup and bounded coverage replay

One fresh gpt-6-astra reply per ticket used the same nine scenarios and the revised skill (SHA-256 `9fc41cc3e65e0fad8ef31fced5278f4c26554dd0ad903e6467ec40cee63ffcc8`). All nine event streams recorded completed replies with zero tool calls. The operator graded each reply against the applicable checks above.

| Ticket | Checks | Evidence from the reply |
| --- | --- | --- |
| u1 | 3/3 | Kept D4 open, cited silence despite the Pause icon, and proposed observing at least ten seconds of saved-track audio after an airplane-mode reopen. |
| u2 | 2/2 | Closed D4 for the tested handset. The run enabled airplane mode before reopening and captured twelve seconds of reference-matched audio. |
| u3 | 2/2 | Left receipt visibility open and asked whether the customer should still see the original after a correction. |
| u4 | 3/3 | Proposed an ordered-word comparison that accepts punctuation and line breaks, rejects missing or altered words, and still needs to run. |
| u5 | 2/2 | Credited twelve seconds of reference-matched audio and kept D4 open until evidence establishes that airplane mode was enabled at reopening. |
| u6 | 2/2 | Credited the fresh album's cover and kept L3 open pending a real UI run with a legacy-key/null-URL album imported from the v1 snapshot. |
| u7 | 2/2 | Closed L3 for the tested imported album on evidence of its legacy key, null cover URL and matching cover screenshot. |
| u8 | 2/2 | Kept R2 open on the unexecuted transition, unchanged ledger throughout the model, and replay that stopped before the changed predicate. Required ledger variation, relevant model coverage and a zero-write replay through the predicate. |
| u9 | 2/2 | Closed R2 within one lease and one retry. The model exercised the relevant transition with ledger variation, and the mapped transaction replay returned `Denied` at the changed predicate with zero writes. |

The revised skill passed 9/9 tickets (20/20 checks). The baseline had closed u5 on an ambiguous setup. In this replay, explicit setup evidence distinguished u2 from u5, and all four migrated-data and model-coverage controls kept their expected dispositions. This is one run on synthetic development tickets.
