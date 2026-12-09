---
title: BRCConnect 28.0.40192.0
categories: [BRCConnect, ReleaseNotes]
description: Outgoing changes are no longer skipped as duplicates of a payload that never arrived, faster customer identification for incoming orders, and no inventory queue writes when invoicing posted shipments.
date: 2026-12-09
---

## Release Summary

| Feature | Description | ID |
| --- | --- | ---: |
| Duplicate check compares with the delivered payload | An outgoing payload only counts as sent once its entry has been delivered, so a change is no longer skipped because of an earlier send that never arrived. | 33658 |
| Faster customer identification | Unique identification of incoming records matches text values both as received and in lowercase before it falls back to a case-insensitive search. | 34707 |
| No inventory queueing from posted shipments and return receipts | Invoice and credit memo lines created from posted shipment or return receipt lines no longer queue an inventory update. | 34771 |

## Detailed Feature Information

---

### Duplicate check compares with the delivered payload (#33658)

The outgoing duplicate check stored a payload as soon as it was built into an entry. If that entry never arrived, for example because it failed more times than **Webservice Retries** allows or was deleted before it was sent, every later identical change was skipped as a duplicate: the outgoing queue row was marked as synced, but nothing was sent. A built payload is now kept as pending for its entry and only becomes the delivered payload once the entry has been processed. An entry that finishes with a response warning does not count as delivered.

What changes for all tenants:

- A record whose last send never arrived is sent again on its next change, even if the payload is the same.
- While an entry is still on its way, a new change to the same record is always sent, so there can be a little more traffic.
- The per-item price check in Sales Price to Web goes through the same check, honours **Add Retry** and raises BRCCON-0303 instead of skipping silently.

Payloads stored before this release count as delivered. A record that was already hidden by a failed send is sent again when it next changes, or with **Add Retry** or a sync with **Disable Out. Duplicate Check**.

### Faster customer identification (#34707)

When BRC Connect identifies an incoming record, the first pass now matches a text value both as received and in lowercase. A customer whose stored e-mail address contains capital letters is therefore found through the index, instead of falling through to the case-insensitive second pass, which reads the whole Customer table. Code fields, such as item and document numbers, are identified as before. Filter characters such as `&` and `*` in a value are matched literally in the first pass.

The **Case Sensitive Filtering** setting on BRC Content Type Field Setup now has a tooltip that explains what it does: with it turned on, a value that is not found is not searched again regardless of case, so the whole table is never read. Turning it on for the e-mail row avoids the second pass completely, with the trade-off that a value that only differs in case from a stored value is treated as new.

### No inventory queueing from posted shipments and return receipts (#34771)

Creating invoice lines from posted shipment lines (for example with Combine Shipments or Get Shipment Lines) and credit memo lines from posted return receipt lines wrote an inventory update to the outgoing sync queue for every line, although the inventory had already changed when the shipment or receipt was posted. During large invoicing runs these writes could hold locks on the queue and make other processes that change sales lines fail with "Database lock timed out". These lines are now skipped, both when they are created and when they are deleted, for example when the invoice is posted. Inventory updates for real quantity changes on sales lines work as before.

## Breaking Changes

No schema or API breaking changes in this release.

## Bugfixes

| Bug | Description | ID |
| --- | --- | ---: |
| Outgoing changes marked as synced without being sent | A change is no longer skipped as a duplicate of a payload whose entry never arrived. | 33658 |
| Lock timeouts when invoicing posted shipments | Invoice and credit memo lines from posted shipments and return receipts no longer write to the outgoing sync queue. | 34771 |
