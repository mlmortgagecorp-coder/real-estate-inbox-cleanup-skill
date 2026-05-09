# Classification Examples

These examples show how the skill should think about real-estate email classification.

## Preserve Transaction Context

- `Completed: Please DocuSign 1010 Example Drive`
  - Preserve if tied to a transaction, contract, disclosure, offer, or signed package.

- `Final settlement statement attached`
  - Preserve. Usually closing/escrow/lender evidence.

- `Escrow instructions for Example Ave`
  - Preserve. Escrow instructions often mark the start of an official transaction file.

- `Glide signature request completed`
  - Preserve if tied to a transaction package.

## Review Before Delete

- `Open house this weekend`
  - Property promo review. May be marketing, but may also be useful for deal evaluation.

- `Investment opportunity: 88 units downtown`
  - Property promo review. Do not auto-delete until the user has approved the pattern.

## Delete After Waiting Period

- `RE Technology webinar: lead generation boot camp`
  - Promotional/training. Delete after the configured waiting period once trusted.

- `Automatic reply: out of office`
  - System/auto reply. Delete after the configured waiting period unless part of an active transaction context.

- `Your app password was used`
  - Provider security notice. Delete after the configured waiting period unless suspicious.

## Inquiry Lead

- `Lead is requesting information about 129 E G St`
  - Keep if new or active.
  - If older than the configured inquiry cutoff, delete if no transaction started.
  - If CRM is configured and real contact details are visible, add/check CRM before deletion.
