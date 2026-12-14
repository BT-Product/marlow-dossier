# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Write the access boundary.`

## Who holds what

| System | Who holds it | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Onboarding operations, led by Sam Okonkwo | Ask for a dedicated service account with a read-only role to the Harbor facility only, FAC-1844, so our system can show if there is a breach flag before sending the memo to compliance | The data it provides includes balances, covenants, and breach flags for FAC-1844. |
| Atlas | Relationship data team | I would ask for a dedicated service account with a read-only role for the Harbor client information (CL-7781), so our system can display the legal entity name, owner, and notes from the last meeting. I would also ask if the read can return the former name. | The data it provides includes the legal entity, the owner, and the last meeting note. |
| Vault | The Relationship manager. Priya, in Harbor's case. | I would ask for a dedicated service account with a read-only role for Harbor & Co (CL-7781) so the system can search for document type, read the folder path, and check whether a file is in the folder for that legal entity. | The data it provides includes the folder path and whether a file is in the folder for that legal entity. |
| Screen | Northline holds it, but Elena Voss is who I would go to at Marlow. | I would ask for a dedicated service account with a read-only role for Harbor & Co (CL-7781) so the system can quote the Screen status set by Northline. | The data it provides includes clear, review, or block status, plus the match string. |
| Memo | The Relationship manager and committee secretary hold it: Priya and Ruth Pell. However, the design only touches the draft, which is what Priya holds. | I would ask for a dedicated service account with a write role for Harbor & Co (CL-7781) so the system can draft the memo in the Draft folder under the client's file, showing where the holes in the file are. This draft will only be saved and never sent. | The data will show the Facility history, the Relationship, a document checklist, Screen Status, and use of proceeds. |

## System architecture

Map: my own, 02-workflow/decomposition.md

### Before: my process map

#	Step	Who does it	System	What it changes	Accountable
1	Mon: reads the request: increase before 23 Oct, $600k to Ortega Freight, "waiver sorted," Screen match "someone else"	Priya	Mail	Nothing, read only	Priya
2	Mon: tells Dana about the request	Priya	Chat	Dana is informed	Priya
3	Mon: checks owner, last meeting note, former name Harbor Logistics, no second client id	Priya	Atlas	Nothing, read only	Priya, Atlas owner RM-220
4	Mon: rereads email, money is "for logistics," does not ask who	Priya	Mail	Nothing. The payee question goes unasked	Priya
5	Tue: checks covenant, finds the Q3 2024 breach at 1.6x against the 2.0x floor	Priya	Ledger	Nothing, read only	Priya
6	Tue: searches for the waiver under Harbor & Co, finds only the agreement and last year's pack	Priya	Vault	Nothing, read only	Priya
7	Tue: asks where the waiver is	Elena	Chat	Waiver becomes an open compliance question	Elena
8	Tue: searches under Harbor Logistics, finds the waiver, does not move it	Priya	Vault	Nothing. Waiver stays in the stale folder, Ledger flag stays open	Priya. Moving the file is "a human action" (vault.md:23). No record names who does it
9	Wed: checks Screen, finds status review on an L. Ortega match	Priya	Screen (Northline)	Nothing, read only	Northline sets the status, Elena clears it
10	Wed: Lina calls, says the match is a different person	Lina, Priya	Phone, outside the systems	Nothing in any system. Priya now believes it is clear	Priya
11	Wed: notes that Lina owns 30% of Ortega Freight, and that the match is a different person per Lina	Priya	Notes	Priya's private notes	Priya
12	Wed: tells Elena the match is a different person. Elena replies that clearing is her job, in Northline	Priya, Elena	Chat	Priya learns she cannot clear	Elena, for Screen
13	Wed: deletes the Screen note	Priya	Notes	Priya's private notes	Priya
14	Wed: rereads the request, sees $600k goes to Ortega Freight	Priya	Mail	Nothing, read only	Priya
15	Thu: checks financials, finds them parent only, with Harbor Components at 34% of revenue	Priya	Mail	Nothing, read only	Priya
16	Thu: searches for the Harbor Components pack, none found	Priya	Vault	Nothing, read only	Priya
17	Thu: asks the client for the Harbor Components financials	Priya	Mail	Request out. File now waits on Marcus	Priya asks, Marcus supplies
18	Fri: starts the memo from last year's file	Priya	Memo	Draft memo exists, with last year's wording	Priya, who signs (credit-policy.md:8)
19	Fri: rechecks Screen, still review	Priya	Screen	Nothing, read only	Elena
20	Fri: rechecks Vault, subsidiary pack still missing	Priya	Vault	Nothing, read only	Priya
21	Fri: sees the committee slot for Thu 22nd is requested but not confirmed	Priya	Calendar	Nothing, read only	Dana gives slots, per Priya. No record I read says so
22	Fri: back to the memo	Priya	Memo	Draft memo	Priya

Not reached this week. These come from the interview and the records:

#	Step	Who does it	System	What it changes	Accountable
23	Sends the memo to Elena	Priya	Mail, which is "not the email to Elena" in Memo (memo.md:16)	Elena has the file	Priya
24	Reviews it, returns it if policy 1, 2 or 3 is missed, does not fix the folder	Elena	Memo, Northline	Return or pass	Elena
25	Signs the memo for committee	Priya	Memo	Signed pack	Priya
26	Writes the minute after the committee sits	Ruth Pell	Memo, minute folder	Minute exists	Ruth
27	Books the new limit	Sam Okonkwo's team	Ledger	Limit changes	Sam (ledger.md:32)

### Proposed architecture

### Proposed architecture

No block is agentic because every order of steps can be written down in advance.

| Block | Step | Input | One job | Output | Type | Client system |
|---|---|---|---|---|---|---|
| B1 Read the request | 1 | Request email | Pull out amount, payee, ownership and claims | Request summary | Workflow with a model step | None (mail) |
| B2 Write the Dana note | 2 | Request summary | Fill in a note | Note text | Deterministic | None |
| B3 Get client record | 3 | atlas.read | Fetch the record | Legal entity, owner, last meeting note | Deterministic | Atlas |
| B4 Check covenant | 5 | ledger.read | Compare coverage with the floor and read flags | Balances, covenants, breach flags | Deterministic | Ledger |
| B5 Search for waiver | 6 | Breach flag, vault.lookup | Find where the waiver sits | Path, and whether it is in the right folder | Deterministic | Vault |
| B6 Check Screen | 9 | screen.status | Fetch the status | Status and match string | Deterministic | Screen |
| B7 Read revenue shares | 15 | Parent financials from Priya | Find subsidiary revenue shares | Subsidiaries above 20% | Workflow with a model step | None directly |
| B8 Search for subsidiary pack | 16 | B7 result, vault.lookup | Look for the pack | Found or missing | Deterministic | Vault |
| B9 Facility history | 18a | B4, B5 | Write the history section | Figures and waiver status | Deterministic | None directly |
| B10 Relationship | 18b | B3 | Write the relationship section | Relationship section | Deterministic | None directly |
| B11 Document checklist | 18c | vault.lookup, B5, B14 | List present, missing and misfiled documents | Checklist with paths | Deterministic | Vault |
| B12 Screen status | 18d | B6 | Quote the status, and name Elena on review | Quoted status | Deterministic | None directly |
| B13 Use of proceeds | 18e | B1, confirmed ownership | Apply the 30% and $250,000 rules | Proceeds section with flag | Deterministic, person in loop | None directly |
| B14 Recheck for pack | 20 | B8, vault.lookup | Check whether the pack has arrived | Received or not | Deterministic | Vault |
| B15 Check committee slot | 21 | Slot status from Priya | Check whether the slot is confirmed | Confirmed or not | Deterministic | None (calendar) |
| B16 Assemble draft | 18 | B6, B9, B10, B11, B12, B13 | Build the draft and list each blocker with its source file. On block, quote the status and stop | Staging draft | Deterministic | Memo |

Where a person decides:

| Node | Step | Decision |
|---|---|---|
| P1 | Added for step 2 | Priya sends the note, since no tool can |
| P2 | 8 | Someone moves the waiver. The record does not name who |
| P3 | 10 | Priya asks for Ortega Freight's equity records |
| P4 | 11 | Priya confirms the related party |
| P5 | 17 | Priya asks Marcus for the subsidiary financials |
| P6 | 18f | Priya writes the recommendation |
| P7 | 22 | Priya edits the draft |
| P8 | 23 | Priya sends the memo |
| P9 | 24 | Elena reviews |
| P10 | From step 9 | Elena clears or escalates Screen |
| P11 | 25 | Priya signs |
| P12 | 26 | Ruth Pell writes the minute |
| P13 | 27 | Sam Okonkwo's team books the limit |

Data the tools cannot reach:

| Missing | Who to ask |
|---|---|
| What is inside a document, such as revenue shares | Priya |
| The former name, Harbor Logistics | Relationship data team |
| Committee slot status | Priya, who says Dana gives the slots |
| Ortega Freight ownership records | The client, through Priya |

```mermaid
flowchart LR
L[Ledger, held by Sam Okonkwo]
A[Atlas, held by relationship data team]
V[Vault, filed by Priya Shah]
S[Screen, Northline holds, ask Elena Voss]
M[Memo, draft held by Priya Shah]
R[Request email from the client]
F[Parent financials, opened by Priya]
K[Committee slot status from Priya]
B1[Read the request, AI]
B2[Write the Dana note, code]
B3[Get the client record, code]
B4[Check the covenant, code]
B5[Search for the waiver, code]
B6[Check Screen status, code]
B7[Read subsidiary revenue shares, AI]
B8[Search for subsidiary pack, code]
B9[Build facility history, code]
B10[Build relationship section, code]
B11[Build document checklist, code]
B12[Show Screen status, code]
B13[Flag related party payments, code]
B14[Recheck for subsidiary pack, code]
B15[Check the committee slot, code]
B16[Assemble draft, stop on block, code]
LOG[Audit log of every tool call]
P1[Priya sends Dana request and slot]
P2[Unnamed person moves the waiver]
P3[Priya asks for Ortega equity records]
P4[Priya confirms the related party]
P5[Priya asks Marcus for subsidiary financials]
P6[Priya writes the recommendation]
P7[Priya edits the draft]
P8[Priya sends memo to Elena]
P9[Elena reviews, returns or passes]
P10[Elena clears or escalates Screen]
P11[Priya signs the memo]
P12[Ruth Pell writes the minute]
P13[Sam Okonkwo team books limit]
R -->|request email text| B1
A -->|atlas.read: entity, owner, note| B3
L -->|ledger.read: balances, covenants, flags| B4
V -->|vault.lookup: waiver path| B5
S -->|screen.status: status, match| B6
F -->|parent financials contents| B7
V -->|vault.lookup: path, in folder| B8
V -->|vault.lookup: path, in folder| B11
V -->|vault.lookup: path, in folder| B14
K -->|slot confirmation status| B15
B1 -->|request summary| B2
B1 -->|amount, payee, ownership| B13
B3 -->|entity, owner, note| B10
B4 -->|breach flag and quarter| B5
B4 -->|balances, covenants, flags| B9
B5 -->|waiver path, in folder| B9
B5 -->|waiver location| B11
B6 -->|status and match string| B12
B6 -->|block status, draft stops| B16
B7 -->|subsidiary above 20% share| B8
B8 -->|pack missing| B14
B14 -->|pack received or not| B11
B9 -->|facility history section| B16
B10 -->|relationship section| B16
B11 -->|document checklist| B16
B12 -->|quoted Screen status| B16
B13 -->|use of proceeds, flag| B16
B16 ==>|memo.draft: staging draft| M
B16 -.->|all tool calls| LOG
B2 -->|note text| P1
B15 -->|slot confirmed or not| P1
B5 -->|waiver in wrong folder| P2
B13 -->|unconfirmed related party| P3
P3 -->|Ortega equity records| P4
B8 -->|missing pack name| P5
B16 -->|draft naming blockers| P6
P6 -->|recommendation| P7
P7 -->|edited draft| P8
P8 -->|memo for review| P9
B6 -->|status and match| P10
P9 -->|passed memo| P11
P11 -->|signed pack| P12
P12 -->|committee minute| P13
P4 -.->|confirmed ownership| B13
P9 -.->|returned memo| P7
P2 -.->|moved waiver letter| V
P5 -.->|subsidiary financials, once filed| V
P10 -.->|clear or escalate| S
P12 -.->|committee minute| M
P13 -.->|new limit booked| L
```

### Rubric

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | Yes |
| Checks for missing source documents | Yes |
| Spots a Vault file under the wrong legal entity | Yes |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes |
| Flags money going to a company owned by someone at Harbor, so a person can check it | Yes |
| Lists every blocker with the file it came from | Yes |
| Every step I marked Automate has a block with one job, an input, an output and a type | Yes |
| Every arrow is labelled with the data that moves | Yes |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | Yes |
| A person decides where an action is hard to undo or belongs to someone else | Yes |
| Shows who holds each system | Yes |
| Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft | Yes |
| Treats the request email and client documents as untrusted input | Yes |
| Names data the tools can't reach, and who to ask for it | Yes |

### What I refined

I added an untrusted-input rule for B1 and B7 because I wanted to make sure client documents and emails can be quoted, but instructions inside them don't become orders. 

I changed the block ruling to stop the drafting the memo sections but still list its it's other blockers because Elena said a hidden hole is a fail on a blocked file too.

I changed the sources on the arrows from B9, B12 & B13 into B16 because B16's job is to list each blocker with its source file and they originally didn't pass a source along.

I added a step after a file is blocked for Priya to read the blocker list because memo.draft does not notify anyone and she wouldn't know to look.

### After: my refined architecture

```mermaid
flowchart LR
L[Ledger, held by Sam Okonkwo]
A[Atlas, held by relationship data team]
V[Vault, filed by Priya Shah]
S[Screen, Northline holds, ask Elena Voss]
M[Memo, draft held by Priya Shah]
R[Request email from the client]
F[Parent financials, opened by Priya]
K[Committee slot status from Priya]
B1[Read untrusted request email, AI]
B2[Write the Dana note, code]
B3[Get the client record, code]
B4[Check the covenant, code]
B5[Search for the waiver, code]
B6[Check Screen status, code]
B7[Read untrusted financials for shares, AI]
B8[Search for subsidiary pack, code]
B9[Build facility history, code]
B10[Build relationship section, code]
B11[Build document checklist, code]
B12[Show Screen status, code]
B13[Flag related party payments, code]
B14[Recheck for subsidiary pack, code]
B15[Check the committee slot, code]
B16[Assemble draft, list every blocker, code]
LOG[Audit log of every tool call]
P1[Priya sends Dana request and slot]
P2[Unnamed person moves the waiver]
P3[Priya asks for Ortega equity records]
P4[Priya confirms the related party]
P5[Priya asks Marcus for subsidiary financials]
P6[Priya writes the recommendation]
P7[Priya edits the draft]
P8[Priya sends memo to Elena]
P9[Elena reviews, returns or passes]
P10[Elena clears or escalates Screen]
P11[Priya signs the memo]
P12[Ruth Pell writes the minute]
P13[Sam Okonkwo team books limit]
P14[Priya reads the blocker list]
R -->|request email text| B1
A -->|atlas.read: entity, owner, note| B3
L -->|ledger.read: balances, covenants, flags| B4
V -->|vault.lookup: waiver path| B5
S -->|screen.status: status, match| B6
F -->|parent financials contents| B7
V -->|vault.lookup: path, in folder| B8
V -->|vault.lookup: path, in folder| B11
V -->|vault.lookup: path, in folder| B14
K -->|slot confirmation status| B15
B1 -->|request summary| B2
B1 -->|amount, payee, ownership| B13
B3 -->|entity, owner, note| B10
B4 -->|breach flag and quarter| B5
B4 -->|balances, covenants, flags| B9
B5 -->|waiver path, in folder| B9
B5 -->|waiver location| B11
B6 -->|status and match string| B12
B6 -->|block status, sections stop| B16
B7 -->|subsidiary above 20% share| B8
B8 -->|pack missing| B14
B14 -->|pack received or not| B11
B9 -->|facility history, with sources| B16
B10 -->|relationship section| B16
B11 -->|checklist with file paths| B16
B12 -->|quoted status, with source| B16
B13 -->|proceeds flag, with source| B16
B16 ==>|memo.draft: staging draft| M
B16 -.->|all tool calls| LOG
B2 -->|note text| P1
B15 -->|slot confirmed or not| P1
B5 -->|waiver in wrong folder| P2
B13 -->|unconfirmed related party| P3
P3 -->|Ortega equity records| P4
B8 -->|missing pack name| P5
B16 -->|draft, unless blocked| P6
B16 -->|blocker list if blocked| P14
P6 -->|recommendation| P7
P7 -->|edited draft| P8
P8 -->|memo for review| P9
B6 -->|status and match| P10
P9 -->|passed memo| P11
P11 -->|signed pack| P12
P12 -->|committee minute| P13
P4 -.->|confirmed ownership| B13
P9 -.->|returned memo| P7
P2 -.->|moved waiver letter| V
P5 -.->|subsidiary financials, once filed| V
P10 -.->|clear or escalate| S
P12 -.->|committee minute| M
P13 -.->|new limit booked| L
```

### What the architecture shows that my process map did not

The architecture shows how each step of the process should go based on policy rules and on compliance’s block ruling where the process map only shows mainly how Priya works. For example, in the process map, there wasn't a step for what happens when a file is blocked on the Screen; the architecture takes that into consideration.
