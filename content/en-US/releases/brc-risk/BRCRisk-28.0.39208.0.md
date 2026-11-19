---
title: BRCRisk 28.0.39208.0
categories: [BRCRisk, ReleaseNotes]
description: Provider selections now persist throughout the Provider Setup Wizard.
date: 2026-11-19
---

## Release Summary

| Feature | Description | ID |
| --- | --- | ---: |
| Persistent provider selections | Selected providers and the primary-provider choice are retained while navigating the Provider Setup Wizard. | 34008 |

## Detailed Feature Information

---

### Persistent provider selections (#34008)

Providers can now be selected reliably in the Provider Setup Wizard. Selections are saved before the list refreshes and remain intact when moving forward and backward between wizard steps.

The provider list no longer displays actions or an empty row for adding and deleting entries. Users can select the required providers, choose the primary provider and complete setup without their choices being cleared.

## Breaking Changes

No breaking changes in this release.

## Bugfixes

| Bug | Description | ID |
| --- | --- | ---: |
| Provider selections were cleared in the setup wizard | Provider and primary-provider selections now persist across list updates and wizard navigation. | 34008 |
