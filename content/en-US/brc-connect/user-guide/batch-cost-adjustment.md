---
title: "Batch Cost Adjustment"
linkTitle: "Cost Adjustment"
weight: 37
type: docs
description: >
  Schedule small-batch inventory cost adjustment with standard Business Central batch handling, retries, and exception tracking.
---

# Scheduled Small-Batch Cost Adjustment

Codeunit `12073616` **BRC Batch Cost Adjustment** adjusts item costs in small batches from the Job Queue. It is the scheduled counterpart of the standard cost adjustment item batches.

## Why Use It

| Standard way | What it does | Limitation |
|---|---|---|
| Report 795, Adjust Cost - Item Entries | Adjusts every item, or one fixed filter, in one run | One long run; a failure in the middle costs the whole night |
| Inventory Cost Adjustment > Item Batches, report 5804, Adjust Cost - Item Buckets | Runs prepared batches in background sessions with a timeout per batch | Someone must create or reset the batches |

This codeunit creates the batches on every run, then runs them with the standard Business Central batch runner. Cost adjustment, timeouts, and splitting remain standard.

## Setting It Up

Create a Job Queue Entry with these settings:

- **Object Type to Run:** Codeunit
- **Object ID to Run:** `12073616`
- **Parameter String:** For example, `ItemsPerBatch=20;MaxBatchesPerRun=10`
- **Recurring:** For example, every 15–30 minutes. Choose values so one run finishes well within the interval.
- Put the existing Report 795 Job Queue Entry **On Hold**.
- Run Report 1002, Post Inventory Cost to G/L, as before unless `PostToGL=true`.

### Parameter String

The parameter string uses semicolon-separated `Key=Value` pairs. Keys are not case sensitive. An unknown key, duplicate key, or unreadable value causes the run to fail before anything happens.

| Key | Values | Default | Meaning |
|---|---|---|---|
| `ItemsPerBatch` | 1–1000 | `20` | Number of unadjusted items per batch |
| `MaxBatchesPerRun` | 1–1000 | `10` | Number of batches queued per run |
| `TimeoutMinutes` | 1–720 | `60` | Time limit per batch when `Background=true` |
| `MaxRetries` | 0–100 | `3` | Number of times a failed batch is split and retried |
| `PostToGL` | `true` / `false` | Inventory Setup **Automatic Cost Posting** | Post adjustments to the general ledger |
| `Background` | `true` / `false` | `true` | Run each batch in its own session with a timeout, or in the Job Queue session without the timeout |

## How a Run Works

1. **Waits for other runs.** If a batch is running, the run stops. A batch running for more than twice its timeout plus 30 minutes is treated as timed out.
2. **Cleans up.** It removes successful batches and failed or timed-out multi-item batches whose items are planned again or split into new batches. It also removes single-item failures whose item has since been adjusted.
3. **Plans.** It selects items where **Cost is Adjusted** is **No** and which are not excluded from cost adjustment, in item-number order. Each batch is a range of `ItemsPerBatch` items.
4. **Runs** every not-started batch with the standard batch runner, including halves of batches that fail during the run.

Small batches settle cost that flows between items, such as assemblies, production, and transfers, over the following runs. An item that becomes unadjusted again is picked up in a later run.

## Handling Exceptions

When a batch fails, the standard runner splits it until the failing item is on its own. That single-item batch remains **Failed** or **Timed out** on **Inventory Cost Adjustment > Item Batches**, with the item, error, and call stack. Later runs skip these exception items.

- **Investigate an exception:** Open Item Batches, read **Last Error**, and open the cost adjustment logs from Inventory Cost Adjustment.
- **Retry an exception:** Select its batch and choose **Reset**. The next run attempts it again.
- **Exclude an item permanently:** Set **Excluded from Cost Adjustment** on the item.

Batches created manually on Item Batches are handled the same way: not-started batches run with the next scheduled run, and finished batches are cleaned up. This job is intended to be the only process working with these batches.

## Telemetry

Telemetry event `BRCCON-0402` is emitted per run with:

`ItemsPerBatch`, `MaxBatchesPerRun`, `Batches`, `BatchesSucceeded`, `BatchesFailed`, `ExceptionItems`, `DurationMs`, `Background`, and `SkippedBecauseRunning`.

Item numbers are not sent. Microsoft's own cost adjustment telemetry and logs continue to work as usual.

## Testing

The automated tests cover parameters, planning, exceptions, cleanup, and waiting rules. A full run through Microsoft's batch runner is not tested automatically because it would adjust every item in the test company. Test one batch in a sandbox before using this feature in production.
