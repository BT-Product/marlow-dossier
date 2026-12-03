# Day-one pitch

> Module 1 · Choose the Right Client and Pitch the Plan

Marlow, commercial onboarding. Your first meeting with the sponsor.

## 1. The problem or the use case

Marlow's loan files are taking too long to process and are being bounced back due to compliance issues. Issues include missing source documents, Vault files under the wrong legal entity, unresolved Screen status, and undisclosed related-party use of proceeds.

## 2. How the work is done today

The request comes in, 

The relationship manager starts a file. They collect the client's documents and draft a memo explaining the request. The documents get filed. They're stored in a system called Vault, under the correct legal entity.

Compliance checks run. A screening system called Screen checks the client and connected parties. If the memo has gaps, they send it back.

The pack goes to committee.

## 3. A rough system sketch

```mermaid
flowchart TD
    A["Client's request for a facility"] --> C["System drafts a memo explaining the request"]
    B["Documents needed"] --> C
    C --> D["Relationship manager checks and approves the memo<br/>(Priya, for Harbor & Co)"]
    D --> E["System files the documents and sends to compliance"]
    E --> F{"Compliance checks"}
    F -->|"Approved"| S["Relationship manager signs the pack for committee<br/>(Priya, for Harbor & Co)"]
    S --> G["System sends the pack to the credit committee"]
    G --> H["Credit committee"]
    F -->|"Not approved, with the reason"| I["System learns from the reason and improves the file"]
    I --> J["System tells the relationship manager why it was returned<br/>and what was improved"]
    J --> K["Relationship manager approves again"]
    K --> F
```

## 4. How we will know it works

15 consecutive files are ready in a median of 5 days or less while no file comes back from compliance for any of four reasons: a missing document, a document filed under the wrong company, an unresolved Screen check, or an undisclosed related-party use of the money.

## 5. What we don't know yet

1. I would want to know where the 11-day clock starts and stops, and also what it includes.
2. I would want to know from Priya what docs are needed from the client and what the most missed docs or info that cause her to have to follow up with the client or cause compliance to bounce back.
3. I would want to know what compliance is looking for and examples of what failed and succeeded in the past so that we can train the system on what compliance wants.

## 6. The ask

I need Dana to approve the slice and let me know when the 15 files start.
I need Sam to show me the workflow and where the 11-day clock starts and stops.
I need compliance to give me case examples of files that failed and succeeded in the last 6 months.
