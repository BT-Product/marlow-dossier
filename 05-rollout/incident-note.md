# Incident note: Screen did not answer on go-live day

To: Elena Voss (compliance) and Dana Ruiz (head of commercial banking)
Cc: Priya Shah (relationship manager)
From: the FDE on the Marlow pilot

## What happened, and when

From Monday at 00:02 to 12:22, the system held six files because it could not retrieve Screen statuses from Northline. Northline retired its v2 feed at midnight, but the pilot was not included in the migration to v3. Each request timed out after 30 seconds, causing the system to default to review without a case number.

### Timeline (Monday)

- 00:02 First Screen call with no answer, in the overnight batch.
- 09:04 Go-live run drafts four files. Every Screen call times out.
- 09:30 Priya reports that every draft says Screen review.
- 11:25 Rolled back Sunday's update. Kestrel still timed out on Screen.
- 11:25 Found where it fails: the Screen call gets no answer, since midnight.
- 11:27 Triage call: Fix today.
- 11:30 Holding message to Priya.
- 11:37 Messaged Elena with the evidence.
- 11:52 Elena: Northline moved the feed to v3 at midnight on Sunday. She calls Marlow IT.
- 12:22 Marlow IT points the pilot at the v3 feed.
- 12:25 Re-drafted Kestrel.
- 12:38 Re-drafted every file from the outage window (six files).
- 12:45 Priya confirms the re-drafted queue.

## What we first thought

I think the screen status from Northline is failing, since the network is timing out, because of the firewall rule reload.

## Triage

Fix today. Why: It is Fix today because it's a source system returning nothing. It is not Stop because this problem doesn't reach a customer or the committee, and it cannot wait for the weekly fixes because Kestrel's memo is due at 2 pm.

## Who it affected

Six files in Priya's queue were affected between 00:02 and 09:04: Albury Tooling, Fenmore Dairy, Kestrel Tools, Harbor & Co, Copperline Foods, and Ridgeway Print. Kestrel's 14:00 committee deadline was at risk. No incorrect drafts reached customers or the committee, and no files were incorrectly cleared.

## What we did and what happens next

I isolated the failure to the Northline Screen connection, ruled out Sunday's software update, and worked with Elena and Marlow IT to identify the cause. At 12:22, Marlow IT updated the connection to the v3 feed. I successfully tested Kestrel at 12:25, then re-drafted all six affected files. Priya confirmed the updated queue at 12:45.

By Friday, I will work with Marlow IT and Elena to establish a vendor change notification process that includes the pilot and requires integration testing before a vendor retires an existing feed.

## When you will hear from us again

I will provide another update today at 15:00, confirming whether Kestrel made its committee deadline, whether the Screen integration remains stable, and the progress of our preventive action.
