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

_____

```mermaid
_____
```

### Rubric

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | _____ |
| Checks for missing source documents | _____ |
| Spots a Vault file under the wrong legal entity | _____ |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | _____ |
| Flags money going to a company owned by someone at Harbor, so a person can check it | _____ |
| Lists every blocker with the file it came from | _____ |
| Every step I marked Automate has a block with one job, an input, an output and a type | _____ |
| Every arrow is labelled with the data that moves | _____ |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | _____ |
| A person decides where an action is hard to undo or belongs to someone else | _____ |
| Shows who holds each system | _____ |
| Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft | _____ |
| Treats the request email and client documents as untrusted input | _____ |
| Names data the tools can't reach, and who to ask for it | _____ |

### What I refined

_____

### After: my refined architecture

```mermaid
_____
```

### What the architecture shows that my process map did not

_____
