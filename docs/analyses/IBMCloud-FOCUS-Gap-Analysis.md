---
title: "IBM Cloud and FOCUS: Conformance Gap Analysis | Gap analyses | FOCUS community (unofficial)"
url: "https://beau-finopsorg.github.io/focus-gap-analyses/analyses/IBMCloud-FOCUS-Gap-Analysis.html"
source: "https://github.com/beau-finopsorg/focus-gap-analyses/blob/main/analyses/IBMCloud-FOCUS-Gap-Analysis.md"
---

# IBM Cloud and FOCUS: Conformance Gap Analysis

*Analysis run: December 14, 2026*


> **About this report.** This is an unofficial community reading of public documentation on the "Analysis run" date above. It is not a certification result or an official project verdict, and it may be incomplete or out of date.
> Ratings use this scale: Aligned, Partially aligned, Not yet aligned (per public docs).
> It is not an official FOCUS, FinOps Foundation, or Linux Foundation publication.
> To correct it, open an issue or pull request in this repository with public evidence. See [DISCLAIMER.md](../DISCLAIMER.md).

**Provider:** IBM (IBM Cloud)
**Product in scope:** IBM Cloud FOCUS v1.2 cost and usage export (account-level Usage Reports API `GET /v4/accounts/{account_id}/focus/{month}` and console export; enterprise-level Enterprise Usage Reports API `GET /v1/focus-reports`)
**Prepared:** 2026-12-14
**Source analyzed:** IBM Cloud Usage Reports API reference (the `FOCUS_Resource` schema, field by field), IBM Cloud Docs "Exporting IBM Cloud usage data in FOCUS format for FinOps" (last updated 2026-11-03), and the Enterprise Usage Reports API method "Get a FOCUS report for an enterprise"
**FOCUS baseline:** v1.2 (the version IBM Cloud ships, and the current certification baseline)
**Status:** IBM Cloud is a Supported FOCUS data generator per the focus.finops.org directory (FOCUS v1.2, Generally Available). This analysis assesses the completeness of that v1.2 export. Supported is distinct from FinOps Certified FOCUS Conformant, which is earned after submitting a Conformance Gap Report; the directory shows no gap report or certificate for IBM Cloud.

---

## Executive summary

IBM Cloud ships a native FOCUS v1.2 export, and the column shape is complete: the published API schema defines all 57 v1.2 columns under FOCUS column IDs, plus six `x_`-prefixed IBM extensions. Every one of the 21 Mandatory columns is documented and populated, and the full cost family (`ListCost`, `ContractedCost`, `BilledCost`, `EffectiveCost`) is emitted as distinct values, with `EffectiveCost` described as amortized after discounts and credits. Resource-level identity (Cloud Resource Names), regions, zones, tags, SKU identifiers, and the commitment-discount family are all in the schema. This is a production export, not a mapping exercise.

The gaps sit in the twelve columns IBM marks "Not currently used," which ship as always-null headers. Four of those are real gaps: `SubAccountId` and `SubAccountName` (so enterprise child accounts cannot be attributed through standard FOCUS columns) and `SkuPriceId` with `SkuPriceDetails` (IBM publishes price lists, so the condition applies). Three more, the pricing-currency columns, are optional for IBM but become deviations once present, because the spec forbids null in them for usage and purchase rows. Charge periods are monthly, which limits time-series work. A few documented enum values (`ChargeCategory` without `Credit`, `PricingCategory` "On-Demand", `ServiceCategory` "Network") and a string-typed `PricingQuantity` in JSON need tightening.

**Stat strip:** 57 FOCUS columns (v1.2), all defined in the schema. 49 present (7 of them carrying a deviation). 0 Mandatory gaps (all 21 documented). 7 deviations to fix.

**Recommendation:** Populate `SubAccountId`/`SubAccountName` for enterprise child accounts and `SkuPriceId`, drop or populate the always-null pricing-currency columns, correct the documented enum values, and run a live export through the FOCUS Validator. The export is a sound basis for a Conformance Gap Report submission today.

### Readiness (RAG)

| Dimension | Rating |
|---|---|
| Cost | Strong |
| Granularity | Gap |
| Allocation | Partial |
| Coverage | Strong |
| FOCUS shape | Strong |
| **Overall band** | **Near-ready** |

---

## Part 1: The conformance gap

IBM Cloud already emits a FOCUS-shaped dataset. This section walks what it exposes, how conformance is judged, and where the export sits column by column.

### 1.1 The data source

IBM Cloud offers the FOCUS v1.2 export through three public entry points:

- **Console export:** Manage > Billing and usage > Usage > Export > FOCUS, for a selected billing month. Downloads a CSV of instance-level usage in FOCUS v1.2 format.
- **Account-level API:** `GET https://billing.cloud.ibm.com/v4/accounts/{account_id}/focus/{month}` in the Usage Reports API. `format=json` (default, paginated with `_limit` and `_start`, records in the `FOCUS_Resource` schema) or `format=csv` (a single CSV download). An optional `x-focus-version` header accepts only `1.2` today.
- **Enterprise-level API:** `GET https://enterprise.cloud.ibm.com/v1/focus-reports?enterprise_id=...&month=YYYY-MM` in the Enterprise Usage Reports API. Returns a gzip-compressed CSV, or a decompressed page of CSV when `page` is given. This is the documentation the focus.finops.org directory links to. Its method page does not list columns, and the parent API is marked beta.

Characteristics relevant to FOCUS:

- **FOCUS-native field names:** The `FOCUS_Resource` schema uses FOCUS column IDs directly for all 57 v1.2 columns. IBM extensions carry the required `x_` prefix: `x_DiscountId`, `x_DiscountName`, `x_DiscountQuantity`, `x_DiscountType`, `x_OfferId`, `x_OfferCredit`.
- **Monthly grain:** The export is requested per billing month and describes resource-instance usage for that month. No daily or hourly charge periods are documented.
- **Resource identity:** `ResourceId` carries the resource instance identifier (IBM Cloud Resource Names are globally unique and machine-parseable), with `ResourceName` and `ResourceType` alongside.
- **Account structure:** `BillingAccountType` distinguishes Enterprise, Subscription, and PAYG accounts. IBM Cloud enterprises contain account groups and child accounts, but the schema marks `SubAccountId`, `SubAccountName`, and `SubAccountType` "Not currently used by IBM Cloud."
- **Discounts, credits, and commitments:** `EffectiveCost` is "amortized cost after applying discounts and credits"; `BilledCost` is cost "after applying all discounts and credits." The commitment-discount family is in the schema, and IBM-specific discount and offer-credit detail rides in the `x_` columns.
- **Columns marked "Not currently used by IBM Cloud":** `CapacityReservationId`, `CapacityReservationStatus`, `ChargeClass`, `InvoiceId`, `PricingCurrencyContractedUnitPrice`, `PricingCurrencyEffectiveCost`, `PricingCurrencyListUnitPrice`, `SkuPriceDetails`, `SkuPriceId`, `SubAccountId`, `SubAccountName`, `SubAccountType`.
- **IBM's own framing:** The docs say the export passes validation "with 100% compliance on all 16 mandatory MUST fields" and list 18 fields in that table, five of which (`ListUnitPrice`, `PricingCategory`, `ResourceId`, `ResourceName`, `SkuId`) are Conditional in FOCUS v1.2. FOCUS v1.2 has 21 Mandatory columns. All 21 are documented, so the substance holds, but the "16 MUST fields" claim does not match the spec's count.

### 1.2 How conformance is judged

FOCUS assigns every column a feature level: Mandatory (must be present and populated), Conditional (required when the provider's business model triggers the condition), Recommended, or Optional. Conformance is judged column by column against the FOCUS Requirements Model. A dataset is conformant when every Mandatory column is present and correctly typed, every applicable Conditional column is populated, and values honor FOCUS allowed-value sets, formats, and nullability rules. A column that is present but always null can itself be a deviation when the spec forbids null in it.

Feature levels in this report were taken from the verified v1.2 reference and spot-checked live against the FOCUS v1.2 specification on 2026-12-14 (`ChargeFrequency` Recommended, `SubAccountId` Conditional, `ChargeClass` Mandatory-nullable, `PricingQuantity` Mandatory Decimal, `SkuPriceId` and `PricingCategory` Conditional). The FOCUS site now lists releases through v1.5, but v1.2 remains the certification badge version and the version IBM ships.

### 1.3 Column-by-column status

Legend: Present; Present, deviation to fix; Missing: Mandatory; Missing: Recommended; Missing: Conditional; N/A: null valid. "Always null" means the header exists but IBM marks the column "Not currently used."

| FOCUS Column | Level | In the source? | Status |
|---|---|---|---|
| AvailabilityZone | R | `AvailabilityZone` | Present |
| BilledCost | M | `BilledCost` | Present |
| BillingAccountId | M | `BillingAccountId` | Present |
| BillingAccountName | M | `BillingAccountName` | Present |
| BillingAccountType | C | `BillingAccountType` (Enterprise, Subscription, PAYG) | Present |
| BillingCurrency | M | `BillingCurrency` (ISO 4217) | Present |
| BillingPeriodEnd | M | `BillingPeriodEnd` | Present |
| BillingPeriodStart | M | `BillingPeriodStart` | Present |
| CapacityReservationId | C | Always null | N/A: null valid |
| CapacityReservationStatus | C | Always null | N/A: null valid |
| ChargeCategory | M | `ChargeCategory` (Usage, Purchase, Tax, Adjustment; no `Credit`) | Present, deviation to fix |
| ChargeClass | M | `ChargeClass` (always null) | Present |
| ChargeDescription | M | `ChargeDescription` | Present |
| ChargeFrequency | R | `ChargeFrequency` (Usage-Based, One-Time, Recurring) | Present |
| ChargePeriodEnd | M | `ChargePeriodEnd` (ISO 8601) | Present |
| ChargePeriodStart | M | `ChargePeriodStart` (ISO 8601) | Present |
| CommitmentDiscountCategory | C | `CommitmentDiscountCategory` | Present |
| CommitmentDiscountId | C | `CommitmentDiscountId` | Present |
| CommitmentDiscountName | C | `CommitmentDiscountName` | Present |
| CommitmentDiscountQuantity | C | `CommitmentDiscountQuantity` (API schema) | Present |
| CommitmentDiscountStatus | C | `CommitmentDiscountStatus` (API schema) | Present |
| CommitmentDiscountType | C | `CommitmentDiscountType` | Present |
| CommitmentDiscountUnit | C | `CommitmentDiscountUnit` | Present |
| ConsumedQuantity | C | `ConsumedQuantity` | Present |
| ConsumedUnit | C | `ConsumedUnit` | Present |
| ContractedCost | M | `ContractedCost` | Present |
| ContractedUnitPrice | C | `ContractedUnitPrice` | Present |
| EffectiveCost | M | `EffectiveCost` (amortized) | Present |
| InvoiceId | R | Always null | Missing: Recommended |
| InvoiceIssuerName | M | `InvoiceIssuerName` (IBM) | Present |
| ListCost | M | `ListCost` | Present |
| ListUnitPrice | C | `ListUnitPrice` | Present |
| PricingCategory | C | `PricingCategory` (documented example "On-Demand") | Present, deviation to fix |
| PricingCurrency | C | `PricingCurrency` (ISO 4217) | Present |
| PricingCurrencyContractedUnitPrice | C | Header present, always null | Present, deviation to fix |
| PricingCurrencyEffectiveCost | C | Header present, always null | Present, deviation to fix |
| PricingCurrencyListUnitPrice | C | Header present, always null | Present, deviation to fix |
| PricingQuantity | M | `PricingQuantity` (typed string in JSON) | Present, deviation to fix |
| PricingUnit | M | `PricingUnit` | Present |
| ProviderName | M | `ProviderName` ("IBM" or "IBM Cloud") | Present |
| PublisherName | M | `PublisherName` | Present |
| RegionId | C | `RegionId` | Present |
| RegionName | C | `RegionName` | Present |
| ResourceId | C | `ResourceId` | Present |
| ResourceName | C | `ResourceName` | Present |
| ResourceType | C | `ResourceType` | Present |
| ServiceCategory | M | `ServiceCategory` (documented example "Network") | Present, deviation to fix |
| ServiceName | M | `ServiceName` | Present |
| ServiceSubcategory | R | `ServiceSubcategory` | Present |
| SkuId | C | `SkuId` | Present |
| SkuMeter | C | `SkuMeter` | Present |
| SkuPriceDetails | C | Always null | Missing: Conditional |
| SkuPriceId | C | Always null | Missing: Conditional |
| SubAccountId | C | Always null | Missing: Conditional |
| SubAccountName | C | Always null | Missing: Conditional |
| SubAccountType | C | Always null | N/A: null valid |
| Tags | C | `Tags` (JSON string) | Present |

**Reading the tally:** Of 57 v1.2 columns, 49 are Present (7 of them carrying a deviation), 0 Mandatory are missing, 1 Recommended is missing (`InvoiceId`), 4 Conditional are missing where the condition applies (sub-account identity and SKU price identity), and 3 are legitimately N/A (`CapacityReservationId` and `CapacityReservationStatus`, since IBM Cloud has no capacity-reservation construct; `SubAccountType`, since a single sub-account type needs no type column). 42 + 7 + 1 + 4 + 3 = 57.

### 1.4 What is solved, and what remains

**Solved (the substantive work):** The cost columns are the load-bearing part of any FOCUS dataset, and IBM Cloud emits all four as distinct values: list, contracted, billed after discounts and credits, and amortized effective cost. This avoids the list-cost-only trap, where discounts and credits live only on the invoice. All 21 Mandatory columns are documented, `ChargeFrequency` uses the three FOCUS values, `ChargeClass` exists as a nullable column, resource and region identity are present, and IBM's own detail is kept in properly prefixed `x_` columns rather than overloading FOCUS columns.

**No Mandatory gap exists.** Nothing in the Mandatory set requires new data.

**Conditional gaps worth closing:**

- `SubAccountId` and `SubAccountName`: IBM Cloud enterprises group child accounts under one enterprise, which is the construct FOCUS calls a sub account. With both columns always null, the enterprise report cannot attribute cost to child accounts through standard FOCUS columns. This is the largest allocation gap, and it falls on the enterprise report the directory links to.
- `SkuPriceId` and `SkuPriceDetails`: The spec requires `SkuPriceId` when a provider supports unit pricing and publishes price lists. IBM Cloud publishes catalog pricing, and `SkuId`, `ListUnitPrice`, and `ContractedUnitPrice` are already emitted, so the price-point identifier is the missing link. `SkuPriceDetails` must be null while `SkuPriceId` is null, so the two close together.

**Recommended gap:** `InvoiceId` is always null. IBM Cloud issues invoices through a separate Invoices API, so joining FOCUS rows to invoices is not possible from the export alone.

**Watch item:** `ChargeClass` is marked "Not currently used." That is valid only if IBM never emits rows that correct a previously invoiced billing period. If prior-month corrections appear as `Adjustment` rows, they must carry `ChargeClass` = "Correction".

### 1.5 Deviations to fix

- `ChargeCategory`: The documented set is `Usage`, `Purchase`, `Tax`, `Adjustment`. FOCUS also defines `Credit`, and IBM Cloud has promotional and offer credits (the `x_OfferId` and `x_OfferCredit` columns show them). Credit-bearing rows should carry `ChargeCategory` = "Credit" rather than being folded into `Adjustment` or netted only into an extension column.
- `PricingCurrencyListUnitPrice`, `PricingCurrencyContractedUnitPrice`, `PricingCurrencyEffectiveCost`: For IBM these are optional (IBM has no virtual currency), but once present the spec forbids null in them for usage and purchase rows, and forbids null in `PricingCurrencyEffectiveCost` entirely. Emitting the headers always null is a deviation. Either drop the three columns or populate them (equal to the billing-currency values when pricing and billing currency match).
- `PricingQuantity`: Typed `string` in the JSON schema; FOCUS requires Decimal. CSV output is unaffected in practice, but JSON consumers will need to cast.
- `PricingCategory`: The schema description gives "Standard, On-Demand" as examples. FOCUS allows only `Standard`, `Dynamic`, `Committed`, and `Other`. On-demand list-rate charges are `Standard`.
- `ServiceCategory`: The schema description gives "Compute, Storage, Network" as examples. The FOCUS value is `Networking`. Confirm emitted values match the allowed set.
- `ProviderName` consistency: The console docs say "Always IBM"; the API schema says "typically IBM Cloud." Either is valid, but one dataset should use one value consistently.
- `Tags` (format, not counted as a deviation): IBM Cloud supports both `key:value` tags and bare labels. FOCUS requires a JSON key-value object, with valueless tags set to `true`. Confirm the export serializes bare labels that way.

**Already done right:** FOCUS column IDs used natively for the full 57-column set, `x_` prefix on every extension, ISO 4217 currencies, ISO 8601 charge and billing periods, the full distinct-value cost family with amortized `EffectiveCost`, valid `ChargeFrequency` values, and capacity-reservation columns correctly left null.

---

## Part 2: The path forward

### 2.1 Which FOCUS version to target

Stay on v1.2 for the conformance submission: it is the certification badge version and the only value IBM's `x-focus-version` header accepts. When IBM moves to v1.3 or later, `ProviderName` and `PublisherName` are deprecated in v1.3 and removed in v1.4, and later releases add datasets (Contract Commitment, Invoice Detail, billing-period data) that would put IBM's separate invoice data to use. The FOCUS site now lists releases through v1.5.

### 2.2 What certification requires

FOCUS conformance for data generators runs through the FinOps Foundation. IBM Cloud is already listed as a Supported data generator; the Conformant designation is earned by submitting a conformant dataset, public sample data, a native-to-FOCUS mapping, and a Conformance Gap Report (this analysis is its seed). Membership is required for certification; contributing to the spec is open and free. Contact `member-cert@finops.org` for the RFI. Validate output with the open-source FOCUS Validator against the Requirements Model.

### 2.3 Phased roadmap

**Phase 0: Validate what exists.** Run a live account-level CSV, a JSON page, and an enterprise report through the FOCUS Validator. Publish the enterprise report's column list and a sample file, since the directory-linked documentation shows neither.

**Phase 1: Fix the deviations.** Drop or populate the three pricing-currency columns, emit `Credit` for credit rows, correct `PricingCategory` and `ServiceCategory` values, type `PricingQuantity` as a number in JSON, and settle on one `ProviderName` value. Confirm `ChargeClass` handling for prior-period corrections.

**Phase 2: Close the Conditional gaps.** Populate `SubAccountId` and `SubAccountName` with child account IDs and names in the enterprise report. Add `SkuPriceId` (and `SkuPriceDetails` where useful) tied to the catalog price point.

**Phase 3: Round out Recommended columns.** Add `InvoiceId` from the invoicing system.

**Phase 4: Mature toward the latest version.** Consider daily charge periods, track v1.3 and later, drop `ProviderName`/`PublisherName` when moving past v1.2, and pursue the Conformant designation.

### 2.4 FOCUS Use Cases unlocked

- **Available today:** effective-cost and savings reporting (`Determine Effective Savings Rate`), list-versus-contracted comparison, spend by service, region, zone, and resource, tag-based allocation, and commitment-discount reporting from the commitment-discount family.
- **Unlocked by Phase 1:** accurate credit reporting once `ChargeCategory` = "Credit" is emitted, and corrections reporting (`Report corrections for a previously invoiced billing period`) if prior-period corrections are flagged in `ChargeClass`.
- **Unlocked by Phase 2:** child-account chargeback and showback in enterprises, and unit-price tracking over time through `SkuPriceId`.
- **Unlocked by Phase 3:** invoice reconciliation through `InvoiceId`.
- **Limited by the model:** daily trend analysis and anomaly detection are constrained by monthly charge periods. Capacity-reservation use cases are out of scope; IBM Cloud has no such construct.

---

## Part 3: Immediate next steps

1. Run live account-level and enterprise exports through the FOCUS Validator and record what it flags.
2. Publish the enterprise FOCUS report's column list and a public sample file.
3. Drop or populate the always-null pricing-currency columns.
4. Correct `ChargeCategory` (add `Credit`), `PricingCategory`, and `ServiceCategory` values, and type `PricingQuantity` as a number in JSON.
5. Populate `SubAccountId`/`SubAccountName` for enterprise child accounts and add `SkuPriceId`.
6. Engage `member-cert@finops.org` on the Conformant RFI when the dataset validates clean.

---

## Confidence summary

- **Data source (high for the account-level export; moderate for the enterprise report):** The Usage Reports API publishes the `FOCUS_Resource` schema field by field, including which columns are "Not currently used," so the per-column mapping rests on published schema. The enterprise `/v1/focus-reports` method, which the directory links to, documents access and format but no columns; this report assumes it carries the same schema.
- **All 21 Mandatory columns present (high):** Each is in both the API schema and the console field list.
- **Cost columns distinct and amortized (high):** Each cost column has its own documented definition.
- **Sub-account and SKU price gaps (high):** IBM's schema states these columns are not used.
- **Pricing-currency deviation (high):** The always-null headers conflict with the v1.2 nullability rules quoted from the spec.
- **Enum deviations (moderate):** `PricingCategory` "On-Demand" and `ServiceCategory` "Network" appear as examples in schema descriptions; emitted values could differ. The absence of `Credit` is visible in both sources, but how offer credits reach rows is not documented.
- **Commitment-discount population (moderate):** `CommitmentDiscountStatus` and `CommitmentDiscountQuantity` are in the API schema without a "not used" note but are omitted from the console field list.
- **Monthly granularity (moderate):** Inferred from per-month requests and the instance-level usage description; charge-period length is not stated outright.
- **Tags format and `ChargeClass` handling (low):** Not documented; confirm against a live export.
- **Feature levels (high):** Verified against the bundled v1.2 reference and spot-checked live against the FOCUS v1.2 specification on 2026-12-14.

---

## Sources

- focus.finops.org, Get started with FOCUS datasets (provider directory): https://focus.finops.org/docs/implementation/get-started/get-started-with-focus-datasets/
- IBM Cloud Enterprise Usage Reports API, "Get a FOCUS report for an enterprise": https://cloud.ibm.com/docs/apis/enterprise-apis/resource-usage-reports#get-a-focus-report-for-an-enterprise
- IBM Cloud Enterprise Usage Reports API reference: https://cloud.ibm.com/apidocs/enterprise-apis/resource-usage-reports
- IBM Cloud Usage Reports API reference ("Get resource instance usage in FOCUS format" and the `FOCUS_Resource` schema): https://cloud.ibm.com/apidocs/metering-reporting
- IBM Cloud Docs, "Exporting IBM Cloud usage data in FOCUS format for FinOps" (last updated 2026-11-03): https://github.com/ibm-cloud-docs/account/blob/master/export-usage-focus-format.md
- FOCUS Specification v1.2: https://focus.finops.org/docs/specification/v1-2/
- FOCUS Validator and Requirements Model: https://focus.finops.org/
- FinOps Certified FOCUS Conformant: https://www.finops.org/certification-for-organizations/finops-certified-focus-conformant/

---

Written by Beau Nelford, FOCUS Technical Community Architect, acting in a personal and community capacity. This is an unofficial community report based on public documentation. It is not a FOCUS or FinOps Foundation deliverable.

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Product names and marks belong to their owners.

The FinOps Open Cost and Usage Specification is published at https://focus.finops.org.

Found something wrong? Open an issue or pull request in this repository. Vendors and others are welcome to correct a report.
