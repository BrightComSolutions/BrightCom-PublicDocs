---
title: BRCConnect 28.0.39211.0
categories: [BRCConnect, ReleaseNotes]
description: Automatic posting for physical inventory journals and reliable execution, scaling and error reporting for generic batch processing.
date: 2026-11-19
---

## Release Summary

| Feature | Description | ID |
| --- | --- | ---: |
| Automatic physical inventory posting | Physical inventory journals from the connected commerce platform can be posted automatically through a dedicated setup option. | 33694 |
| Reliable generic batch processing | Batch controls now execute their configured posting or cost-adjustment codeunits and retain useful errors and call stacks. | 33763 |

## Detailed Feature Information

---

### Automatic physical inventory posting (#33694)

A new **Post Physical Inventory** option is available on the Item Journal tab in BRC Connect Setup. When enabled, physical inventory journals created through the configured integration flow are posted automatically.

The existing **Post Item Adjustment** option continues to control non-physical inventory journals. When the new option is disabled, physical inventory journals remain available for manual review and posting.

### Reliable generic batch processing (#33763)

Generic batch controls configured for sales-document posting or cost adjustment now execute the configured codeunit instead of completing without processing work.

Batch posting now works on the actual sales documents, skips documents that have nothing to post and continues with eligible documents. Errors are retained with their call stacks, and failed-document counts are reported accurately so operators can diagnose problems and automatic batch scaling can respond correctly.

Existing recurring job queue entries using these controls begin processing work after this update. Use **Test Run (Foreground)** when processing must run in the current user session.

## Breaking Changes

No schema or API breaking changes in this release.

## Bugfixes

| Bug | Description | ID |
| --- | --- | ---: |
| Generic batch controls completed without processing | Codeunit controls now run their configured posting or cost-adjustment process and preserve actionable errors. | 33763 |
