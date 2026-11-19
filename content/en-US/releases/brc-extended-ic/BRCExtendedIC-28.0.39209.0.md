---
title: BRCExtendedIC 28.0.39209.0
categories: [BRCExtendedIC, ReleaseNotes]
description: WMS reason-code support for intercompany returns and accurate customer-facing customs values through the intercompany flow.
date: 2026-11-19
---

## Release Summary

| Feature | Description | ID |
| --- | --- | ---: |
| WMS reason codes for intercompany returns | Return flows initiated by the WMS can use reason-code functions when creating the corresponding customer credit documents. | 33273 |
| Customer-facing customs values | Customs value and currency can flow from the originating sales order through intercompany processing to the WMS. | 33783 |

## Detailed Feature Information

---

### WMS reason codes for intercompany returns (#33273)

Intercompany return flows initiated by the WMS can now use the established WMS reason-code functions. This allows configured return-related items and charges to be applied automatically to the customer-facing sales credit document.

### Customer-facing customs values (#33783)

Sales lines now carry dedicated customs value and customs currency information. The value defaults from the customer-facing line amount excluding VAT, while the currency defaults from the sales document and remains editable before intercompany document creation.

The values are transferred through the intercompany flow and are available for existing WMS mapping. Customs documentation can therefore use the customer-facing value instead of the intercompany transfer price. Existing pricing, invoicing, VAT and intercompany pricing behavior is unchanged.

## Breaking Changes

No breaking changes in this release.

## Bugfixes

No bugfixes in this release.
