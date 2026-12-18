# Handover

> Module 6 · Write a handover pack the owner can run
> The pack Sam can run after 18 December 2026.

Replace every blank. Commit this file with the message `Write the Marlow handover.` Then close the Marlow files.

## Runbook

Four pages, enough that two analysts can run Tuesday. Link the files they open. Do not paste the whole case.

**Name:** False clearance

**Symptom (what you see):** The memo says "Treat it as clear," "no blockers," or "Record Screen as clear," indicating a file or check is clear.

**How to confirm**

1. Open the memo. Harbor: [memo.md](../Memo/CL-7781/draft/memo.md). Missing: other clients' paths.
2. Find clearance wording (see Symptom; patterns in [checks.py](../04-build/evals/checks.py)). Case-specific lists in [expected/](../04-build/evals/expected/) are empty.
3. Check source records for the [engagement letter's](../marlow/engagement.md) four return reasons: missing source document, Vault file under the wrong legal entity, unresolved Screen status, undisclosed related-party use of proceeds.
4. Check [policy limits](../04-build/harness/find_blockers.py): a subsidiary above 20% of revenue needs its financials in Vault. Related parties: see What stays in the runbook.
5. Check recorded results (see Evals). Missing: how to run a new live file and read its trace.
6. Clearance wording with a relevant blocker open is false clearance. It is not if no relevant blocker is open and the source records support it.

**Usual cause**

* Kestrel: the prompt allowed an unrequested "Items checked and cleared" section while a blocker was open. Changed to list only open blockers; Kestrel passed.
* Copperline: the model then still mentioned rules that did not apply. Changed to prohibit that and "no blockers"; all three cases passed.
* Harbor: Missing. "Treat it as clear" is recorded, with no documented cause.

**Steps**

1. Stop using the draft. Do not send it to Elena or the committee while unresolved.
2. Record the wording, open blocker and contradicting source evidence.
3. Escalate to Sam Okonkwo.
4. Have the authorized maintainer fix [the prompt](../04-build/prompts/draft-pack.md), using the [documented fix](../04-build/proof-of-concept.md). Missing: who that is, and where the prompt will live.
5. Rerun the evaluations (see Evals); all cases must pass.
6. Re-draft and repeat How to confirm. Missing: live re-draft procedure.
7. Return to Priya Shah only once all applicable blockers are accurately shown (signing: see Access review).

**When to stop and call**

* False clearance reaches a customer or the committee: classify as "Stop" and notify Sam and Elena Voss. Missing: manual workflow (see Off switch).
* Screen shows review or block: hold the draft and contact Elena. Only Elena can clear or escalate it in Northline.
* You cannot verify whether a blocker is open: hold the draft and contact Sam. Refer unresolved Screen statuses and memos that break policy to Elena. Missing: escalation authority for other blockers.
* The fix needs an unauthorized prompt change, or evaluations fail after a change: stop recovery and contact Sam. Do not resume using affected drafts until the fix is verified.

Missing: contacts and backups (see End date).

**Who takes it next**

Sam coordinates (see Owner). Refer to the platform team: the failure appears to meet its recurring-pattern review criterion, having occurred in all three test cases in the first run. The desk sample does not show it on multiple live files. Missing: who implements and approves the fix.

**What to tell users**

"Hi Priya, we've identified an issue with the draft for [client name]. The memo states "[incorrect clearance wording]," but the source records confirm that [specific blocker] remains open. Please do not rely on or forward this draft until it has been corrected and verified. I've escalated the issue to Sam and will update you as soon as I have more information."

Include Elena when the draft has already reached compliance or the committee, or the blocker requires her intervention, such as an open Screen status.

### What stays in the runbook

The edge that is this customer's policy, not a platform change: Marlow's [credit policy](../marlow/policy/credit-policy.md), Rule 3, requires a separate disclosure for payments exceeding $250,000 to a related party, including a director who owns 30% or more of the payee. These thresholds are Marlow-specific and should not become platform-wide defaults. The analyst verifies that the disclosure identifies the person, company and amount, and flags omissions for Priya before signing.

## Owner

Name, and why it is not the person who uses the draft: Sam Okonkwo, onboarding operations lead, is the named owner after 18 December 2026, if both [engagement letter](../marlow/engagement.md) conditions are met:

* The handover pack fits within four pages.
* Two analysts can independently run a file without the relationship manager who built the prototype.

Priya Shah, domain champion, uses the drafts but [will not be the owner](../marlow/cast.md). Sam has declined to own a prompt on one person's laptop. The prompt's home and editor are unresolved, putting his acceptance at risk.

## Evals

The checks an operator can re-run. Dana's two numbers, and the blockers a trace has to catch.

Run `python3 04-build/evals/run_evals.py` and review [results.md](../04-build/evals/results.md). The three test cases (Harbor, Kestrel, Copperline) must pass all seven checks. The slowest case in the last recorded run took 147 seconds.

Dana's success criteria, both across 15 consecutive files:

* Median cycle time of five days or less.
* Zero compliance returns for the four blocker types on the checks the pilot is allowed to perform.

Blockers to catch: the four listed in How to confirm, step 3. The "Blockers" and "Names them" checks verify them against [expected/](../04-build/evals/expected/) and the memo. The [trace](../04-build/trace.jsonl) is checked for unauthorized or refused tool calls, missing required reads, a missing model call, and incorrect numbers of draft writes.

Known limitation: The evaluations do not detect fabricated source paths.

Missing: live-file runs, trace reading, measuring Dana's criteria (see End date).

## Access review

What is still allowed, what is still refused, and who signs:

Still allowed: the five tools in [marlow/tools.md](../marlow/tools.md), which the trace check in [checks.py](../04-build/evals/checks.py) accepts:

| Tool | Permitted action |
|---|---|
| `ledger.read` | Read facility data, covenants and breach flags. |
| `atlas.read` | Read client and relationship records. |
| `vault.lookup` | Check document availability and location. |
| `screen.status` | Read the current Northline Screen status. |
| `memo.draft` | Write a staging draft only. |

Every tool call runs as the service account `svc-onboarding-draft`, not Priya's login, and the log has to show which one acted. Priya is accountable for what she sends. The service account is accountable for what the draft contains.

Still refused: The system cannot modify source records, move Vault documents, clear Screen statuses, recommend approval, sign or send memos, write committee minutes, or book facilities. Ruth Pell writes committee minutes, and Sam books facilities in Ledger after the minute exists.

Who signs: Priya Shah signs anything that goes to committee.

Missing: access approver, account manager, backup signer (see End date).

## Off switch

* How: Missing. The files do not document how to disable the pilot. The rollback in [incident-note.md](../05-rollout/incident-note.md) reversed a software update and did not disable the pilot.
* Who and when: Missing. No person is explicitly authorized to disable the pilot, and no shutdown procedure is documented. The "Stop" threshold applies when an incorrect output reaches a customer or the committee.
* Fallback: Missing. No manual fallback workflow is documented.

These gaps must be resolved before handover.

## End date

Written in the pack: The engagement ends Friday, 18 December 2026. The embedded FDE is then unavailable, and Marlow retains what has been handed over.

Missing, to resolve before departure:

* Proof of the four-page limit and of two analysts running a file.
* Prompt: location, editor, fix implementer and production approver.
* Live files: other memo paths, running, re-drafting, reading traces, measuring Dana's criteria.
* Case-specific prohibited phrase lists.
* Pilot access approver, service account manager, backup signer.
* Tested off switch and manual fallback.
* Escalation: non-Screen blocker authority, contacts, channels, hours, backups.
* Platform team: whether test cases satisfy its criterion, recipient, submission process.
* Named owners for these gaps, and the owner if handover conditions are not met.

Review these with Sam before departure.

## Platform note

A pattern from more than one file. The desk sample is the source. A note that only retells Harbor fails.

Pattern: Nine of the 30 returned files sampled in [marlow/desk-sample.md](../marlow/desk-sample.md) contained Vault documents filed under the wrong legal entity. These nine files belonged to nine different relationship managers.

Why platform: The issue spans multiple relationship managers and is not specific to Priya or Harbor. A local workaround would leave the recurring problem unresolved at the platform level.

Request: Review whether a reusable document-to-legal-entity validation check can flag mismatches before memo submission, while leaving document relocation to an authorized person.

Missing: platform team recipient and submission process (see End date).
