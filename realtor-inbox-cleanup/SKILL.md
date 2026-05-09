---
name: realtor-inbox-cleanup
description: Use for realtor email cleanup, IMAP mailbox storage reduction, transaction-record preservation, CRM lead/vendor capture, archive-before-delete workflows, and daily inbox triage automation. Applies when cleaning Yahoo/Gmail/Outlook/IMAP inboxes for real estate agents, classifying transaction records versus promotional mail, or managing ongoing scans with local/cloud archives.
metadata:
  short-description: Realtor inbox cleanup and transaction-safe archiving
---

# Realtor Inbox Cleanup

## Core Rule

Classify by transaction context, not keywords alone. Preserve the chain of emails that tells the story of a real estate transaction from inquiry/offer through escrow, documents, closing, or fall-through. If uncertain, classify as `Needs Human Review`.

## First-Time Setup

Ask these before deleting or moving anything:

- Email provider and access method: Yahoo/Gmail/Outlook/direct IMAP.
- Archive destination: local computer, Google Drive, OneDrive/SharePoint, Dropbox/Box, S3-compatible storage, or not sure.
- CRM usage: none, GHL, Salesforce, Follow Up Boss, HubSpot, other.
- Retention policy: default to 5 years for transaction-related material unless user specifies a stricter policy.
- Auto-delete policy: require review folder and training examples before automatic deletion.
- Automation time: prefer a low-usage window, especially after the user's token/limit reset if applicable.

## Archive Destination

Always verify archive policy before deletion.

For local archives:
- Suggest a dedicated folder such as `Documents/Codex/Email Archives/Realtor Inbox Cleanup` unless the user has a preferred location.
- Use zip packages with `.eml` files, `index.csv`, and `README.md`.
- Keep a manifest with source folder, UID/message-id, subject, sender, date, approximate size, archive package, and deletion status.

For cloud archives:
- First check available connectors/plugins.
- If connector works, upload and verify before deletion.
- If connector is missing or broken, create local packages and ask the user to manually upload.
- Do not delete cloud-intended archives unless upload is verified or user confirms manual upload, unless the user explicitly allows deletion after local archive only.

## Categories

### Transaction Preserve

Preserve emails that are part of a real transaction chain:
- Offer received or offer made.
- Counter offer or negotiation.
- Purchase agreement, contract, addendum, disclosure, PEAD, or signed package.
- Escrow instructions, opening escrow, title, closing, or final settlement statement.
- Inspection, appraisal, loan approval, conditional approval, clear-to-close, lender conditions.
- Completed DocuSign, Glide, AuthentiSign, or similar signature-package emails when tied to a transaction.
- Closing congratulations or final wrap-up emails.

Preserve relevant earlier/later emails in the same transaction story using address, thread, sender/recipient, date range, and attachments.

### Active Transaction

Do not move active transaction emails into folders. Star/flag them if possible and leave them in the normal mailbox. Revisit after closing plus 90 days.

### Closed Transaction

After closing plus 90 days, archive/move using:

`Transactions / Closed YYYY / Property Address`

### Fell Through

If there was a real offer, signed document, formal negotiation, or escrow opening but no closing, preserve separately:

`Transactions / Fell Through / Property Address`

Delete/archive under the configured retention policy, default 5 years.

### Inquiry Lead

Zillow, Trulia, Homes, rental portals, property inquiry, and similar lead messages.
- Keep if less than 12 months old or active.
- After 12 months, delete if no transaction started.
- If CRM is configured and real contact information is visible, add to CRM before deletion.
- Do not add masked relay-only contacts unless a real name plus real email or name plus phone is visible.

### CRM Candidate

Only add people to CRM when CRM is configured and the contact is real enough:
- Real name plus real email, or
- Real name plus phone.

For GHL-style CRM tagging, use tags such as:
- `Email Import`
- `Consumer`
- `Realtor`
- `Escrow`
- `Title`
- `Appraisal`
- `Home Inspection`

Avoid vague tags like `AI Managed` or `Transaction Contact`.

### Promotional Tool / Training

Delete after 7 days once trusted:
- DocuSign/Glide/AuthentiSign product updates, webinars, newsletters, tips, trials, training, feature announcements.
- Lead generation boot camps, software promos, marketing newsletters.

Actual signing/completed-package messages are not promotional when tied to a transaction.

### Property Promo Review

Move to `Delete Review`, not immediate delete:
- Open house blasts.
- Just listed/price reduced emails from other realtors.
- Investment deal blasts.
- Realtor property marketing.

Reason: these may later be handed to a property-evaluation workflow.

### System / Auto Reply

Delete after 1 day unless part of active transaction context:
- Out of office.
- Automatic reply.
- Delivery/read receipts with no transaction value.

Email-provider security notices, such as app-password alerts, can be deleted after 7 days unless suspicious.

### Needs Human Review

Use for anything ambiguous, current-year uncertain, or conflicting.

## Learning Folders

Create or use:
- `Delete Review`: likely junk or property promo needing human approval.
- `Auto Delete Examples`: user-placed examples of mail that can be auto-deleted in future.
- `Needs Human Review`: uncertain emails.

Auto-delete learning:
- Normally require 3 similar examples before auto-deleting future matches.
- Exception: if the email provider already placed it in Spam/Bulk and a similar sample exists in `Auto Delete Examples`, delete immediately.

## Workflow

1. Scan folders and estimate storage by folder/year/domain.
2. Identify transaction anchors: offer, contract, escrow, signing, disclosure, inspection, appraisal, approval, settlement, closing.
3. Expand around anchors using address, subject/thread, sender/recipient, dates, and attachments.
4. Build manifests:
   - archive manifest
   - delete manifest
   - CRM import/check manifest
   - review manifest
5. Export archives before deletion when records may matter.
6. Verify archive package or cloud upload.
7. Delete only manifest-listed messages.
8. Rescan storage and produce a concise report.

## Automation Guidance

For daily scans:
- Run at night after user token/limit reset when possible.
- Keep daily work bounded: scan, classify, delete trusted promos/system mail, prepare review lists, and report.
- Do not perform high-risk deletion unless the user has pre-approved the category or the messages are archived first.
- If limits are low, prioritize scan/report and safe delete manifests; defer expensive exports.

Daily report should include:
- Storage estimate.
- Count/size deleted.
- Count/size archived.
- CRM contacts added or skipped.
- Review items needing human decision.
- Any automation limits or connector failures.
