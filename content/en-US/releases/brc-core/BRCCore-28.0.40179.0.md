---
title: BRCCore 28.0.40179.0
categories: [BRCCore, ReleaseNotes]
description: Retention policies for the BRC Core and Atlas log tables with an Apply All Retention Policies action, protection for Relays errors still waiting for a retry, and Atlas Receive and Transform no longer picking up uncommitted messages.
date: 2026-12-09
---

## Release Summary

| Feature | Description | ID |
| --- | --- | ---: |
| Retention policies for BRC Core log tables | Fourteen BRC Core and Atlas log tables are registered with Business Central's Retention Policy framework, with a default period per table, so old entries can be cleaned up automatically. | 34554 |
| Apply All Retention Policies action | The **Apply All Retention Policies** action on the Integration Manager role center runs every enabled BRC Core policy in one background job that works past the platform's 10,000-rows-per-run limit. | 34554 |
| Protection for Relays errors waiting for a retry | Retention on the Relays error tables only deletes entries that are dismissed or can no longer be retried. | 34553 |
| Cargo Bay delete trigger limited to cargo tables | The Cargo Bay delete trigger is only declared for tables that carry Cargo Bay data, instead of every table in the tenant. | 34553 |
| Atlas reads only committed queue entries | Atlas Receive and Transform only pick up queue entries once the sender has committed them. | 34586 |

## Detailed Feature Information

---

### Retention policies for BRC Core log tables (#34554)

BRC Core now registers its log and diagnostic tables with the Retention Policy framework on every install and upgrade: HTTP Call Log, Credential Audit Log, Relays Archive, Relays Error Queue, Relays Outbound Error, Relay Response, BM Action Entry, PrintNode Report Log, GDPR Anonymized Customers, Usage Statistics, Metering Detail, Tenant Notification, Notification User Status and System Notification. Each table gets a default period suited to its data, for example 90 days for the HTTP Call Log (180 days for failed calls), 365 days for the Credential Audit Log and 400 days for Usage Statistics.

**Nothing is deleted until a policy is enabled.** On an upgrade the default policies are created disabled; enabling them is a deliberate step, done together with the first clear-out of old history. On a fresh install, and in companies created later, only the purely diagnostic logs (HTTP Call Log, Relay Response and PrintNode Report Log) start enabled. An existing policy is never changed, and a policy that has been deleted is not created again.

### Apply All Retention Policies action (#34554)

Business Central's own retention job deletes at most 10,000 rows per run across all policies, and one large table can use up the whole run. The **Apply All Retention Policies** action on the Integration Manager role center (previously **Apply Retention Policy**) now shows each BRC Core table with its policy status and number of expired entries, and then queues a background job that applies every enabled policy, manual ones included, past that limit. It previously only opened the Retention Policies list. Disabled policies are skipped.

### Protection for Relays errors waiting for a retry (#34553)

The Relays Error Queue had an enabled 30-day policy whose filter for rows waiting for a retry was never applied, so failed inbound messages, and their only copy of the payload, could be deleted while they were still waiting. Retention on the Relays Error Queue now only deletes entries that are dismissed or have reached their maximum number of retries, and on the Relays Outbound Error table only entries that are dismissed or not retryable. The protection holds whether the policy applies to all records or uses filter lines.

### Cargo Bay delete trigger limited to cargo tables (#34553)

BRC Core declared a global delete trigger for every table in the tenant, so every delete in the tenant went through the Cargo Bay subscriber. The trigger is now only declared for tables that carry Cargo Bay data. This removes overhead from bulk deletes, such as retention runs, on all other tables.

### Atlas reads only committed queue entries (#34586)

Atlas Receive could pick up an inbound message that the sending integration had inserted but not yet committed. On Business Central online the payload then read as empty, the message failed with "JSON payload is empty" and was moved to the error queue without its payload, so it could not be retried and had to be sent again from the source system. Atlas Receive and Transform, and the Processing Trigger API, now read their queues with read committed isolation, so an entry is only processed once it has been committed. An entry that is not committed yet is picked up by the next run. Nothing changes for integrations, and no setup is needed.

## Breaking Changes

No schema or API breaking changes in this release.

- The page extension **BRC RetentionPolicySetupLines** (12078998) is marked obsolete (pending) and no longer makes the **Locked** field editable on retention policy setup lines, so locked protection lines in every app stay protected. It will be removed in a later release.
- The role center action **ApplyRetentionPolicy** keeps its name in code but is now captioned **Apply All Retention Policies** and runs the background job instead of opening the Retention Policies list.

## Bugfixes

| Bug | Description | ID |
| --- | --- | ---: |
| Relays errors deleted while waiting for a retry | The Relays Error Queue retention policy no longer deletes failed messages that can still be retried. | 34553 |
| Inbound messages failed as empty | Atlas Receive no longer moves messages that were not yet committed to the error queue with an empty payload. | 34586 |
