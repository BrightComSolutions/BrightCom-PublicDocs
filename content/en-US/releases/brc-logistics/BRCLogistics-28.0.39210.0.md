---
title: BRCLogistics 28.0.39210.0
categories: [BRCLogistics, ReleaseNotes]
description: Preserved line discounts during integration-driven quantity changes and additional commercial fields for Inretrn mappings.
date: 2026-11-19
---

## Release Summary

| Feature | Description | ID |
| --- | --- | ---: |
| Preserve line discounts during quantity changes | Existing purchase and sales line discounts are retained when integration processes adjust quantities. | 33646 |
| Additional Inretrn mapping fields | Retail Price and Bundle are available for mapping to outbound Inretrn messages. | 33244 |

## Detailed Feature Information

---

### Preserve line discounts during quantity changes (#33646)

Existing **Line Discount %** values are preserved when BRC Logistics or connected shortage and return flows adjust purchase or sales quantities.

Business Central still performs its standard quantity validation and pricing calculations. If that validation resets an existing line discount solely because the quantity changed, BRC Logistics restores the original discount. This applies to over-receipt, return, outstanding-quantity and shortage-processing flows.

### Additional Inretrn mapping fields (#33244)

**Retail Price** and **Bundle** are now available in the existing BRC Logistics Extras mapping configuration for Inretrn. Once mapped, their values are included in outbound sales order and sales invoice payloads through the standard export process.

Existing mappings continue to work without changes. The update does not add bidirectional synchronization or change mappings for other logistics connectors.

## Breaking Changes

No breaking changes in this release.

## Bugfixes

| Bug | Description | ID |
| --- | --- | ---: |
| Line discounts cleared after quantity updates | Existing line discounts are retained when integration flows change purchase or sales quantities. | 33646 |
