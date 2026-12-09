---
title: BRCLogistics 28.0.40187.0
categories: [BRCLogistics, ReleaseNotes]
description: Original quantity kept on purchase order archives and posted purchase lines with a new archive line API, length unit conversion for Ongoing, a configurable Ongoing handling mode and a Mintsoft cancel fix.
date: 2026-12-09
---

## Release Summary

| Feature | Description | ID |
| --- | --- | ---: |
| Original quantity on purchase archives and posted lines | BRC Logi Original Quantity is now stored on purchase order archive lines and on posted purchase receipt, invoice, return shipment and credit memo lines, and exposed in a new purchase order archive lines API. | 30737 |
| Length unit conversion for Ongoing | Item length, width, height and volume can be converted between units before they are sent to Ongoing, configured on BRC Logistics Setup. | 33764 |
| Configurable Ongoing handling mode | The handling mode sent with item data to Ongoing can be set per warehouse message instead of always being Set. | 32075 |
| Mintsoft cancel order fix | Cancelling an order in Mintsoft no longer sends the whole order message. | 34764 |

## Detailed Feature Information

---

### Original quantity on purchase archives and posted lines (#30737)

The **BRC Logi Original Quantity** field was stored on purchase lines but was lost once a purchase order was fully invoiced and only existed in the archive. New purchase order archive versions now store the original quantity from the purchase line, so each version keeps it even if the quantity on the order changes later. The value is also stored on posted purchase receipt, purchase invoice, return shipment and purchase credit memo lines. Existing archive records are not backfilled.

A new read-only API, `purchaseOrderArchiveLines`, mirrors the fields of Microsoft's API v2.0 entity and adds `brcLogiOriginalQuantity`:

```text
/api/brightcom/brclogistics/v1.0/companies({companyId})/purchaseOrderArchiveLines
```

The Microsoft `/api/v2.0` endpoint is not changed.

### Length unit conversion for Ongoing (#33764)

Item dimensions can be maintained in one unit in Business Central while Ongoing expects another, for example millimetres and metres. The new **BRC Logistics Length Units** page lists length units with how many metres one unit equals, and default units are created on install and upgrade. On BRC Logistics Setup, **Source Length Unit Code** is the unit that length, width and height are maintained in on the item unit of measure, and **Target Length Unit Code** is the unit Ongoing expects. When both are set, length, width and height are converted before the item is sent to Ongoing, and volume with the cubed factor. Leave both blank to send the values unchanged, as before.

### Configurable Ongoing handling mode (#32075)

The item data sent to Ongoing always used the handling mode Set, which replaces the existing value in Ongoing. When **Extra Field 32** on the warehouse header has a value, that value is now sent as the handling mode instead, for example Add. When it is blank, Set is sent as before.

### Mintsoft cancel order fix (#34764)

When a warehouse order marked for cancellation was sent to Mintsoft, the request still carried the whole order message. A cancel request is now sent without the order content.

## Breaking Changes

No breaking changes in this release.

## Bugfixes

| Bug | Description | ID |
| --- | --- | ---: |
| Mintsoft cancel sent the whole order | Cancelling an order no longer sends the full order message to Mintsoft. | 34764 |
