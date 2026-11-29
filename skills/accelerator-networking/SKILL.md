---
name: accelerator-networking
description: Turn an accelerator shortlist into a tracked founder-networking pipeline. Use when the user wants to import programs into Twenty, research accelerator staff and alumni, find credible introductions and events, or prepare a review-ready list of enriched LinkedIn contacts and outreach angles.
license: MIT
---

# Accelerator networking

## Start a run

Identify the founder, product stage, program list, target geography, and Twenty workspace. Reuse the user's existing decisions and contact history. Record the run's objective and first set of programs. The worker's job ends with a review-ready contact list.

For a spreadsheet import, read the sheet with a connected tool. Inspect its tab names and headers before mapping fields. Use the original program list for descriptive fields and the decision tab for disposition. Use deadline views for prioritization. Reconcile the current application tracker with existing Twenty records before the first import write. Flag conflicting application evidence for review.

## Reconcile Twenty

Use the existing authorized remote in the official Twenty CLI. Confirm the target workspace with a read-only query and inspect its objects, relationships, custom fields, and enum values before mapping data. Ask the user to perform any new sign-in or authorization step. Leave credential retrieval and entry to the user.

- Upsert companies by verified website domain or explicit existing record. Upsert programs by sponsor, normalized name, and cycle when applicable. Preserve the source reference, location, terms, fit, decision, and deadline confidence in supported fields or notes.
- Match Applications by applicant, program, and cycle or by an existing record reference. Track actionable programs at the stage supported by the evidence. A shortlist decision alone cannot establish or reverse a submission. Preserve application dates, stage, relationships, and notes from prior work. Set aside ambiguous matches for review.
- Reuse People by canonical LinkedIn profile. Add public professional details, why they fit, their next step, and a source. Verify that each contact is linked to the right organization. Use notes or task relations for an alumni connection to a program.
- For requested CRM updates, use one writer per run. Preview the changes, write in bounded batches, verify persisted records, and reconcile a partial write before retrying. Reuse the same record keys on a rerun. Skip unchanged fields and existing notes, tasks, and links.

## Find the best route in

For each selected program, verify current eligibility and application timing on official sources. Find the people who actually scout or run the relevant program and alumni who can speak to the founder's stage. Confirm each identity and program or cohort link before ranking them.

Prioritize a personal introduction only when the founder recognizes a meaningful connection. A LinkedIn mutual is a lead to check. If there is no meaningful introduction path, suggest direct outreach to a relevant alum and a scout. Look for official events, office hours, or open houses. Verify time, admission status, and host on the organizer's page.

Base each draft on what the founder can demonstrate and the specific feedback they want. Give the recipient one question they can answer quickly.

## Prepare for review

Use the existing signed-in LinkedIn browser session for read-only profile, connection, and mutual checks. Return the selected people with their program, role or cohort, fit, verified profile and source links, introduction path if known, observed connection state, and a personalized outreach angle or draft. Flag unknowns. Update the relevant Twenty records when requested and present the shortlist for later approval.

- Keep newly researched contacts at their actual outreach stage. Mark them as researched or ready for review in notes or task fields when available. Preserve prior pending requests, connections, replies, and follow-up records.
- Suggest follow-up timing relative to a future send date. Create dated follow-ups only for contact already supported by evidence, according to the user's policy.
- Record independently confirmed waitlist and registration status separately from event admission. Recommend new events for the user to consider.
- Stop at handing off the list. Sending connection requests or messages, registering for events, and submitting applications belong to separate tasks under explicit user authorization.
- Ask the user to resolve expired sign-in or unresolved identity when it blocks a candidate. Continue independent research and bookkeeping where possible.

Report CRM changes and where to review the list, with links to Twenty records and official event pages. Keep workspace URLs, credentials, spreadsheet IDs, contact data, and outreach logs out of the published skill.
