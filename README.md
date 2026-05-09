# Real Estate Inbox Cleanup Skill

AI-assisted inbox cleanup for real estate transaction professionals, with transaction-safe archiving before deletion.

## Who This Is For

This Codex skill is intended for people whose inboxes contain a mix of high-volume marketing, lead notifications, and legally or operationally important transaction records:

- Real estate agents and broker teams
- Mortgage loan originators
- Escrow officers
- Title representatives
- Transaction coordinators
- Real estate assistants and operations teams
- Other professionals involved in property purchase, lending, escrow, title, disclosure, appraisal, inspection, and closing workflows

## What It Does

The skill helps Codex classify and clean up real-estate-related email while preserving transaction records. It is designed around one core safety rule:

> Classify by transaction context, not keywords alone.

It can guide Codex to:

- Scan mailbox storage by folder, year, sender domain, and large messages.
- Identify transaction-context emails such as offers, contracts, disclosures, escrow instructions, appraisals, inspections, loan approvals, settlement statements, and closing emails.
- Preserve transaction chains before and after key documents are signed.
- Separate active, closed, and fell-through transaction records.
- Archive important records locally or to a cloud destination before deletion.
- Route ambiguous emails to human review instead of deleting them.
- Delete or prepare deletion manifests for trusted promotional, system, and stale inquiry emails.
- Optionally prepare CRM contact import/check manifests when real contact details are visible.

## What It Does Not Do

- It does not replace legal, broker, or compliance advice.
- It does not guarantee that every email is safe to delete.
- It should not delete transaction-related records unless the user has confirmed archive and retention rules.
- It is a Codex skill/workflow, not a standalone app.

## Safety Model

The workflow favors preservation and review when uncertain:

- Active transactions stay in the mailbox and are not moved.
- Closed transactions are handled after a cooling period, such as closing plus 90 days.
- Fell-through transactions are preserved separately under the configured retention policy.
- Cloud-intended archive deletion requires verified upload or explicit user confirmation.
- Auto-delete patterns should normally require multiple user-provided examples.

## Skill Files

Install or copy the skill folder into your Codex skills directory:

```text
realtor-inbox-cleanup/
  SKILL.md
  agents/
    openai.yaml
```

The skill name remains `realtor-inbox-cleanup` for compatibility, but the workflow is useful across real estate transaction roles.

## Suggested Setup Questions

Before running cleanup, ask:

- Which email provider and access method will be used?
- Where should archives be stored: local folder, Google Drive, OneDrive, SharePoint, Dropbox, Box, S3-compatible storage, or another location?
- Is a CRM used? If yes, which one?
- What retention policy applies to transaction records?
- Should automation run daily, weekly, or only on demand?
- Which folders should be used for human review and auto-delete training?

## Disclaimer

Retention requirements vary by jurisdiction, broker policy, company policy, and transaction type. Users should confirm their own legal and compliance requirements before deleting email records.
