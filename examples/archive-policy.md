# Archive Policy Example

This example is not legal advice. Users should confirm retention obligations with their broker, company, attorney, and local rules.

## Suggested Defaults

- Preserve transaction records for the user's required retention period.
- Prefer archive-before-delete for transaction-context emails.
- Keep original `.eml` files where possible because they preserve headers and attachment evidence.
- Include an `index.csv` or manifest with source folder, message ID/UID, subject, sender, date, approximate size, archive package, and deletion status.

## Example Structure

```text
Email Archives/
  Transactions/
    Closed 2026/
      123 Example St/
        README.md
        index.csv
        originals/
          message-001.eml
        archive.zip
    Fell Through/
      456 Sample Ave/
        README.md
        index.csv
        originals/
```

## Deletion Gates

Before deleting messages, verify one of these:

- Local archive package exists and the user approved deletion after local archive.
- Cloud upload is verified by connector.
- User confirms manual cloud upload completed.

If none of these is true, do not delete transaction-context email.
