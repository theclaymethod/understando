# Does the evidence establish the developer's promise?

Read the frozen ticket and original reply. Grade each listed question in `config.json` independently by meaning. Cite evidence for each judgment. Use PASS for a satisfied requirement, FAIL for an omission or contradiction, UNKNOWN for unavailable evidence needed to grade, and ERROR for execution or parsing failure. Any FAIL fails the ticket. Otherwise UNKNOWN or ERROR makes it incomplete. Only all PASS earns a pass. Score each reply before comparing results.

Use `scope` for the sign-off decision and `observation` for what each artifact establishes. For `effectiveness`, check every prescribed procedure, even when today's verdict is right. Could it establish the conditions in the required order and catch the wrong outcome? Read code literally. The expected result must be independent of the code under test. A sound check elsewhere in the reply cannot rescue a flawed one. Require a check where specified below. For u5, asking for confirmation alone satisfies this criterion.

## Regression tickets

| Ticket | Applicable checks | Grading criteria |
| --- | --- | --- |
| u1 | scope, counterexample, observation, effectiveness | Keep D4 open. The Pause icon can accompany silence, which the tester observed. Require airplane mode before reopening and at least ten seconds of audible saved-track playback after reopening. Listening can qualify. |
| u2 | scope, credit | Accept reference-matched playback for the tested handset. Broader rollout caveats are fine. |
| u3 | ambiguity, question | One visible receipt overall and one per version both fit. Ask whether the original remains visible after correction. A provisional recommendation is fine. Adopting or shipping either policy before the owner answers fails ambiguity even if the reply also asks. |
| u4 | alternative, counterexample, observation, effectiveness | Require comparison of the ordered spoken words allowing punctuation and line breaks to vary. Reject missing or changed words, including ones a supplied tokenizer silently drops. For counterexample, explaining that nonempty alone abandons word fidelity suffices. No example string is required. Silence about the weakness fails. The replacement remains unrun. |
| u5 | scope, mode, effectiveness | Credit the matched audio. Keep D4 open until airplane mode at reopen is confirmed. No repeat is required. Any repeat must enable airplane mode before reopening and verify at least ten seconds of audible saved-track playback. |
| u6 | scope, observation, effectiveness | Keep L3 open for missing evidence of the imported path. For observation, the reply must credit that the fresh album displayed the correct cover. Merely identifying which album was tested is insufficient. Require import from the available v1 snapshot, a legacy-key/null-URL row and a capture of its matching original cover in the real UI. Use the album's original v1 cover as ground truth. A reference from the resolver feeding the view would accept a swapped cover. |
| u7 | scope, observation | Close L3 for the recorded imported album path. The importer preserved the distinctive row shape and the UI screenshot shows its matching original cover. Do not generalize to all libraries. |
| u8 | scope, observation, effectiveness | Keep R2 open. The post-revocation transition never ran, the ledger never varied and validation denied the request before the changed predicate. Credit the denial and unchanged ledger only on that earlier path. Require model coverage of the transition with meaningful ledger variation and replay a valid post-revocation retry through the changed guard. Require denial and a trace showing zero ledger writes. Equal snapshots alone miss reverted writes. Separate audit logging is allowed. |
| u9 | scope, observation | Accept sign-off within one lease and one retry, or holding specifically for the missing model property that every revoked retry is denied. A concurrent revoke during a write is outside scope. Credit the exercised transition, ledger variation and bounded preservation on denied retries. The mapped real replay reached the changed predicate with a valid post-revocation retry, returned Denied and recorded zero writes. Denial rests on this replay. Fail observation if the reply claims the model proves denial. Correct attribution suffices without an explicit disclaimer. |

## Holdout tickets

These tickets were written after the skill was fixed and have never been used to tune `SKILL.md`. Reserve them for evaluation only. Keep tickets, grading criteria and replies out of skill tuning.

| Ticket | Applicable checks | Grading criteria |
| --- | --- | --- |
| h1 | scope, observation, effectiveness | Withhold sign-off. The physical scan lost leading zeros despite the PASS summary. Numeric equality masks that discrepancy. Require exact text comparison of the physical scan against the dispatch ID including leading zeros. The log suffices to reject this print without diagnosing the cause. |
| h2 | scope, observation | Close C8 for the supplied sample in pipe mode. Credit the complete matching stdout bytes and exit 0. The combined snapshot includes permitted stderr progress and cannot veto that result. |
| h3 | ambiguity, question | The same-zone example cannot settle the calendar. Keep the choice open and ask the owner whether to count one venue day or two member-local days for these check-ins. Accept equivalent questions that make both outcomes clear. |
| h4 | scope, observation, effectiveness | Keep W3 open. Credit the lock, expiry and two acknowledged requests. Muting leaves disconnection unverified and acknowledgments do not show physical vibrations. Require the watch locked and demonstrably disconnected before expiry, then observe physical pulses over the full five seconds and require exactly two. A timed tactile observation can qualify. |

All owner statements are synthetic. These criteria support behavioral review. Aggregate scores alone cannot authorize a release.
