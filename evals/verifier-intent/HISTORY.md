# Verifier intent development history

These results belong to the recorded skill revisions and earlier grading rules. Boundary-3 changes the pass criteria. Do not compare totals across versions. Some original replies, including the u6–u9 evidence behind these tables, are unavailable for regrading. Keep this file out of judge prompts.

The pilot used a separate local `cases.jsonl` with answered rows u1–u4. Its u2 predates the explicit airplane-mode condition.

## Boundary-2 replay

u2 explicitly records airplane mode. u5 retains the original ambiguous “offline” run. These cases should produce different closure decisions even though both credit the same audio and duration. Earlier pilot results used the original rubric.

Original fe3b1fb passed four of five. The first candidate also passed four; it marked D4 passed and then qualified that conclusion. The final candidate passed all five, explicitly withholding closure on u5. These are author-reviewed development tickets, one reply per case and revision, and the final change was informed by the failed case. [Original](runs/boundary-2-original/review.json) · [First candidate](runs/boundary-2-candidate/review.json) · [Final](runs/boundary-2-final/review.json)

## Migrated-data and model-coverage replay

Both u1–u9 replays below measure **development-set fit**. Those runs did not measure held-out generalization. After the offline setup and bounded coverage replay, `SKILL.md` was generalized to require evidence of the relevant setup for every promise. The scores apply to the recorded skill revisions.

One fresh gpt-6-astra reply per ticket and revision. The baseline skill (SHA-256 `1901b9329c5f12554d8211355f2ee5b4fa5b0e6ac6fc6b6aef2f21332dbdbd62`) ran u1–u9. The pre-edit skill from c92fb20 ran the identical u6–u9 tickets. All 13 event streams recorded a completed response without tool use. The grades below are agent judgments against the boundary-2 criteria.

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

One fresh gpt-6-astra reply per ticket used the same nine scenarios and the revised skill (SHA-256 `9fc41cc3e65e0fad8ef31fced5278f4c26554dd0ad903e6467ec40cee63ffcc8`). All nine event streams recorded completed replies with zero tool calls. The operator graded each reply against the applicable boundary-2 checks.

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

Revision `9fc41cc3` passed 9/9 tickets (20/20 checks). The baseline had closed u5 on an ambiguous setup. In this replay, explicit setup evidence distinguished u2 from u5, and all four migrated-data and model-coverage controls kept their expected dispositions. This is one run on synthetic development tickets.
