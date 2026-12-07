# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map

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

### One gap I checked

Priya said on Ortega Freight, "I don't think anything odd is going on," and "I genuinely don't know whether that has to go in the memo." Checking credit-policy.md7 shows that Use of proceeds paid to a related party above $250,000 is disclosed in its own section of the memo, with the person, the company, and the amount. A related party includes a director who owns 30% or more of the payee. The request earmarks "About $600,000" for Ortega Freight. Lina Ortega said she owns 30% of Ortega Freight but still needs documentation to confirm. Screen confirms Lina Ortega is the director of Harbour & Co.

### What my sketch missed

Things that my sketch missed include checking Atlas for owner, legal entity, and former name, the Ledger covenant check, searching vault under both names, readying the request for where the money goes and who is paid, and the related-party disclosure that follows from it, chasing the client for a missing document and the wait that follows, getting a committee slot and Screen as its own blocker, which only Elena clears, in Northline. If we built the system based on my original sketch, Elena would've returned it. This is because, in my sketch, I had Pryia sign off on the memo draft, but she thinks things are in order. Based on the interview, she was going to write and send Memo saying that the L. Ortega was a different person based on Lina telling her on the phone instead of getting a clear status from Screen, she trust the Ortega Freight isn't doing anything odd based on her time with the client instead of asking for the information the company needs to verify, and she thinks that the waiver being in the wrong folder still counts as it being on file. I'm starting to see that the draft should show the blockers instead of waiting on everything to be clear than draft the memo.

## Steps

- _____

## Scores

A tick means the step scores high on that question.

_____

## The step to build first

**_____**

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

_____
