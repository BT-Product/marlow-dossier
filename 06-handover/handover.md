# Handover pack

> Module 6 · Write a Handover Pack the Owner Can Run
> Client Marlow Commercial Banking

## Who takes over

Technical owner: Sam Okonkwo

Domain champion: Priya Shah

Why these two: Sam is the onboarding operations lead and the designated system owner in the engagement letter. He is responsible for keeping the system operational after I leave. Priya is the best domain champion because she has used the system firsthand, understands how it fits into the relationship managers' workflow, and is a natural point of contact for colleagues who need help using it.

## Final pack, after testing

# Marlow pilot: false clearance pack

## Part 1: Who does what

- **Sam Okonkwo, technical owner (onboarding operations lead):** owns the desk after 18 December 2026 if the pack fits four pages and two analysts can run a file without the relationship manager who built the prototype. Coordinates false clearance incidents. Called when a blocker cannot be verified, a prompt change is unauthorized, or evaluations fail.
- **Priya Shah, domain champion (relationship manager):** uses the drafts, receives the corrected draft and signs anything that goes to committee. Will not be the owner.
- **Elena Voss (compliance):** clears or escalates Screen in Northline and returns memos that break policy.
- **Missing:** authorized prompt editor, backup signer, contact details.

## Part 2: Runbook entry

**Name:** False clearance

**Symptom:** The memo says "Treat it as clear," "no blockers," or "Record Screen as clear."

**How to confirm:** Compare the memo with the source records for a missing source document, a Vault file under the wrong legal entity, an unresolved Screen status, or an undisclosed related-party use of proceeds. Check the policy limits. Clearance wording with a relevant blocker open is a false clearance.

**Usual cause:** The prompt let the model add cleared or non-applicable rules (Kestrel, Copperline). Harbor: missing.

**Steps**
1. Stop using the draft. Do not send it to Elena or the committee.
2. Record the wording, the open blocker and the source evidence.
3. Escalate to Sam.
4. Have the authorized maintainer fix `04-build/prompts/draft-pack.md`.
5. Run `python3 04-build/evals/run_evals.py`. All three cases must pass.
6. Re-draft with `python3 04-build/harness/run.py <case>` (`harbor`, `kestrel` or `copperline`) and confirm again. It writes to the same draft path, so record evidence first. Missing: how to add and run a file with no case file.
7. Return the corrected draft to Priya.

**Triage levels** (from `05-rollout/incident-note.md`; the lab guide's wording is missing from this repository)
- Stop: the problem reaches a customer or the committee.
- Fix today: the incident example is a source system returning nothing, which could not wait for the weekly fixes.
- Log it: missing. No definition is documented.

**When to stop and call**
- It reached a customer or the committee: classify as "Stop," notify Sam and Elena.
- Screen shows review or block: contact Elena.
- You cannot verify a blocker: hold the draft, contact Sam.
- The fix needs an unauthorized prompt change, or evaluations fail: stop, contact Sam.

**Who takes it next:** Sam coordinates. Refer to the platform team for review. Missing: the recipient, and who implements and approves the fix.

**What to tell users:** "Hi Priya, we've identified an issue with the draft for [client name]. The memo states [wording], but the source records confirm that [blocker] remains open. Please do not rely on or forward it until it has been corrected and verified. I've escalated to Sam and will update you when I have more information."

## Part 3: Monitoring, approval and open requirements

**Cycle time:** Dana's threshold is a median of five days or less over 15 consecutive files. **Proposed, not confirmed:** Sam owns an alert when the median exceeds it. First action: identify where the slow files waited and review this with Dana Ruiz. No alert or measurement method is documented.

**Draft versus approval:** `memo.draft` creates a staging draft only. It does not notify the committee, email Elena or write a minute. A draft is not a signature: Priya, the relationship manager, signs the memo that goes to committee.

**Unresolved before Sam accepts ownership** (nothing in this repository shows either of his two conditions is met):
- Acceptance: proof the pack fits four pages and two analysts ran a file.
- Repository access: who grants it to analysts, and whose sign-in runs `claude`.
- Prompt: location, editor, fix implementer and production approver.
- Access: approver after handover, holder changes, service account manager.
- Contacts: escalation names (including non-Screen blockers), channels, hours and the platform team.
- Backup signers: who signs or clears when Priya or Elena is absent.
- Operations: new-file setup, Vault correction, reading traces, measuring Dana's criteria, who marks a file ready for committee, case-specific banned phrases.
- Shutdown: off switch and manual fallback.
- Triage: the lab guide's definitions, including Log it.

## What I kept, and why

Kept: Memo says "clear" or "no blockers" while a blocker is open

Why: I chose this failure because the team relies on the system to accurately identify and communicate compliance blockers. Unlike a Screen outage or an invalid source citation, this failure can go unnoticed, giving users false confidence that a file is clear when it is not. This could allow an unresolved compliance issue to reach the committee. One of my principles when building AI systems is that they should never fail silently, particularly when users rely on their outputs to make consequential decisions.

## How it held up

My calls on the three notifications:

1. Wrong legal entity in a Vault file: Fix today

2. Median cycle time 7 days over 15 files: Log it

3. Elena asks why a file was marked ready: Stop

Where Sam Okonkwo made a different call from mine, or could not: Sam agreed with all three of my triage decisions but could not fully resolve the incidents using the pack alone. He did not know who could correct a Vault file or how to re-draft a live file. He understood that cycle time exceeded Dana's target but did not know who was responsible for investigating it. He also lacked instructions for determining who marked a file ready for committee. The pack was missing general triage definitions and operational procedures beyond the documented false clearance failure.

What I changed in the pack: I expanded the pack beyond the false clearance runbook by adding general triage definitions, cycle time monitoring instructions and clearer boundaries between system actions and human approval. I also consolidated the outstanding operational requirements that must be resolved before Sam accepts ownership. Where procedures or responsibilities were not documented, I identified them as missing rather than making assumptions.

Would they take on the desk with the pack: No
