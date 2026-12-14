---
title: "Cloudflare and FOCUS: Conformance Gap Analysis | Gap analyses | FOCUS community (unofficial)"
url: "https://beau-finopsorg.github.io/focus-gap-analyses/analyses/Cloudflare-FOCUS-Gap-Analysis.html"
source: "https://github.com/beau-finopsorg/focus-gap-analyses/blob/main/analyses/Cloudflare-FOCUS-Gap-Analysis.md"
---

# Cloudflare and FOCUS: Conformance Gap Analysis

*Analysis run: December 14, 2026*


> **About this report.** This is an unofficial community reading of public documentation on the "Analysis run" date above. It is not a certification result or an official project verdict, and it may be incomplete or out of date.
> Ratings use this scale: Aligned, Partially aligned, Not yet aligned (per public docs).
> It is not an official FOCUS, FinOps Foundation, or Linux Foundation publication.
> To correct it, open an issue or pull request in this repository with public evidence. See [DISCLAIMER.md](../DISCLAIMER.md).

**Provider:** Cloudflare
**Product in scope:** Cloudflare Billable Usage API, Version 1 (REST, `GET /accounts/{account_id}/billable-usage`), with the Version 2 endpoints (`/accounts/{account_id}/billable/usage` and `/organizations/{organization_id}/billable/usage`) reviewed as the forward path
**Prepared:** 2026-12-14
**Source analyzed:** Cloudflare API reference, Billing > Usage (field-level response schemas and example payloads for all Version 1 and Version 2 endpoints), and the Cloudflare blog announcement of the Billable Usage API
**FOCUS baseline:** v1.0 (the version Cloudflare ships), with the distance to v1.2 (current certification baseline) assessed
**Status:** Cloudflare is a Supported FOCUS data generator per the focus.finops.org provider directory (FOCUS v1.0, Generally Available). This analysis assesses the completeness of that export. Supported is distinct from FinOps Certified FOCUS Conformant, which is earned after submitting a Conformance Gap Report.

---

## Executive summary

Cloudflare's Billable Usage API has grown into a credible FOCUS export since its August 2026 launch. The Version 1 payload now carries the full cost family (`ListCost`, `ContractedCost`, `BilledCost`, `EffectiveCost`), the charge classification columns (`ChargeCategory`, `ChargeClass`, `ChargeDescription`), billing account identity, `InvoiceIssuerName`, and `PricingUnit`, all under FOCUS column IDs, in daily charge periods. Of the 21 Mandatory v1.0 columns, 17 are present.

The four Mandatory gaps are plumbing, not missing data: `BillingPeriodEnd` (Cloudflare's own schema notes the omission), `ProviderName` and `PublisherName` (Cloudflare emits the newer v1.3 `ServiceProviderName` and `HostProviderName` instead), and `ServiceCategory` (a native `ServiceFamilyName` exists but is not mapped to the FOCUS vocabulary). The real limits are scope and allocation. Version 1 covers usage-based charges only, for self-serve (PayGo) accounts, one account at a time, with no tags, regions, or FOCUS resource or sub-account columns. Cloudflare's Version 2 endpoints, documented as aligned with FOCUS v1.3, add most of those, but they are Alpha and Restricted, and they move `ServiceName` and `ServiceCategory` into `x_` extension columns, which reopens two Mandatory gaps.

**Stat strip:** 43 FOCUS columns (v1.0). 19 present (1 of them with a deviation). 0 of 4 Mandatory gaps are substantive. 3 deviations to fix. At the v1.2 baseline (57 columns), the same 4 Mandatory gaps apply and no new ones appear.

**Recommendation:** Add `BillingPeriodEnd`, `ProviderName`, `PublisherName`, and a mapped `ServiceCategory` to Version 1, prefix its native extras with `x_`, and expose `ZoneId`, `ZoneName`, and `SubscriptionId` as `ResourceId`, `ResourceName`, and `SubAccountId`. In Version 2, restore `ServiceName` and `ServiceCategory` as FOCUS columns before promoting it to general availability. That combination clears v1.0 and v1.2 Mandatory requirements and sets up a Conformance Gap Report submission.

### Readiness (RAG)

| Dimension | Rating |
|---|---|
| Cost | Strong |
| Granularity | Strong |
| Allocation | Gap |
| Coverage | Partial |
| FOCUS shape | Strong |
| **Overall band** | **Partially aligned** |

---

## Part 1: The conformance gap

Cloudflare emits a FOCUS-named dataset directly from its billing API. This section walks what it exposes, how conformance is judged, and where the export sits column by column.

### 1.1 The data source

The focus.finops.org directory points to the Cloudflare Billing API reference. Its Usage section lists six endpoints:

- `GET /accounts/{account_id}/billing/usage`: deprecated legacy analytics; not FOCUS-shaped.
- `GET /accounts/{account_id}/billable-usage` (Version 1, Alpha): FOCUS-named billable usage and cost for one account. This is the export analyzed here.
- `GET /accounts/{account_id}/billable-usage/info` (Version 1, Alpha): coverage flag and subscription metadata, including each subscription's `billing_cycle_anchor_timestamp`.
- `GET` and `POST /accounts/{account_id}/billable/usage` (Version 2, Alpha, Restricted): documented as "aligned with the FinOps FOCUS v1.3 Cost and Usage dataset specification." `GET` returns usage only; rated cost requires `POST` with `Metric: cost`.
- `GET /accounts/{account_id}/billable/usage/billable-metrics` (Version 2, Alpha, Restricted): the billable metric catalog.

A separate `GET /organizations/{organization_id}/billable/usage` (Version 2, Alpha, Restricted) returns usage for every account in an organization.

Version 1 fields on each row: `BilledCost`, `BillingAccountId`, `BillingAccountName`, `BillingCurrency`, `BillingPeriodStart`, `ChargeCategory`, `ChargeClass`, `ChargeDescription`, `ChargePeriodStart`, `ChargePeriodEnd`, `ConsumedQuantity`, `ConsumedUnit`, `ContractedCost`, `EffectiveCost`, `InvoiceIssuerName`, `ListCost`, `PricingQuantity`, `PricingUnit`, `ServiceName`, plus `HostProviderName`, `ServiceProviderName`, `ServiceFamilyName`, `SubscriptionId`, `ZoneId`, `ZoneName`, `CumulatedContractedCost`, and `CumulatedPricingQuantity`.

Characteristics relevant to FOCUS:

- **Daily charge periods:** The example row runs from `2025-02-01T00:00:00Z` to `2025-02-02T00:00:00Z`, an inclusive-start, exclusive-end day.
- **Cost family, documented:** `ListCost`, `BilledCost`, and `EffectiveCost` are each documented as equal to `ContractedCost` because PayGo is billed directly at published rates with no commitments. That is correct for the model, not a copy of convenience.
- **Usage only:** `ChargeCategory` is "Always 'Usage' for this endpoint, which only returns metered usage." Plan fees, add-ons, tax, and credits are not in the feed.
- **No corrections:** `ChargeClass` is always null.
- **Self-serve, single account:** The launch announcement scopes Version 1 to self-serve accounts; Enterprise coverage is described as in progress.
- **Query window quirk:** The `from`/`to` range must include the subscription billing cycle anchor day, or no data is returned.
- **No tags, regions, or unit prices** in Version 1.

### 1.2 How conformance is judged

FOCUS assigns every column a feature level: Mandatory (must be present and populated), Conditional (required when the provider's business model triggers the condition), Recommended, or Optional. Conformance is judged column by column against the FOCUS Requirements Model. A dataset is conformant when every Mandatory column is present and correctly typed, every applicable Conditional column is populated, and values honor FOCUS allowed-value sets and formats.

Feature levels in this report come from the verified reference and were checked live against the FOCUS specification on 2026-12-14. The v1.0 column set (43 columns) was confirmed against the live column library, and v1.0 levels were spot-checked for `ChargeFrequency` (Recommended), `ChargeClass` (Mandatory, nullable), `ServiceCategory` (Mandatory), `ConsumedQuantity` (Conditional), `PricingCategory` (Conditional), and `AvailabilityZone` (Recommended), all matching the reference. The same check showed that FOCUS v1.5 is now the newest published release, so the bundled version table was refreshed on that date; this does not change any v1.0 or v1.2 level used here.

A column counts as present only when it is emitted under its FOCUS column ID. Where Cloudflare carries the right data under a native name, the table says so, but the column is still missing.

### 1.3 Column-by-column status

Legend: Present; Present, deviation to fix; Missing: Mandatory; Missing: Recommended; Missing: Conditional; N/A: null valid.

| FOCUS Column | Level | In the source? | Status |
|---|---|---|---|
| AvailabilityZone | R | No (edge network, no availability zones) | N/A: null valid |
| BilledCost | M | `BilledCost` | Present |
| BillingAccountId | M | `BillingAccountId` (account tag) | Present |
| BillingAccountName | M | `BillingAccountName` | Present |
| BillingCurrency | M | `BillingCurrency` (ISO 4217) | Present |
| BillingPeriodEnd | M | No (schema notes the omission; derivable from the cycle anchor) | Missing: Mandatory |
| BillingPeriodStart | M | `BillingPeriodStart` | Present |
| ChargeCategory | M | `ChargeCategory` (`Usage`) | Present |
| ChargeClass | M | `ChargeClass` (always null) | Present |
| ChargeDescription | M | `ChargeDescription` | Present |
| ChargeFrequency | R | No (would be constant `Usage-Based`) | Missing: Recommended |
| ChargePeriodEnd | M | `ChargePeriodEnd` | Present |
| ChargePeriodStart | M | `ChargePeriodStart` | Present |
| CommitmentDiscountCategory | C | No (PayGo, no commitments) | N/A: null valid |
| CommitmentDiscountId | C | No | N/A: null valid |
| CommitmentDiscountName | C | No | N/A: null valid |
| CommitmentDiscountStatus | C | No | N/A: null valid |
| CommitmentDiscountType | C | No | N/A: null valid |
| ConsumedQuantity | C | `ConsumedQuantity` | Present |
| ConsumedUnit | C | `ConsumedUnit` (may be empty) | Present, deviation to fix |
| ContractedCost | M | `ContractedCost` | Present |
| ContractedUnitPrice | C | No | Missing: Conditional |
| EffectiveCost | M | `EffectiveCost` | Present |
| InvoiceIssuerName | M | `InvoiceIssuerName` (`Cloudflare, Inc.`) | Present |
| ListCost | M | `ListCost` | Present |
| ListUnitPrice | C | No | Missing: Conditional |
| PricingCategory | C | No (single Standard pricing model for PayGo) | N/A: null valid |
| PricingQuantity | M | `PricingQuantity` | Present |
| PricingUnit | M | `PricingUnit` | Present |
| ProviderName | M | No (`ServiceProviderName` emitted instead) | Missing: Mandatory |
| PublisherName | M | No (`HostProviderName` emitted instead) | Missing: Mandatory |
| RegionId | C | No (Version 2 emits regions such as `EEUR`) | Missing: Conditional |
| RegionName | C | No | Missing: Conditional |
| ResourceId | C | No (native `ZoneId`) | Missing: Conditional |
| ResourceName | C | No (native `ZoneName`) | Missing: Conditional |
| ResourceType | C | No | Missing: Conditional |
| ServiceCategory | M | No (native `ServiceFamilyName`, not the FOCUS vocabulary) | Missing: Mandatory |
| ServiceName | M | `ServiceName` | Present |
| SkuId | C | No | Missing: Conditional |
| SkuPriceId | C | No | Missing: Conditional |
| SubAccountId | C | No (native `SubscriptionId`) | Missing: Conditional |
| SubAccountName | C | No | Missing: Conditional |
| Tags | C | No (Version 2 supports resource tags) | Missing: Conditional |

**Reading the tally:** Of 43 v1.0 columns, 19 are Present (1 of them, `ConsumedUnit`, with a deviation), 4 Mandatory are missing, 1 Recommended is missing, 12 Conditional are missing where Cloudflare's own Version 2 shows the data exists (unit prices, regions, resource and sub-account identity, SKUs, tags), and 7 are legitimately N/A (availability zone, the commitment-discount family, and pricing category for single-model PayGo pricing). Of the 21 Mandatory columns, 17 are present and 4 are missing, none substantive.

**Distance to v1.2:** v1.2 adds 14 columns, none Mandatory. Against the 57-column v1.2 set, the export would add 2 Recommended gaps (`ServiceSubcategory`, `InvoiceId`) and 2 Conditional gaps (`SkuMeter`, `SkuPriceDetails`), while capacity reservations, commitment quantity and unit, account and sub-account type, and the four pricing-currency columns are N/A for a single-currency PayGo model. The v1.2 tally is 19 present, 4 Missing Mandatory, 3 Missing Recommended, 14 Missing Conditional, and 17 N/A.

### 1.4 What is solved, and what remains

**Solved:** The cost columns are the load-bearing part of a FOCUS dataset, and Version 1 emits all four Mandatory cost columns with documented semantics. For PayGo, `ListCost` = `ContractedCost` = `BilledCost` = `EffectiveCost` is the correct answer, because there are no negotiated rates, commitments, or amortization in scope; Cloudflare states this in each field's definition. Charge classification, billing account identity, invoice issuer, pricing quantity and unit, and daily charge periods are all present under FOCUS column IDs.

**The four Mandatory gaps are trivial, not substantive:**

- `BillingPeriodEnd`: derivable from the subscription's billing cycle anchor, which the info endpoint already returns. Version 2 emits it.
- `ProviderName` and `PublisherName`: fixed values. Cloudflare already emits the v1.3 replacements, so a v1.0 or v1.2 dataset needs the older column IDs alongside them.
- `ServiceCategory`: a lookup from `ServiceFamilyName` (Workers, R2, D1, Workers AI, Images, Stream) to FOCUS values such as Compute, Storage, Databases, AI and Machine Learning, and Media. The data exists; the vocabulary mapping does not.

**Where the real work sits:** in scope and allocation, not in any Mandatory column.

- Charge types: Version 1 omits plan and add-on fees, tax, and credits. A complete account picture needs `ChargeCategory` values Purchase, Tax, and Credit.
- Enterprise contracts: out of scope. Once covered, `ContractedCost` diverges from `ListCost`, and `EffectiveCost` needs commitment amortization, turning the cost family into a genuine reconciliation.
- Allocation: no tags, and zone and subscription identity sit under native names.

**Version 2 closes much of this, with two regressions.** Version 2 adds `BillingPeriodEnd`, `ChargeFrequency`, `ListUnitPrice`, `ContractedUnitPrice`, `RegionId`, `RegionName`, `SubAccountId`, `SubAccountName`, `Tags`, and organization-wide queries. But it replaces `ServiceName` with `x_ProductFamilyName` and `ServiceCategory` with `x_ProductCategoryName` (values such as "Developer"), and replaces `SkuId` and `SkuMeter` with `x_BillableMetricId` and `x_BillableMetricName`. That leaves two Mandatory columns absent. Cost fields also appear only on `POST` with `Metric: cost`, which cannot be combined with tag grouping, and organization queries return usage without cost.

### 1.5 Deviations to fix

- `ConsumedUnit`: documented as possibly empty "when the unit is implicit in the service name." On `Usage` rows FOCUS requires a populated value; an empty string is neither a valid unit nor a valid null. Populate it, falling back as `PricingUnit` already does.
- Unprefixed custom columns: `ServiceFamilyName`, `SubscriptionId`, `ZoneId`, `ZoneName`, `CumulatedContractedCost`, and `CumulatedPricingQuantity` are not FOCUS columns and should carry the `x_` prefix, as Version 2 already does for its extensions. The cumulative fields are convenience totals; keep them as `x_` columns.
- Mixed version shape: `HostProviderName` and `ServiceProviderName` are v1.3 columns in a dataset otherwise shaped to v1.0. Declare one target version per dataset and emit that version's column set; for v1.0 or v1.2 that means `ProviderName` and `PublisherName`.

**Already done right:** FOCUS column IDs on every cost and charge column, ISO 8601 inclusive-start and exclusive-end daily periods, ISO 4217 currency, a valid `ChargeCategory`, a correctly null `ChargeClass`, and documented cost semantics for the PayGo model.

---

## Part 2: The path forward

### 2.1 Which FOCUS version to target

Cloudflare's directory listing is v1.0, and Version 1 is the closest fit to it. Because v1.2 adds no Mandatory columns, the same four fixes clear Mandatory requirements at both versions, so the sensible certification target is v1.2. Version 2 is documented against v1.3 and already follows v1.3's provider columns; carrying it forward to v1.3 or later is the right build target, provided `ServiceName` and `ServiceCategory` return as FOCUS columns. FOCUS v1.5 is now the newest published release, so a v1.3 build should be planned with later versions in view.

### 2.2 What certification requires

FOCUS conformance for data generators runs through the FinOps Foundation. Cloudflare is already listed as a Supported data generator; the Conformant designation is earned by submitting a conformant dataset, public sample data, a native-to-FOCUS mapping, and a Conformance Gap Report (this analysis is its seed). Membership is required for certification; contributing to the spec is open and free. Contact `member-cert@finops.org` for the RFI. Validate output with the open-source FOCUS Validator against the Requirements Model.

### 2.3 Phased roadmap

**Phase 0: Validate what exists.** Run a real Version 1 payload through the FOCUS Validator at v1.0 and v1.2, and record what it flags beyond the documentation.

**Phase 1: Close the trivial Mandatory gaps.** Add `BillingPeriodEnd`, `ProviderName`, `PublisherName`, and a `ServiceCategory` mapped from `ServiceFamilyName`.

**Phase 2: Fix the deviations.** Populate `ConsumedUnit` on every usage row, prefix native extras with `x_`, and align the provider columns to the declared version.

**Phase 3: Round out Conditional and Recommended columns.** Expose `ZoneId`, `ZoneName`, and `SubscriptionId` as `ResourceId`, `ResourceName`, and `SubAccountId`, and add `ResourceType`, unit prices, regions, `SkuId`, `SkuPriceId`, `ChargeFrequency`, and `Tags`. Most of this already exists in Version 2.

**Phase 4: Extend scope and certify.** Add plan, add-on, tax, and credit charges, Enterprise contracts (where the cost family becomes a real reconciliation), and organization-level cost. Promote Version 2 to general availability with `ServiceName` and `ServiceCategory` restored, target v1.3 or later, and pursue the Conformant designation.

### 2.4 FOCUS Use Cases unlocked

- **Available today:** usage-based spend by service, daily trend and anomaly detection, and effective-cost reporting for PayGo accounts, supported by the present cost family and daily periods.
- **Unlocked by Phase 1:** cross-provider service-category reporting once `ServiceCategory` is emitted.
- **Unlocked by Phase 3:** zone-level and subscription-level allocation, and tag-based chargeback and showback.
- **Unlocked by Phase 4:** complete invoice reconciliation (plan fees, tax, credits), corrections reporting, and negotiated-discount and savings analysis for Enterprise contracts.
- **Out of scope for this model:** commitment-discount and capacity-reservation use cases; PayGo has neither.

---

## Part 3: Immediate next steps

1. Run a live Version 1 payload through the FOCUS Validator and record the result.
2. Add `BillingPeriodEnd`, `ProviderName`, `PublisherName`, and a mapped `ServiceCategory` to Version 1.
3. Populate `ConsumedUnit` on every row and prefix native extras with `x_`.
4. In Version 2, restore `ServiceName` and `ServiceCategory` as FOCUS columns before general availability.
5. Reconcile the directory's "Generally Available" status with the API reference's "Alpha" labels.
6. Engage `member-cert@finops.org` on the Conformant RFI once the dataset validates clean.

---

## Confidence summary

- **Data source (high):** The Cloudflare API reference documents every Version 1 and Version 2 response field with types, definitions, and example payloads, so the column mapping rests on published schema.
- **Cost columns correct for PayGo (high):** Each cost field's definition states its equality to `ContractedCost` and why. Any account-level credits or promotions would be outside this feed and are not represented.
- **Missing Mandatory columns are trivial (high):** `BillingPeriodEnd` is derivable from the cycle anchor and is emitted by Version 2; the provider columns are fixed values; `ServiceCategory` is a vocabulary mapping.
- **Which endpoint the directory listing refers to (moderate):** The directory names v1.0 and links the Billing API resource page, not a specific endpoint. Version 1 is the closest match; Version 2 claims v1.3 alignment and is restricted.
- **Release status (moderate):** The directory says Generally Available, while the API reference labels both versions Alpha. This report follows the directory for status and the API reference for content.
- **Conditional classifications (moderate):** Regions, tags, and sub-accounts are classed as missing because Version 2 shows the data exists. `PricingCategory` is classed N/A on the basis that PayGo uses one pricing model; Enterprise coverage would change that.
- **Feature levels (high):** Taken from the verified v1.2 reference, the v1.0 column set confirmed against the live column library, and six v1.0 levels spot-checked live on 2026-12-14. The version table was refreshed that day to note FOCUS v1.5 as the newest release; no level used here changed.

---

## Sources

- focus.finops.org provider directory, Cloudflare entry (FOCUS v1.0, Generally Available): https://focus.finops.org/docs/implementation/get-started/get-started-with-focus-datasets/
- Cloudflare API reference, Billing: https://developers.cloudflare.com/api/resources/billing/
- Cloudflare API reference, Get Account Billable Usage (Version 1, Alpha): https://developers.cloudflare.com/api/billing/usage/methods/get-v1/
- Cloudflare API reference, Get Account Billable Usage Info (Version 1, Alpha): https://developers.cloudflare.com/api/billing/usage/methods/get-info-v1/
- Cloudflare API reference, Get Account Usage (Version 2, Alpha, Restricted): https://developers.cloudflare.com/api/billing/usage/methods/get-account-usage-v2/
- Cloudflare API reference, Query Account Usage (Version 2, Alpha, Restricted): https://developers.cloudflare.com/api/billing/usage/methods/query/
- Cloudflare API reference, Get Organization Usage (Version 2, Alpha, Restricted): https://developers.cloudflare.com/api/organizations/billing/usage/methods/get/
- Cloudflare blog, "Introducing the Billable Usage API" (2026-08-03): https://blog.cloudflare.com/billable-usage-api/
- FOCUS Specification v1.0: https://focus.finops.org/docs/specification/v1-0/
- FOCUS Specification v1.2: https://focus.finops.org/focus-specification/v1-2/
- FOCUS column library: https://focus.finops.org/focus-columns/
- FOCUS Validator and Requirements Model: https://focus.finops.org/

---

Written by Beau Nelford, FOCUS Technical Community Architect, acting in a personal and community capacity. This is an unofficial community report based on public documentation. It is not a FOCUS or FinOps Foundation deliverable.

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Product names and marks belong to their owners.

The FinOps Open Cost and Usage Specification is published at https://focus.finops.org.

Found something wrong? Open an issue or pull request in this repository. Vendors and others are welcome to correct a report.
