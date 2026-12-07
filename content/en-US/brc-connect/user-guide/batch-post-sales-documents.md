---
title: "Batch Post Sales Documents"
linkTitle: "Post Sales Documents"
weight: 36
type: docs
description: >
  Post sales orders, invoices, and credit memos in capped recurring batches with resumable progress and retained errors.
---

# Capped Batch Posting of Sales Documents

Codeunit `12073615` **BRC Batch Post Sales Docs** is a Job Queue version of the standard batch posting reports. It posts at most a configured number of documents per run.

| Standard report | `DocumentType` |
|---|---|
| 296, Batch Post Sales Orders | `Order` |
| 297, Batch Post Sales Invoices | `Invoice` |
| 298, Batch Post Sales Credit Memos | `CreditMemo` |

## Why Use It

The standard reports post every matching document in one run. Customers with tens of thousands of open documents can therefore have Job Queue runs lasting several hours. This codeunit posts a small batch per run, so the job can run often and briefly. It continues where the previous run stopped and keeps document-level errors.

## Setting It Up

Create a Job Queue Entry with these settings:

- **Object Type to Run:** Codeunit
- **Object ID to Run:** `12073615`
- **Parameter String:** For example, `DocumentType=Order;MaxDocuments=200;Ship=true;Invoice=true`
- **Recurring:** Every few minutes. Choose `MaxDocuments` so one run finishes well within the interval.
- Create one entry per document type.
- Do not let two entries post the same documents. Give entries that could overlap the same **Job Queue Category Code** so they cannot run at the same time.

### Parameter String

The parameter string uses semicolon-separated `Key=Value` pairs. Keys are not case sensitive. An unknown key, duplicate key, or unreadable value causes the run to fail before anything is posted; the Job Queue Entry then shows the error.

| Key | Values | Default | Same as in the report |
|---|---|---|---|
| `DocumentType` | `Order`, `Invoice`, `CreditMemo` | `Order` | Selects the report |
| `MaxDocuments` | Whole number above 0 | `100` | New batch limit |
| `Ship` | `true` / `false` | `true` | Ship, orders only |
| `Invoice` | `true` / `false` | `true` | Invoice, orders only |
| `PostingDate` | `yyyy-mm-dd`, `Today`, `WorkDate` | Blank | Posting Date; required with `ReplacePostingDate=true` |
| `ReplacePostingDate` | `true` / `false` | `false` | Replace Posting Date |
| `ReplaceDocumentDate` | `true` / `false` | `false` | Replace Document Date |
| `ReplaceVATDate` | `true` / `false` | `false` | Replace VAT Date |
| `VATDate` | `yyyy-mm-dd`, `Today`, `WorkDate` | `PostingDate` | VAT Date |
| `CalcInvDisc` | `true` / `false` | `false` | Calculate Invoice Discount |
| `Status` | `Open`, `Released` | Any | Status filter |
| `NoFilter` | A filter on No., such as `WEB*` | None | No. filter |

Invoices always post as Report 297 does, and credit memos as Report 298 does. `Ship` and `Invoice` are only allowed for orders. **Print** is not supported because it would run in a background session.

## How a Run Works

1. **Selects documents.** It reads the next documents in No. order after the cursor of this Job Queue Entry, up to `MaxDocuments`, using the configured filters. Documents already scheduled for or being posted through the Job Queue are left out. When there are no more documents after the cursor, it starts a new cycle.
2. **Moves the cursor and commits** before posting, so a run that stops does not select the same documents again.
3. **Posts** with the standard `Sales Batch Post Mgt.RunBatch`, exactly as the report does. Approvals, release, invoice discount, date replacement, **Post with Job Queue**, and event subscribers behave as they do with the report.
4. **Keeps errors.** Each document that fails is logged in the standard **Error Message Register**.

The codeunit checks at most 10 × `MaxDocuments` documents in one run. Documents with nothing to post are skipped and do not count towards `MaxDocuments`.

## Nothing to Post: Skipped, Not Failed

- **Invoices and credit memos** with nothing to post usually indicate a data problem, such as a header without lines. They are logged as warnings in the run's error register, but are not counted as errors.
- **Orders** with nothing to ship or invoice yet are waiting, which is normal. They are counted as skipped.
- If an extension changes the posting rule, the document is also counted as skipped and its message remains in the register.
- Skipped documents are checked again once per cycle.

A document that repeatedly fails, for example because of a blocked customer or pending approval, is tried once per cycle. It does not block the documents behind it.

## Following Up

The **BRC Batch Post Sales Documents** page shows one line per Job Queue Entry:

- The last document checked, when the last run started, how many documents it selected, how many errors it logged, how many it skipped, and how long it took
- When the current cycle started
- Drill-down links for **Last Run Errors** and **Last Run Skipped**

Delete a line to make that Job Queue Entry start from the first document again.

Each run also sends telemetry `BRCCON-0401` with `DocumentType`, `MaxDocuments`, `Documents`, `Errors`, `Skipped`, `DurationMs`, and `CycleRestarted`. It never sends document numbers or customer information. Use it to tune `MaxDocuments`.

## Extending

- `OnAfterSetDocumentFilters`: Add filters before the batch is selected. Filter group 0 on **No.** holds the cursor, so use another field or filter group.
- `OnBeforeRunBatch`: Set additional Sales Batch Post Management parameters.
- `OnAfterRunBatch`: Access the document type, documents selected, and errors for the run.

## Related

The `SALES-ORDER-POST` preset of the [generic batch processor](../batch-processing/) also runs Report 296 in batches. It is being reviewed; use this codeunit for capped sales posting.
