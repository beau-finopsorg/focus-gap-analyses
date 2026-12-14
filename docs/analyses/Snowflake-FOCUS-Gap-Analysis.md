---
title: "Snowflake and FOCUS: Conformance Gap Analysis | Gap analyses | FOCUS community (unofficial)"
url: "https://beau-finopsorg.github.io/focus-gap-analyses/analyses/Snowflake-FOCUS-Gap-Analysis.html"
source: "https://github.com/beau-finopsorg/focus-gap-analyses/blob/main/analyses/Snowflake-FOCUS-Gap-Analysis.md"
---

# Snowflake and FOCUS: Conformance Gap Analysis

*Analysis run: December 14, 2026*


> **About this report.** This is an unofficial community reading of public documentation on the "Analysis run" date above. It is not a certification result or an official project verdict, and it may be incomplete or out of date.
> Ratings use this scale: Aligned, Partially aligned, Not yet aligned (per public docs).
> It is not an official FOCUS, FinOps Foundation, or Linux Foundation publication.
> To correct it, open an issue or pull request in this repository with public evidence. See [DISCLAIMER.md](../DISCLAIMER.md).

**Provider:** Snowflake, Inc. (the Snowflake AI Data Cloud)
**Product in scope:** Snowflake FOCUS cost and usage view (`SNOWFLAKE.BILLING.FOCUS_COST_USAGE_V1_3`, preview)
**Prepared:** 2026-12-14
**Source analyzed:** Snowflake documentation, "FOCUS_COST_USAGE_V1_3 view" (field-level schema, cost relationships, known limitations, usage notes), with the `USAGE_IN_CURRENCY_DAILY` view reference for balance sources and billing types
**FOCUS baseline:** v1.3 (the version Snowflake ships; 65 Cost and Usage columns). Certification baseline: v1.2.
**Status:** Snowflake is a Supported FOCUS data generator per the focus.finops.org provider directory (FOCUS v1.3, Public Preview). This analysis assesses the completeness of that v1.3 view. Supported is distinct from FinOps Certified FOCUS Conformant, which is earned after submitting a Conformance Gap Report.

---

## Executive summary

Snowflake now ships a native FOCUS v1.3 dataset, and it changes the picture from the previous run of this report. The earlier analysis rated Snowflake "Not yet aligned" because customers had to join several native billing views and build the FOCUS shape themselves. The new `FOCUS_COST_USAGE_V1_3` view does that work: it emits FOCUS column IDs directly, carries the full cost family (`ListCost`, `ContractedCost`, `EffectiveCost`, `BilledCost`) with list and contracted unit prices, uses daily charge periods, maps Snowflake accounts to the FOCUS sub-account columns, and adopts the v1.3 `HostProviderName` and `ContractApplied` columns. Custom fields are correctly prefixed `x_`.

The remaining gaps fall into three groups. First, three Mandatory columns are not documented (`ServiceProviderName`, plus the deprecated but still Mandatory `ProviderName` and `PublisherName`); all three are fixed literals. Second, the view stops at the sub-account and service grain: no `ResourceId`, no `Tags`, and no SKU columns, even though Snowflake supports object tags and bills identifiable resources such as warehouses. Third, the cost semantics for capacity customers need attention: Snowflake defines `BilledCost` as the amount drawn from the prepaid capacity balance, equal to `EffectiveCost`, which is not the invoice basis FOCUS requires, and it also routes capacity-contract data into the `CapacityReservation` columns.

**Stat strip:** 65 FOCUS Cost and Usage columns (v1.3). 35 present, 7 of them with a deviation. 3 of 3 Mandatory gaps are trivial (fixed literals). 8 Conditional columns missing, led by resource identity and tags.

**Recommendation:** Treat the view as a strong, near-conformant base for account- and service-level FinOps work. Add the three provider-name literals, correct the capacity-contract modeling (`BilledCost` for prepaid capacity, `ContractApplied` structure, `CapacityReservation` misuse), add `Credit` rows for rebates, and then push the grain down to the resource level with `Tags`. That sequence moves the view from Supported toward a credible Conformance Gap Report submission.

### Readiness (RAG)

| Dimension | Rating |
|---|---|
| Cost | Partial |
| Granularity | Strong |
| Allocation | Partial |
| Coverage | Partial |
| FOCUS shape | Strong |
| **Overall band** | **Partially aligned** |

---

## Part 1: The conformance gap

Snowflake already emits a FOCUS-shaped dataset. This section walks what it exposes, how conformance is judged, and where the view sits column by column.

### 1.1 The data source

`FOCUS_COST_USAGE_V1_3` is a view in the `BILLING` schema of the shared `SNOWFLAKE` database. It requires an organization-enabled account and the `SNOWFLAKE.ORGANIZATION_BILLING_VIEWER` database role. Snowflake marks it as a preview feature, open to all accounts.

Characteristics relevant to FOCUS:

- **FOCUS-native field names:** The view lists 35 "FOCUS standard columns" by column ID, plus custom columns `x_UpdatedAt`, `x_OrganizationName`, and `x_ServiceLevel`, and custom `ContractApplied` properties `x_BalanceSource` and `x_ContractCommitCostBalance`. No renaming transform is needed.
- **Grain:** One row per daily charge line item per sub-account, service, and charge type. Charge periods are 24-hour, inclusive start and exclusive end; billing periods are calendar months. There is no resource-level grain.
- **Account hierarchy:** The Snowflake organization is the billing account (`BillingAccountId`, `BillingAccountName`); each Snowflake account is a sub-account (`SubAccountId`, `SubAccountName`, `SubAccountType` with values `Regular` and `Reader`).
- **Cost columns:** `ListCost` is `ListUnitPrice` times `PricingQuantity`. `ContractedCost` is `ContractedUnitPrice` (rounded to 2 decimals) times `PricingQuantity`. `EffectiveCost` is the amortized amount drawn from the customer balance. `BilledCost` is "actual cost drawn from the customer's capacity balance" and is documented as the same as `EffectiveCost`, matching the usage statement.
- **Quantities:** `ConsumedQuantity` and `PricingQuantity` can differ in unit (storage is metered in TiB-days and priced in TiB-months); for compute both are credits.
- **Currency:** `BillingCurrency` is documented as USD.
- **Freshness and history:** Refreshed hourly, with up to 72 hours of latency for late usage. Rows can change until month close. History starts January 1, 2026.
- **Known limitations (Snowflake's own list):** `InvoiceId` is empty for capacity-contract customers and populated only after month end for on-demand customers. The `CommitmentDiscount*`, `Sku*`, `PricingCurrency*`, `ResourceId`/`ResourceName`/`ResourceType`, `AllocatedTags`, and `AllocatedMethodDetails` columns are not populated.

### 1.2 How conformance is judged

FOCUS assigns every column a feature level: Mandatory (must be present and populated), Conditional (required when the provider's business model triggers the condition), Recommended, or Optional. Conformance is judged column by column against the FOCUS Requirements Model. A dataset is conformant when every Mandatory column is present and correctly typed, every applicable Conditional column is populated, and values honor FOCUS allowed-value sets and formats.

Feature levels in this report come from the bundled v1.2 reference, extended to the v1.3 Cost and Usage dataset and checked live against the FOCUS specification on 2026-12-14. The live check confirmed the v1.3 set of 65 Cost and Usage columns and the levels of the v1.3 additions: `ServiceProviderName` Mandatory, `HostProviderName` Mandatory (nullable in narrow cases), `ContractApplied` Conditional, and the five `Allocated*` columns Conditional. It also confirmed that `ProviderName` and `PublisherName` remain Mandatory in v1.3 despite being deprecated, and spot-checked `BilledCost` (Mandatory), `Tags` and `CapacityReservationId` (Conditional), `InvoiceId` and `ServiceSubcategory` (Recommended), and `BillingAccountType` (Conditional).

### 1.3 Column-by-column status

Legend: Present; Present, deviation to fix; Missing: Mandatory; Missing: Recommended; Missing: Conditional; N/A: null valid.

| FOCUS Column | Level | In the source? | Status |
|---|---|---|---|
| AllocatedMethodDetails | C | No | N/A: null valid |
| AllocatedMethodId | C | No | N/A: null valid |
| AllocatedResourceId | C | No | N/A: null valid |
| AllocatedResourceName | C | No | N/A: null valid |
| AllocatedTags | C | No | N/A: null valid |
| AvailabilityZone | R | No | N/A: null valid |
| BilledCost | M | `BilledCost` (capacity drawdown, equals `EffectiveCost`) | Present, deviation to fix |
| BillingAccountId | M | `BillingAccountId` (organization) | Present |
| BillingAccountName | M | `BillingAccountName` | Present |
| BillingAccountType | C | No | N/A: null valid |
| BillingCurrency | M | `BillingCurrency` (USD) | Present |
| BillingPeriodEnd | M | `BillingPeriodEnd` | Present |
| BillingPeriodStart | M | `BillingPeriodStart` | Present |
| CapacityReservationId | C | `CapacityReservationId` (NUMBER, capacity contract) | Present, deviation to fix |
| CapacityReservationStatus | C | `CapacityReservationStatus` (capacity contract) | Present, deviation to fix |
| ChargeCategory | M | `ChargeCategory` (Usage, Purchase, Adjustment; no `Credit`) | Present, deviation to fix |
| ChargeClass | M | `ChargeClass` | Present |
| ChargeDescription | M | `ChargeDescription` | Present |
| ChargeFrequency | R | `ChargeFrequency` (always `Usage-Based`) | Present, deviation to fix |
| ChargePeriodEnd | M | `ChargePeriodEnd` (daily) | Present |
| ChargePeriodStart | M | `ChargePeriodStart` (daily) | Present |
| CommitmentDiscountCategory | C | No | N/A: null valid |
| CommitmentDiscountId | C | No | N/A: null valid |
| CommitmentDiscountName | C | No | N/A: null valid |
| CommitmentDiscountQuantity | C | No | N/A: null valid |
| CommitmentDiscountStatus | C | No | N/A: null valid |
| CommitmentDiscountType | C | No | N/A: null valid |
| CommitmentDiscountUnit | C | No | N/A: null valid |
| ConsumedQuantity | C | `ConsumedQuantity` | Present |
| ConsumedUnit | C | `ConsumedUnit` | Present |
| ContractApplied | C | `ContractApplied` (custom `x_` properties documented only) | Present, deviation to fix |
| ContractedCost | M | `ContractedCost` | Present |
| ContractedUnitPrice | C | `ContractedUnitPrice` | Present |
| EffectiveCost | M | `EffectiveCost` | Present |
| HostProviderName | M | `HostProviderName` (Aws, Azure, Gcp) | Present |
| InvoiceId | R | `InvoiceId` (partially populated) | Present |
| InvoiceIssuerName | M | `InvoiceIssuerName` (Snowflake) | Present |
| ListCost | M | `ListCost` | Present |
| ListUnitPrice | C | `ListUnitPrice` | Present |
| PricingCategory | C | `PricingCategory` (Standard) | Present |
| PricingCurrency | C | No | N/A: null valid |
| PricingCurrencyContractedUnitPrice | C | No | N/A: null valid |
| PricingCurrencyEffectiveCost | C | No | N/A: null valid |
| PricingCurrencyListUnitPrice | C | No | N/A: null valid |
| PricingQuantity | M | `PricingQuantity` | Present |
| PricingUnit | M | `PricingUnit` | Present |
| ProviderName | M (deprecated) | No | Missing: Mandatory |
| PublisherName | M (deprecated) | No | Missing: Mandatory |
| RegionId | C | `RegionId` (for example, `AWS_US_WEST_2`) | Present |
| RegionName | C | `RegionName` (repeats the ID) | Present, deviation to fix |
| ResourceId | C | No | Missing: Conditional |
| ResourceName | C | No | Missing: Conditional |
| ResourceType | C | No | Missing: Conditional |
| ServiceCategory | M | `ServiceCategory` | Present |
| ServiceName | M | `ServiceName` (Snowflake service type) | Present |
| ServiceProviderName | M | No | Missing: Mandatory |
| ServiceSubcategory | R | No | Missing: Recommended |
| SkuId | C | No | Missing: Conditional |
| SkuMeter | C | No | Missing: Conditional |
| SkuPriceDetails | C | No | Missing: Conditional |
| SkuPriceId | C | No | Missing: Conditional |
| SubAccountId | C | `SubAccountId` (Snowflake account) | Present |
| SubAccountName | C | `SubAccountName` | Present |
| SubAccountType | C | `SubAccountType` (Regular, Reader) | Present |
| Tags | C | No | Missing: Conditional |

**Reading the tally:** Of 65 v1.3 Cost and Usage columns, 35 are Present (7 of them carrying a deviation), 3 Mandatory are missing, 1 Recommended is missing, 8 Conditional are missing where Snowflake's model triggers them (resource identity, SKU detail, and tags), and 18 are legitimately N/A: the five split-cost-allocation columns (the view does not offer data-generator split allocation), `AvailabilityZone` (Snowflake does not expose zones), `BillingAccountType` (one billing-account construct, the organization), the commitment-discount family (Snowflake's capacity contracts are modeled through `ContractApplied` in v1.3, and negotiated rates already land in `ContractedUnitPrice`), and the four pricing-currency columns (pricing and billing are both USD).

Against the v1.2 certification baseline (57 columns), the picture is similar: `ServiceProviderName`, `HostProviderName`, `ContractApplied`, and the five `Allocated*` columns fall away, leaving 33 present and 2 Mandatory gaps (`ProviderName`, `PublisherName`).

### 1.4 What is solved, and what remains

**Solved (the substantive work):** The view resolves list, contracted, and effective cost onto each daily line as distinct values, which the previous report identified as the main work Snowflake customers had to do themselves. Account hierarchy, region, host provider, consumed and pricing quantities with separate units, and a correction flag (`ChargeClass`) are all present. The view also adopts v1.3 constructs early (`HostProviderName`, `ContractApplied`) and follows the `x_` convention for its extensions.

**The three Mandatory gaps are trivial, not substantive:**

- `ServiceProviderName`: a fixed literal (Snowflake), new and Mandatory in v1.3.
- `ProviderName` and `PublisherName`: deprecated in v1.3 but still Mandatory until their removal in v1.4. Both are the same fixed literal.

No missing Mandatory column represents data that does not exist in the source.

**Substantive gaps (not Mandatory, but they limit what the data can do):**

- **Prepaid capacity semantics in `BilledCost`.** FOCUS defines `BilledCost` as the basis for invoicing, excluding amortization of prepaid purchases, and requires the sum of `BilledCost` per `InvoiceId` to match the invoice. Snowflake defines `BilledCost` as the amount drawn from the capacity balance and sets it equal to `EffectiveCost`. For on-demand customers that is consistent with FOCUS. For capacity customers, whose commitment is invoiced up front, usage rows should carry a `BilledCost` of zero, with the prepayment on a `Purchase` row and the drawdown in `EffectiveCost`. Snowflake's own note that `InvoiceId` is empty for capacity customers points at the same mismatch. Fixing this requires modeling the capacity purchase in the dataset, not a rename.
- **Resource-level grain and tags.** Snowflake supports object tags and bills identifiable resources (warehouses, for example), so `ResourceId`, `ResourceName`, `ResourceType`, and `Tags` are triggered. Adding them requires a finer row grain than sub-account, service, and charge type.
- **SKU detail.** `SkuId`, `SkuPriceId`, `SkuMeter`, and `SkuPriceDetails` are not populated. Snowflake publishes rates per service type and edition (`x_ServiceLevel`), so a SKU and SKU-price identifier is derivable from data Snowflake already holds.

### 1.5 Deviations to fix

- `BilledCost`: For capacity-contract customers, it carries the drawdown amount rather than the invoice basis (see 1.4).
- `CapacityReservationId` and `CapacityReservationStatus`: FOCUS capacity reservations are reserved infrastructure capacity. Snowflake uses these columns for its capacity contract (a prepaid spend commitment) and marks `Unused` when that commitment is not fully used. That information belongs in `ContractApplied` and the v1.3 Contract Commitment dataset. `CapacityReservationId` is also typed NUMBER, where FOCUS requires String.
- `ContractApplied`: FOCUS requires a top-level `Elements` array whose objects carry `ContractCommitmentID`, `ContractCommitmentAppliedCost`, `ContractCommitmentAppliedQuantity`, and `ContractCommitmentAppliedUnit`. The documentation shows only the custom properties `x_BalanceSource` and `x_ContractCommitCostBalance`. Document, and if necessary add, the required structure.
- `ChargeCategory`: The documented set is `Usage`, `Purchase`, `Adjustment`. Snowflake's own `USAGE_IN_CURRENCY_DAILY` view lists `rebate` and `support_credit` billing types and a `rebate` balance source; those rows should carry `ChargeCategory: Credit`.
- `ChargeFrequency`: Hardwired to `Usage-Based`, yet the view emits `Purchase` rows and Snowflake bills non-usage items such as priority support. Purchases should carry `One-Time` or `Recurring`.
- `RegionName`: Documented with the same value as `RegionId` (for example, `AWS_US_WEST_2`). FOCUS expects a readable display name.

**Already done right:** FOCUS column IDs used natively, `x_`-prefixed extensions, ISO 8601 inclusive-start and exclusive-end periods, daily charge periods, ISO 4217 currency, distinct list, contracted, and effective cost, separate consumed and pricing units, `ChargeClass` for corrections, a valid `ServiceCategory` set (Compute, Storage, AI and Machine Learning), and `InvoiceId` left null when no invoice exists, as FOCUS requires.

---

## Part 2: The path forward

### 2.1 Which FOCUS version to target

Snowflake builds against v1.3, which is the right call: v1.3's `ContractApplied` and Contract Commitment dataset are the natural home for Snowflake's capacity contracts. For a v1.3 dataset, `ProviderName` and `PublisherName` must still be emitted alongside `ServiceProviderName`. The current certification badge is anchored to v1.2, where the same two literals are the only Mandatory gaps. Moving to v1.4 drops `ProviderName` and `PublisherName` and adds Invoice Detail and billing-period datasets that would address the invoice-reconciliation gap for capacity customers. v1.5 has since been published; it is a later target, not a prerequisite.

### 2.2 What certification requires

FOCUS conformance for data generators runs through the FinOps Foundation. Snowflake is listed as a Supported data generator (v1.3, Public Preview); the directory records no Conformance Gap Report and no conformance certificate. The Conformant designation is earned by submitting a conformant dataset, public sample data, a native-to-FOCUS mapping, and a Conformance Gap Report (this analysis is its seed). Membership is required for certification; contributing to the spec is open and free. Contact `member-cert@finops.org` for the RFI. Validate output with the open-source FOCUS Validator against the Requirements Model.

### 2.3 Phased roadmap

**Phase 0: Validate what exists.** Run a real extract of the view, for both an on-demand and a capacity-contract organization, through the FOCUS Validator. Confirm the `ContractApplied` JSON structure and whether rebates, support credits, and priority support appear in the view.

**Phase 1: Close the trivial Mandatory gaps.** Add `ServiceProviderName`, `ProviderName`, and `PublisherName` as literals. This clears the Mandatory column requirement for v1.3 and v1.2.

**Phase 2: Fix the deviations.** Model the capacity purchase as a `Purchase` row and set usage-row `BilledCost` to the invoice basis for capacity customers; move capacity-contract data out of the `CapacityReservation` columns and into a conformant `ContractApplied`; emit `Credit` for rebates and support credits; map `ChargeFrequency` correctly; and give `RegionName` a display value.

**Phase 3: Round out Conditional and Recommended columns.** Add `ResourceId`, `ResourceName`, `ResourceType`, and `Tags` at a resource-level grain; add `SkuId`, `SkuPriceId`, `SkuMeter`, and `SkuPriceDetails`; add `ServiceSubcategory`; and publish the Contract Commitment dataset.

**Phase 4: Mature toward the latest version.** Move to v1.4 (drop `ProviderName`/`PublisherName`, add Invoice Detail), take the view to general availability, and pursue the Conformant designation.

### 2.4 FOCUS Use Cases unlocked

- **Available today:** spend by service, sub-account, region, and host cloud; daily trend and anomaly detection; negotiated-discount savings (`ListCost` minus `ContractedCost`, which Snowflake documents); on-demand invoice reconciliation once `InvoiceId` populates after month end.
- **Unlocked by Phase 1/2:** cash-basis reporting and invoice reconciliation for capacity customers, commitment burn-down tracking through `ContractApplied`, and accurate credit reporting.
- **Unlocked by Phase 3:** tag-based chargeback and showback, resource-level allocation (by warehouse and other billable objects), and SKU-level unit-price analysis.
- **Out of scope for this model:** availability-zone analysis and pricing-currency conversion, which Snowflake's model does not trigger.

---

## Part 3: Immediate next steps

1. Run on-demand and capacity-contract extracts through the FOCUS Validator and record what it flags.
2. Add `ServiceProviderName`, `ProviderName`, and `PublisherName` literals.
3. Rework capacity-contract handling: `Purchase` rows, invoice-basis `BilledCost`, a conformant `ContractApplied`, and empty `CapacityReservation` columns.
4. Emit `ChargeCategory: Credit` for rebates and support credits, and correct `ChargeFrequency` and `RegionName`.
5. Plan a resource-level grain with `ResourceId` and `Tags`, then the SKU columns.
6. Engage `member-cert@finops.org` on the Conformant RFI once the view validates clean and leaves preview.

---

## Confidence summary

- **Data source (high):** Snowflake documents the view field by field, with cost formulas, grain, and known limitations, so the per-column mapping rests on published schema. The provider directory entry (v1.3, Public Preview, docs link to this view) was confirmed through the FOCUS site on 2026-12-14.
- **Feature levels (high):** Taken from the bundled v1.2 reference and checked live against the v1.3 specification on 2026-12-14, including every v1.3 addition. The bundled table's version list is stale (it predates v1.5), so v1.3 levels were drawn from the live spec rather than the cache.
- **Missing Mandatory columns are trivial (high):** All three are fixed literals.
- **`BilledCost` deviation for capacity customers (moderate):** Snowflake's definition and its `InvoiceId` limitation point to drawdown-basis billed cost, but whether a capacity `Purchase` row also appears, and how the two reconcile, needs a live extract.
- **`ContractApplied` structure (moderate):** The documentation shows only custom properties; the FOCUS-required `Elements` keys may exist without being documented.
- **`ChargeCategory` Credit gap (moderate):** Rebate and support-credit billing types exist in Snowflake's native views; whether they flow into this view, and under which category, is not documented.
- **N/A classifications (moderate):** Treating Snowflake capacity contracts as contract commitments rather than commitment discounts, and `BillingAccountType` as single-valued, are judgment calls on the business model. Reseller-billed organizations, if present in the view, would also affect `InvoiceIssuerName`.
- **Coverage (moderate):** Non-USD billing contracts and tax lines are not addressed in the view documentation.
- **Certification baseline (moderate):** The badge has historically been v1.2; confirm the current version on the program page.

---

## Sources

- Snowflake, "FOCUS_COST_USAGE_V1_3 view": https://docs.snowflake.com/en/sql-reference/billing/focus_cost_usage_v1_3
- Snowflake, "USAGE_IN_CURRENCY_DAILY view": https://docs.snowflake.com/en/sql-reference/organization-usage/usage_in_currency_daily
- FOCUS, "Get started with FOCUS datasets" (provider directory): https://focus.finops.org/docs/implementation/get-started/get-started-with-focus-datasets/
- FOCUS Specification v1.3: https://focus.finops.org/docs/specification/v1-3/
- FOCUS column library: https://focus.finops.org/focus-columns/
- FOCUS Validator and Requirements Model: https://focus.finops.org/

---

Written by Beau Nelford, FOCUS Technical Community Architect, acting in a personal and community capacity. This is an unofficial community report based on public documentation. It is not a FOCUS or FinOps Foundation deliverable.

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Product names and marks belong to their owners.

The FinOps Open Cost and Usage Specification is published at https://focus.finops.org.

Found something wrong? Open an issue or pull request in this repository. Vendors and others are welcome to correct a report.
