---
title: BRCLogistics 28.0.39536.0
categories: [BRCLogistics, ReleaseNotes]
description: Per-document-type retention policies for BRC Logistics warehouse messages, plus a new Apply All Retention Policies action, replacing the old manual cleanup routine.
date: 2026-11-25
---

## Release Summary

| Feature | Description | ID |
| --- | --- | ---: |
| Per-document-type retention policies | BRC Logistics warehouse messages are grouped by document type (poll requests, inventory snapshots, item master pushes, incoming files, master data) and cleaned up automatically on periods suited to each group, instead of one generic age cut-off. | 34556 |
| Apply All Retention Policies action | A new, non-promoted **Apply All Retention Policies** action runs all registered policies in one background job that works past the platform's 10,000-rows-per-run limit, for clearing an existing backlog. | 34556 |
| Retired manual cleanup routine | The old hard-coded `CheckAndDeleteOldTransactions` cleanup is retired in favour of the retention policy, and its **Delete Old Transactions after** setting is migrated into the new default periods. | 34556 |

## Detailed Feature Information

---

### Per-document-type retention policies (#34556)

The BRC Logi Warehouse Header table holds many different document types with very different value: status-poll requests are created on every job run and are worthless after a few days, while order messages are audit material. A single retention period isn't enough for a table like this. This release groups document types (poll requests, inventory snapshots, item master pushes, incoming files, master data, and posted shipment/return receipt info) and applies a default retention period per group, with protections so the newest completed row per type is never removed. Cascading tables (lines, packages, errors) clean up alongside their header.

### Apply All Retention Policies action (#34556)

Business Central's own retention-policy background job deletes at most 10,000 rows in total per run across every registered policy. The new **Apply All Retention Policies** action on the BRC Logi Setup list runs a dedicated background job that works through that cap safely — useful for clearing an existing backlog in one go.

### Retired manual cleanup routine (#34556)

The old `CheckAndDeleteOldTransactions` routine, which ran at the end of every job and used the **Delete Old Transactions after** setting, is retired now that the retention policy covers the same ground. The existing setting's value is migrated into the new default periods, so behaviour carries over without a manual step.

## Breaking Changes

No schema or API breaking changes in this release.

## Bugfixes

| Bug | Description | ID |
| --- | --- | ---: |
| Warehouse Line deletion removed every package on the document | Deleting a single Warehouse Line previously removed every package linked to the document, because the `OnDelete` trigger filtered on Line No. without a value. Only the packages for the line being deleted are now removed. | 34556 |
