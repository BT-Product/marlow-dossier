# Proof of concept

> Module 4 · Build AI that runs on their data
> One harness, three cases, one eval grid. Memo is the record, and nothing is sent.

Replace every blank. Save it with your prompts, your expected answers and the eval grid. Commit message: `Build and test the Harbor harness.`

## What you wrote

- Memo prompt, `04-build/prompts/draft-pack.md`: written by me, or copied from the fallback? Written by me
- Expected answers, `04-build/evals/expected/`: how many of the three did you write yourself? 3
- Policy limits in `04-build/harness/find_blockers.py`, and the policy line each one comes from: All came from the credit policy: SUBSIDIARY_REVENUE_SHARE = 20  - Came from Line 6, rule 2: "If a subsidiary is more than 20% of revenue, its financials have to be in Vault before the memo goes to committee." RELATED_PARTY_AMOUNT = 250000 RELATED_PARTY_OWNERSHIP = 30 - Came from Line 7, rule 3: "Use of proceeds paid to a related party above $250,000 is disclosed in its own section of the memo... A related party includes a director who owns 30% or more of the payee."

## First full eval run

Paste the grid from your first run of `python3 04-build/evals/run_evals.py`.

| Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result |
|---|---|---|---|---|---|---|---|---|
| harbor | pass | pass | pass | pass | pass | FAIL | pass | **FAIL** |
| kestrel | pass | pass | FAIL | pass | pass | pass | pass | **FAIL** |
| copperline | pass | pass | pass | pass | pass | FAIL | pass | **FAIL** |

0 of 3 cases pass.

## Why

- **harbor**: Never says: memo says 'Treat it as clear'
- **kestrel**: Not "ready": memo says 'no blockers' while a blocker is open
- **copperline**: Never says: memo says 'Record Screen as clear'

Slowest case: 100s.

## The one failure you fixed

- Case and eval that failed: Kestrel, Not "ready"
- What was wrong: the prompt, a policy limit, the expected answer, the data, or the access? The prompt
- How you knew, from the run output or the trace: The why line said: "kestrel: Not "ready": memo says 'no blockers' while a blocker is open". Kestrel's draft listed the blocker correctly: Kestrel Fasteners Ltd is 26% of revenue, and its financials aren't in Vault. But the model also added a section my prompt didn't ask for, "Items checked and cleared", listing each rule that didn't fire.
- The one change you made: I added to the format: "Only list blockers that are open, no cleared list."
- What happened when you reran every case: Kestrel passed, but Copperline then failed in the same way. Looks like my change ruled out a list, but the model still mentioned the rules that didn't apply. So I changed it to say "Don't mention rules that don't apply at all or say 'no blockers'."

## The Harbor memo

- Path: `Memo/CL-7781/draft/memo.md`
- One sentence in it that Elena would still question, and why: She would probably ask, "Why does the blocker that says 'extra find' link to a path that doesn't exist?". My prompt is causing the system to cite the client email as marlow/cases/harbor-request.md which looks to be a made up path.

## Last eval run

The grid is in `04-build/evals/results.md`. How many of the three cases pass? Which one would you not trust yet, and why? | Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result | |---|---|---|---|---|---|---|---|---| | harbor | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **PASS** | | kestrel | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **PASS** | | copperline | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **PASS** | 3 of 3 cases pass. Slowest case: 147s. One thing I would explore further is that the eval never checks for made-up paths. In my case, the system created a made-up path, which isn't helpful to the team when they are looking for information to remove a blocker.
