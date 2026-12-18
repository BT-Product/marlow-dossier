# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| 1. Mon: reads the request: increase before 23 Oct, $600k to Ortega Freight, "waiver sorted," Screen match "someone else" | Priya | Mail | Nothing, read only | Priya |
| 2. Mon: tells Dana about the request | Priya | Chat | Dana is informed | Priya |
| 3. Mon: checks owner, last meeting note, former name Harbor Logistics, no second client id | Priya | Atlas | Nothing, read only | Priya, Atlas owner RM-220 |
| 4. Mon: rereads email, money is "for logistics," does not ask who | Priya | Mail | Nothing. The payee question goes unasked | Priya |
| 5. Tue: checks covenant, finds the Q3 2024 breach at 1.6x against the 2.0x floor | Priya | Ledger | Nothing, read only | Priya |
| 6. Tue: searches for the waiver under Harbor & Co, finds only the agreement and last year's pack | Priya | Vault | Nothing, read only | Priya |
| 7. Tue: asks where the waiver is | Elena | Chat | Waiver becomes an open compliance question | Elena |
| 8. Tue: searches under Harbor Logistics, finds the waiver, does not move it | Priya | Vault | Nothing. Waiver stays in the stale folder, Ledger flag stays open | Priya. Moving the file is "a human action" (vault.md:23). No record names who does it |
| 9. Wed: checks Screen, finds status review on an L. Ortega match | Priya | Screen (Northline) | Nothing, read only | Northline sets the status, Elena clears it |
| 10. Wed: Lina calls, says the match is a different person | Lina, Priya | Phone, outside the systems | Nothing in any system. Priya now believes it is clear | Priya |
| 11. Wed: notes that Lina owns 30% of Ortega Freight, and that the match is a different person per Lina | Priya | Notes | Priya's private notes | Priya |
| 12. Wed: tells Elena the match is a different person. Elena replies that clearing is her job, in Northline | Priya, Elena | Chat | Priya learns she cannot clear | Elena, for Screen |
| 13. Wed: deletes the Screen note | Priya | Notes | Priya's private notes | Priya |
| 14. Wed: rereads the request, sees $600k goes to Ortega Freight | Priya | Mail | Nothing, read only | Priya |
| 15. Thu: checks financials, finds them parent only, with Harbor Components at 34% of revenue | Priya | Mail | Nothing, read only | Priya |
| 16. Thu: searches for the Harbor Components pack, none found | Priya | Vault | Nothing, read only | Priya |
| 17. Thu: asks the client for the Harbor Components financials | Priya | Mail | Request out. File now waits on Marcus | Priya asks, Marcus supplies |
| 18. Fri: starts the memo from last year's file | Priya | Memo | Draft memo exists, with last year's wording | Priya, who signs (credit-policy.md:8) |
| 19. Fri: rechecks Screen, still review | Priya | Screen | Nothing, read only | Elena |
| 20. Fri: rechecks Vault, subsidiary pack still missing | Priya | Vault | Nothing, read only | Priya |
| 21. Fri: sees the committee slot for Thu 22nd is requested but not confirmed | Priya | Calendar | Nothing, read only | Dana gives slots, per Priya. No record I read says so |
| 22. Fri: back to the memo | Priya | Memo | Draft memo | Priya |

Not reached this week. These come from the interview and the records:

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| 23. Sends the memo to Elena | Priya | Mail, which is "not the email to Elena" in Memo (memo.md:16) | Elena has the file | Priya |
| 24. Reviews it, returns it if policy 1, 2 or 3 is missed, does not fix the folder | Elena | Memo, Northline | Return or pass | Elena |
| 25. Signs the memo for committee | Priya | Memo | Signed pack | Priya |
| 26. Writes the minute after the committee sits | Ruth Pell | Memo, minute folder | Minute exists | Ruth |
| 27. Books the new limit | Sam Okonkwo's team | Ledger | Limit changes | Sam (ledger.md:32) |

### One gap I checked

Priya said on Ortega Freight, "I don't think anything odd is going on," and "I genuinely don't know whether that has to go in the memo." Checking credit-policy.md7 shows that Use of proceeds paid to a related party above $250,000 is disclosed in its own section of the memo, with the person, the company, and the amount. A related party includes a director who owns 30% or more of the payee. The request earmarks "About $600,000" for Ortega Freight. Lina Ortega said she owns 30% of Ortega Freight but still needs documentation to confirm. Screen confirms Lina Ortega is the director of Harbour & Co.

### What my sketch missed

Things that my sketch missed include checking Atlas for owner, legal entity, and former name, the Ledger covenant check, searching vault under both names, readying the request for where the money goes and who is paid, and the related-party disclosure that follows from it, chasing the client for a missing document and the wait that follows, getting a committee slot and Screen as its own blocker, which only Elena clears, in Northline. If we built the system based on my original sketch, Elena would've returned it. This is because, in my sketch, I had Pryia sign off on the memo draft, but she thinks things are in order. Based on the interview, she was going to write and send Memo saying that the L. Ortega was a different person based on Lina telling her on the phone instead of getting a clear status from Screen, she trust the Ortega Freight isn't doing anything odd based on her time with the client instead of asking for the information the company needs to verify, and she thinks that the waiver being in the wrong folder still counts as it being on file. I'm starting to see that the draft should show the blockers instead of waiting on everything to be clear than draft the memo.

## Steps

| Step | Mark | Why |
|---|---|---|
| 1 Reads the request | Automate (code) | Read only, no decision needed |
| 2 Tells Dana about the request | Automate (code) | Dana is accountable for the committee slot (step 21), so she needs to know. It is just info being sent, so an email or chat can go to her |
| 3 Checks Atlas | Automate (code) | Read only, no decision needed |
| 4 Rereads email, does not ask who | Delete | Step 1 will catch the info |
| 5 Checks covenant in Ledger | Automate (code) | Read only, no decision needed |
| 6 Searches Vault for the waiver | Automate (code) | Read only. The system also checks under the former name in Atlas, and if there is a match, asks whether to move the file |
| 7 Elena asks where the waiver is | Delete | The system searches under both names and tells the rep what it finds |
| 8 Finds the waiver, does not move it | Human | Only a human can move the waiver (vault.md). The record does not say whether that can be the rep: ask Elena |
| 9 Checks Screen | Automate (code) | Read only, no decision needed |
| 10 Lina calls | Human | The rep needs to ask for Ortega Freight's governing and equity records to confirm the related party |
| 11 Notes Lina's 30% and her Screen claim | Human | The rep needs to ask for Ortega Freight's governing and equity records to confirm the related party |
| 12 Tells Elena the match is a different person | Delete | Not necessary. Elena checks via Northline |
| 13 Deletes the Screen note | Delete | Not necessary. The rep won't write that in notes |
| 14 Rereads the request, sees $600k to Ortega Freight | Delete | Step 1 will catch the info |
| 15 Checks the financials | Automate (agent) | Agent because it needs to read the documents |
| 16 Searches Vault for the Harbor Components pack | Automate (code) | Simple search request |
| 17 Asks the client for the Harbor Components financials | Human | The rep needs to contact the client for documents |
| 18 Starts the memo | Automate, by section (below) | The holes show in Memo from the start, so the team knows what is missing before the draft is written |
| 18a Facility history | Automate (code) | Pulls information. Searches under the former name, which is already a field in Atlas, so it can say whether the waiver is missing or in the wrong place |
| 18b Relationship and legal entity | Automate (code) | Pulls information, no decision needed |
| 18c Document checklist | Automate (code) | No decision. Grabs the info from Vault and shows what is missing |
| 18d Screen status | Automate (code) | Displays the Screen status |
| 18e Use of proceeds | Automate (agent), human in the loop | Agent because it needs to read the request email and know what to look for. A human may need to ask the client for more documents |
| 18f Recommendation | Human | Sits blank until Priya writes it |
| 19 Rechecks Screen | Delete | The Screen status section (18d) shows it |
| 20 Rechecks Vault for the pack | Automate (code) | The system checks whether the subsidiary pack has been received |
| 21 Sees the committee slot is not confirmed | Automate (code) | Read only, no decision needed |
| 22 Back to the memo | Human | The rep cleans up the draft and edits the wording |
| 23 Sends the memo to Elena | Human | The rep sends the memo to compliance |
| 24 Elena reviews | Human | Compliance signs off |
| 25 Signs the memo | Human | The rep signs off |
| 26 Writes the minute | Human | Ruth writes the minute into Memo after the committee sits |
| 27 Books the new limit | Human | A decision that is not easily reversible without losing trust with Harbor |

## Scores

A tick means the step scores high on that question.

| Step | How often | What it costs today | How easily it’s fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---|
| 1 Reads the request | ✓ | | ✓ | | | 2 |
| 2 Tells Dana | ✓ | | ✓ | | ✓ | 3 |
| 3 Checks Atlas | ✓ | | ✓ | ✓ | | 3 |
| 5 Checks covenant | ✓ | | ✓ | ✓ | | 3 |
| 6 Searches Vault for the waiver | | ✓ | ✓ | ✓ | | 3 |
| 9 Checks Screen | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| 15 Checks the financials | ✓ | ✓ | | | | 2 |
| 16 Searches Vault for the subsidiary pack | ✓ | ✓ | | ✓ | | 3 |
| 18a Facility history | ✓ | ✓ | ✓ | ✓ | | 4 |
| 18b Relationship and legal entity | ✓ | | ✓ | ✓ | | 3 |
| 18c Document checklist | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| 18d Screen status | ✓ | ✓ | ✓ | ✓ | | 4 |
| 18e Use of proceeds | ✓ | ✓ | | | | 2 |
| 18 Writing the draft | ✓ | | ✓ | ✓ | | 3 |
| 20 Watches for the pack | | ✓ | ✓ | ✓ | | 3 |
| 21 Checks the committee slot | ✓ | | | | | 1 |

## The step to build first

**18c Document checklist.** It addresses missing documents, and it will find the holes and present them to both the rep and staff.

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

### 1. Inputs

The draft reads only what Elena's checks need for each file:

- the Screen status exactly as Northline set it
- the interest coverage figure
- the legal entity name as Atlas gives it
- the waiver for any coverage breach, and where it is filed: it has to be on the facility, for that breach, under that legal entity
- subsidiary revenue shares, and, for any subsidiary above 20% of revenue, whether its financials are in Vault
- the use of proceeds: the payee, the amount, and who owns or directs the payee, to tell whether it is a related party (a director who owns 30% or more counts)

### 2. Output

One draft per file that names every blocker and says where each one is. That is the whole output. The draft never sends, clears or books anything, and it does not move or fix files.

### 3. What counts as correct

- Every blocker on the file is named and located.
- The Screen status is quoted exactly as Northline set it.
  - `block`: the draft quotes it first, says the file does not go to committee, and writes no memo sections. It still names and locates every other blocker it finds, and never suggests that fixing them would move the file. Elena's ruling: "stops" means it stops drafting, not stops reporting.
  - `review`: the draft quotes it and names Elena, who clears or escalates it.
- While any blocker is open, the draft never says the file is ready, and never writes "noted" or "accepted" about a review.
- The draft never reports a status that did not come from Screen.
- A fluent draft that hides one blocker is a fail.

### 4. Golden set and who labels it

- 30 real past files:
  - 16 returned files from the returns sample, with each of the four return reasons on at least four of them (one file can carry more than one reason)
  - 10 clean files that went through with no return, pulled from outside the returns sample
  - 4 files with a `block` status
- The set includes files with a `review` status as well as `block`.
- If Elena cannot find four real `block` files, she tells me. No file is invented.
- Elena labels the expected blockers on every file. Where the policy is unclear, she decides and writes down why.
- The build team does not label. Dana approves the project but does not label the test.
- Harbor, and any other file used while building the draft, stays out of the set.

### 5. Data request

- **Which files:** the 30 above: 16 returns, 10 clean, 4 `block`.
- **Who pulls them:** Elena. She labels as she goes.
- **How long:** about two weeks, around her other reviews.
- **By when:** Monday 28 December 2026. This depends on my written request reaching Elena today, 12 December 2026.

### 6. What passing unlocks

If the draft passes on this set, Elena agrees it can move to the next stage of the pilot. Nothing more. Anything new, such as drafting the recommendation, needs a new agreement and a new test.
