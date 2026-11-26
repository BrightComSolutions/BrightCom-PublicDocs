---
title: BRCExtendedIC 28.0.39534.0
categories: [BRCExtendedIC, ReleaseNotes]
description: Retention policies for BRC Extended IC's activity log, outbox and related tables, plus a new Apply All Retention Policies action.
date: 2026-11-25
---

## Release Summary

| Feature | Description | ID |
| --- | --- | ---: |
| Retention policies for BRC Extended IC log tables | The Activity Log, JSON Outbox, Remote Field Update log and Rename Log Entry tables are now registered with Business Central's Retention Policy framework with default periods suited to each, so old entries are cleaned up automatically on install and upgrade. | 34558 |
| Apply All Retention Policies action | A new, non-promoted **Apply All Retention Policies** action runs all registered policies in one background job that works past the platform's 10,000-rows-per-run limit, for clearing an existing backlog. | 34558 |

## Detailed Feature Information

---

### Retention policies for BRC Extended IC log tables (#34558)

The high-volume Activity Log is now registered with a period per status (debug entries after 7 days, informational after 30 days, warnings and errors kept for 180 days), replacing the previous manual "delete after 7/0 days" actions. The JSON Outbox, Remote Field Update log and Rename Log Entry tables also get default retention periods, chosen so that rows still pending delivery, or still needed by database partners reading through ChangeCompany, are kept long enough. The JSON Inbox is intentionally excluded, since it also stores the partner's current setup records.

### Apply All Retention Policies action (#34558)

Business Central's own retention-policy background job deletes at most 10,000 rows in total per run across every registered policy. The new **Apply All Retention Policies** action, added to the Intercompany Setup page, runs a dedicated background job that works through that cap safely — useful for clearing an existing backlog in one go. It also checks for an already-queued Apply All run before asking for confirmation again.

## Breaking Changes

No schema or API breaking changes in this release.

## Bugfixes

None in this release.
