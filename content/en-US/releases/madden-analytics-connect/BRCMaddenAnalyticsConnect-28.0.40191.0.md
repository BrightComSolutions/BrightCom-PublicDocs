---
title: BRCMaddenAnalyticsConnect 28.0.40191.0
categories: [BRCMaddenAnalyticsConnect, ReleaseNotes]
description: Stock is resent to Madden when sales order lines are deleted, a JSON viewer for web entries, and the retry flag is reset after a sync.
date: 2026-12-09
---

## Release Summary

| Feature | Description | ID |
| --- | --- | ---: |
| Resend stock when sales order lines are deleted | Deleting an item line on a sales order, or the whole order, queues a stock update for the item so available stock in Madden stays in sync. | 34805 |
| JSON viewer on Madden Web Entries | The Madden Web Entries page shows the request and any error response in a JSON viewer. | 22259 |
| Retry flag reset after sync | The retry flag on a sync queue entry is cleared once the entry has been processed. | 31357 |

This version also includes the changes first made available in 28.0.38771.0 (#22259 and #31357).

## Detailed Feature Information

---

### Resend stock when sales order lines are deleted (#34805)

Available stock in Madden is inventory minus the quantity on open sales orders. A new stock message was sent when inventory changed or when the quantity on a sales line changed, but not when a sales line or a whole sales order was deleted, so available stock in Madden stayed too low until the item was synced again. Deleting an item line on a sales order now adds the item, for the line's variant and location, to the Madden sync queue. The next job queue run calculates the stock and sends it through the existing inventory endpoint. The message format and template mapping are unchanged, and nothing is sent to Madden directly while the order is deleted.

### JSON viewer on Madden Web Entries (#22259)

The Madden Web Entries page has two new parts, **JSON Viewer** and **JSON Error Viewer**, that show the request and the error response of the selected entry as formatted JSON, which makes errors returned by Madden easier to read. Numeric static values in templates are also converted more robustly when they are sent as whole numbers.

### Retry flag reset after sync (#31357)

When **Add Retry** was used on a sync queue entry, the flag stayed set after the entry had been processed. It is now cleared, so an entry is only retried once per request.

## Breaking Changes

No breaking changes in this release.

## Bugfixes

| Bug | Description | ID |
| --- | --- | ---: |
| Stock in Madden too low after deleted sales orders | Deleting sales order lines now queues a stock update for the item. | 34805 |
| Retry flag not reset after sync | Add Retry is cleared once the entry has been processed. | 31357 |
