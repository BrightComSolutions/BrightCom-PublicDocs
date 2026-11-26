---
title: BRCExtendedOrderManagement 28.0.39535.0
categories: [BRCExtendedOrderManagement, ReleaseNotes]
description: A retention policy for the BRC EOM Post Order Log, plus a new Apply All Retention Policies action, replacing the existing manual log clearing.
date: 2026-11-25
---

## Release Summary

| Feature | Description | ID |
| --- | --- | ---: |
| Retention policy for the Post Order Log | The BRC EOM Post Order Log is now registered with Business Central's Retention Policy framework, using the existing **Clear Log Date Calculation** setting (or 3 months by default) so handled entries are cleaned up automatically. | 34559 |
| Apply All Retention Policies action | A new, non-promoted **Apply All Retention Policies** action on the BRC EOM Auto Post Doc. Setup page runs the policy in a background job that works past the platform's 10,000-rows-per-run limit, for clearing an existing backlog. | 34559 |

## Detailed Feature Information

---

### Retention policy for the Post Order Log (#34559)

The BRC EOM Post Order Log now has a default retention policy covering entries that were handled without error, using the existing **Clear Log Date Calculation** setting (for example `<-1M>`) where one is configured, or 3 months otherwise. Defaults are created on install as well as on upgrade.

### Apply All Retention Policies action (#34559)

Business Central's own retention-policy background job deletes at most 10,000 rows in total per run across every registered policy. The new **Apply All Retention Policies** action, added next to the existing **Clear Log** action on BRC EOM Auto Post Doc. Setup, runs a dedicated background job that works through that cap safely — useful for clearing an existing backlog in one go. The previous `ClearAutoPostingLog` routine that ran after every posting run is retired in favour of the new policy.

## Breaking Changes

No schema or API breaking changes in this release.

## Bugfixes

None in this release.
