---
title: "Batch Processing"
linkTitle: "Batch Processing"
weight: 35
type: docs
description: >
  Process large volumes of Business Central data in manageable batches with dynamic scaling, performance learning, and error isolation.
---

# BRC Generic Batch Processing System

## Overview

The BRC Generic Batch Processing System provides a framework for processing large volumes of data in small, manageable batches with **dynamic scaling** that learns and optimizes performance over time.

For the focused implementations, see:

- [Batch Post Sales Documents](../batch-post-sales-documents/) for capped posting of sales orders, invoices, and credit memos.
- [Batch Cost Adjustment](../batch-cost-adjustment/) for scheduled small-batch inventory cost adjustment.

## Key Features

- **Dynamic Batch Sizing**: Automatically adjusts batch sizes based on performance
- **Single-Threaded Safety**: Avoids parallel processing conflicts while maintaining efficiency
- **Generic Framework**: Works with any Codeunit, Report, or XMLport
- **Performance Learning**: Tracks statistics and optimizes over time
- **Error Isolation**: Individual record failures do not stop the entire batch
- **Job Queue Integration**: Uses standard Business Central scheduling and retry mechanisms

## How It Works

1. **Control Record**: Defines what object to run, target performance, and scaling parameters
2. **Generic Processor**: Executes the specified object with the current batch size
3. **Performance Tracking**: Measures runtime and success rate, then adjusts the batch size
4. **Dynamic Scaling**: Increases the batch size if processing is too fast and decreases it if processing is too slow

## Quick Start: Sales Order Posting

> For capped posting of sales orders, invoices, and credit memos, use [Batch Post Sales Documents](../batch-post-sales-documents/). The `SALES-ORDER-POST` preset is being reviewed.

### Step 1: Create Default Processors

1. Open **BRC Connect Setup**.
2. Choose **Setup Default Batch Processors**.
3. This creates preconfigured processors for:
   - **Sales Order Posting** (`SALES-ORDER-POST`)
   - **Purchase Order Posting** (`PURCH-ORDER-POST`)
   - **Cost Adjustment** (`COST-ADJUST`)

### Step 2: Configure the Processor

1. Choose **Batch Process Control** from the setup page.
2. Find the **SALES-ORDER-POST** entry.
3. Review or adjust these settings:
   - **Current Batch Size**: Starting point; the default is 50.
   - **Min/Max Batch Size**: Boundaries; the defaults are 10 and 200.
   - **Target Runtime**: Desired processing time; the default is 5 minutes.
   - **Parameter String**: Controls what gets posted; the default is released orders with shipment and invoicing.

### Step 3: Create a Job Queue Entry

1. Select the **SALES-ORDER-POST** row.
2. Choose **Create Job Queue Entry**.
3. Review the generated settings:
   - **Object**: BRC Generic Batch Processor
   - **Parameter**: `SALES-ORDER-POST`, which links to the control record
   - **Interval**: Based on the target runtime
   - **Status**: On Hold
4. Adjust the schedule as needed, then set **Status** to **Ready**.

### Step 4: Monitor and Tune

1. Monitor the **Performance Statistics** factbox for current data.
2. Check these metrics:
   - **Last Runtime**: Should approach the target runtime.
   - **Last Success Rate**: Should remain high, typically above 90%.
   - **Current Batch Size**: Adjusts automatically over time.

## Example Configurations

### Sales Order Posting

```text
Code: SALES-ORDER-POST
Description: Sales Order Batch Posting
Object Type: Report
Object ID: 296 (Batch Post Sales Orders)
Parameter String: Ship=true;Invoice=true;DocumentType=Order;Status=Released

Current Batch Size: 75 (learned from 50 starting point)
Target Runtime: 5 minutes
Last Runtime: 4.8 minutes
Last Success Rate: 98.5%
```

### Cost Adjustment Processing

```text
Code: COST-ADJUST
Description: Item Cost Adjustment Batch
Object Type: Report
Object ID: 795 (Adjust Cost - Item Entries)
Parameter String: PostToGL=true;ByItemCommit=true;PriorityFilter=HIGH_VOLUME

Current Batch Size: 12 items (learned from 15 starting point)
Target Runtime: 10 minutes
Last Runtime: 9.2 minutes
Last Success Rate: 95.0%
```

Cost adjustment typically uses:

- Fewer items per batch (5–50 rather than 10–200)
- A longer target runtime because each item can require more processing
- Priority filtering to focus on high-transaction items
- Item-by-item commits for better error isolation

## Parameter String Format

The parameter string uses semicolon-separated `key=value` pairs.

### Sales Orders

```text
Ship=true;Invoice=true;DocumentType=Order;Status=Released;ReplacePostingDate=false;CalcInvDisc=true
```

### Purchase Orders

```text
Receive=true;Invoice=true;DocumentType=Order;Status=Released
```

### Cost Adjustment

```text
PostToGL=true;ByItemCommit=true;PriorityFilter=HIGH_VOLUME;IncludeBlocked=false;ItemFilter=ITEM001..ITEM999
```

Supported priority filters include:

- **HIGH_VOLUME**: Process items with many recent transactions first
- **COST_ADJUSTED_NEEDED**: Process items flagged as needing cost adjustment
- **NONE**: Process all items in item-number order

## Scaling Behavior

### Default Thresholds

- **Scale up**: If runtime is less than 60% of the target, increase the batch size by 10.
- **Scale down**: If runtime is greater than 120% of the target, decrease the batch size by 10.
- **Boundaries**: Always respect the configured minimum and maximum batch sizes.

### Example Scaling Sequence

```text
Run 1: 50 orders → 3 minutes → Too fast → Scale up to 60
Run 2: 60 orders → 4 minutes → Still fast → Scale up to 70
Run 3: 70 orders → 5.5 minutes → Slightly slow → Scale down to 60
Run 4: 60 orders → 4.8 minutes → On target → No change
```

## Troubleshooting

### No orders are being processed

- Check that **Active** is set to **Yes** on the control record.
- Verify that the Job Queue Entry **Status** is **Ready**.
- Check that the Job Queue Entry **Parameter String** matches the control **Code**.
- Ensure that released sales orders are available.

### The batch size keeps decreasing

- Complex or large orders may require smaller batches; this can be normal adaptation.
- Consider increasing **Target Runtime** if processing needs more time.
- Check **Last Error Message** for failures.

### Processing is too slow

- Increase **Max Batch Size** to allow larger batches.
- Decrease **Target Runtime** to encourage shorter runs.
- Check whether Report 296 is the bottleneck.

### Errors occur during posting

- Check **Last Error Message** for details.
- Individual order failures are tracked without stopping the batch.
- Review sales orders for approval status and missing data.

## Running Capped Batch Codeunits from a Control

A control with **Object Type** set to **Codeunit** can run the capped batch codeunits:

- **BRC Batch Post Sales Docs** (`12073615`)
- **BRC Batch Cost Adjustment** (`12073616`)

The following rules apply:

- **Parameter String** contains the codeunit's parameters, such as `DocumentType=Order` or `MaxBatchesPerRun=5;Background=false`.
- **Current Batch Size** becomes `MaxDocuments` for `12073615` or `ItemsPerBatch` for `12073616`, so automatic scaling continues to work. A parameter string that sets the key itself takes precedence.
- For `12073615`, each control has its own cursor based on the control's SystemId.
- Processed records are the selected documents or batches. Errors are the documents or batches that failed.
- A run with errors counts as failed and shows the first error and its call stack.
- `Background` is supported only by `12073616`. `12073615` rejects it as an unknown key.
- **Test Run (Foreground)** on the control page runs in the current session. For `12073616`, it uses `Background=false` regardless of the parameter string. Use it when background sessions cannot be started, for example as a delegated administrator.
- A Job Queue Entry that runs the control uses the parameter string as configured.

Other codeunits need a subscriber to `OnExecuteCodeunitBatch`. Without one, the run fails with “reported a failure without an error”.

## How Errors Are Reported

The Job Queue Entry can end with **Success** even when individual orders or items fail. Check the control record for the actual processing result:

- **Error Count** increases by one for every run in which at least one order or item failed.
- **Last Error Message** contains the number of failures and the last failure, for example `2 of 15 items failed. Last: 1000: <error>`, together with **Last Error DateTime**.

Each order is posted, and each item is adjusted, in its own `Codeunit.Run`. This isolates failures and preserves the error details.

### Cost adjustment never finishes

- Check for items with extremely high transaction volumes.
- Use **ItemFilter** to process specific item ranges.
- Review **PriorityFilter**; high-volume items take longer.
- Increase **Target Runtime** to 15–20 minutes for complex items.

### Cost adjustment batch size keeps shrinking

- This can be normal for high-volume items while the system learns.
- Check **Last Error Message** for locking or timeout issues.
- Run during off-peak hours.
- Verify that `ByItemCommit=true` is enabled to isolate problematic items.

## Advanced: Creating Custom Processors

You can create processors for repetitive Business Central operations.

### 1. Create a Control Record

```text
Code: MY-CUSTOM-PROC
Description: My Custom Process
Object Type: Codeunit
Object ID: [Your Custom Codeunit]
Parameter String: [Your Parameters]
```

### 2. Implement an Event Subscriber

```al
[EventSubscriber(ObjectType::Codeunit, Codeunit::"BRC Generic Batch Processor", 'OnExecuteCodeunitBatch', '', false, false)]
local procedure HandleMyCustomProcess(var BatchControl: Record "BRC Batch Process Control"; var ProcessedCount: Integer; var ErrorCount: Integer; var Result: Boolean)
begin
    if BatchControl."Object ID" <> Codeunit::"My Custom Codeunit" then
        exit;

    // Your processing logic here
    // Set ProcessedCount and ErrorCount
    Result := true;
end;
```

## Performance Expectations

Actual performance depends on data volume, document complexity, and the Business Central environment.

### Sales Order Processing

| Volume | Batch Size | Runtime | Success Rate | Processing Speed |
|---|---:|---:|---:|---:|
| 100–500 orders | 25–75 | 3–5 min | >95% | ~100–150/hour |
| 500–2,000 orders | 50–150 | 5–8 min | >90% | ~400–600/hour |
| 2,000+ orders | 100–200 | 8–12 min | >85% | ~800–1,200/hour |

### Cost Adjustment Processing

| Item Complexity | Batch Size | Runtime | Success Rate | Processing Speed |
|---|---:|---:|---:|---:|
| Low-volume items | 20–50 items | 5–10 min | >98% | ~150–300 items/hour |
| High-volume items | 5–15 items | 10–20 min | >90% | ~20–50 items/hour |
| Mixed complexity | 10–25 items | 8–15 min | >95% | ~60–120 items/hour |

Cost adjustment performance depends heavily on transaction volume per item. Items with thousands of entries naturally process more slowly than items with dozens.

## Benefits Compared with Direct Report Execution

### Sales Orders (Report 296)

| Traditional Report 296 | BRC Batch Processing |
|---|---|
| Processes all 10,000 orders at once | Processes 50–200 orders at a time |
| Takes hours and risks timeouts | Completes in 5–10 minutes per batch |
| All-or-nothing failure | Individual order error isolation |
| No progress visibility | Clear progress tracking |
| Fixed batch behavior | Learns and optimizes automatically |
| Manual retry on failure | Automatic retry with Job Queue |

### Cost Adjustment (Report 795)

| Traditional Report 795 | BRC Batch Processing |
|---|---|
| Processes all items at once | Processes 5–50 items at a time |
| Takes hours and can lock the system | Completes in 10–20 minutes per batch |
| One complex item can stop the entire run | Problematic items are isolated |
| No progress on thousands of items | Clear item-by-item progress |
| Manual monitoring required | Automatic scaling and retry |
| High-volume items slow everything | Prioritizes high-volume items appropriately |
