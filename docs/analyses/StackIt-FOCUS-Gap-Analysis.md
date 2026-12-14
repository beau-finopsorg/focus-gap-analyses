---
title: "STACKIT and FOCUS: Conformance Gap Analysis | Gap analyses | FOCUS community (unofficial)"
url: "https://beau-finopsorg.github.io/focus-gap-analyses/analyses/StackIt-FOCUS-Gap-Analysis.html"
source: "https://github.com/beau-finopsorg/focus-gap-analyses/blob/main/analyses/StackIt-FOCUS-Gap-Analysis.md"
---

# STACKIT and FOCUS: Conformance Gap Analysis

*Analysis run: December 14, 2026*


> **About this report.** This is an unofficial community reading of public documentation on the "Analysis run" date above. It is not a certification result or an official project verdict, and it may be incomplete or out of date.
> Ratings use this scale: Aligned, Partially aligned, Not yet aligned (per public docs).
> It is not an official FOCUS, FinOps Foundation, or Linux Foundation publication.
> To correct it, open an issue or pull request in this repository with public evidence. See [DISCLAIMER.md](../DISCLAIMER.md).

**Provider:** STACKIT (STACKIT GmbH & Co. KG, part of Schwarz Digits)
**Product in scope:** STACKIT FOCUS report (generally available), a scheduled export delivered to the customer's Object Storage bucket
**Prepared:** 2026-12-14
**Source analyzed:** STACKIT public documentation (FOCUS report overview, FOCUS conformance gaps, report storage and invoice data, invoice reconciliation, export schedule setup, platform release notes) and the downloadable STACKIT example FOCUS report (CSV, 1,000 rows, 61 columns)
**FOCUS baseline:** v1.2 (the version STACKIT ships, and the current certification baseline)
**Status:** STACKIT is a Supported FOCUS data generator per the focus.finops.org provider directory (v1.2, Generally Available). This analysis assesses the completeness of that v1.2 export. Supported is distinct from FinOps Certified FOCUS Conformant, which is earned after submitting a Conformance Gap Report.

---

## Executive summary

STACKIT ships a generally available FOCUS v1.2 export (announced September 18, 2026) that emits all 57 v1.2 columns by column ID, plus eight `x_` extension columns. The shape is right: valid enums, EUR currency, daily charge periods, resource-level rows, key-value tags, and an `InvoiceId` back-filled once the monthly invoice is issued. The biggest change since the Beta-era review is allocation: STACKIT now populates `SubAccountId` and `SubAccountName` with the STACKIT project and is deprecating its `x_ProjectId` and `x_ProjectName` workarounds. STACKIT also publishes its own conformance-gaps page, which is unusually candid and is the main source for this re-run.

That page also corrects the earlier, rosier reading. `ContractedCost` and `ContractedUnitPrice` carry list values even though STACKIT applies discounts (exposed in the new `x_DiscountValue` column), so the cost family is not fully conformant. Five Conditional columns ship empty although STACKIT's model triggers them (`ResourceName`, `ResourceType`, `SkuMeter`, `SkuPriceDetails`, `SkuPriceId`), and three of those breach MUST-level nullability rules. `ChargeDescription` is empty, availability zones are not reported, and taxes are excluded from the dataset. No Mandatory column is missing.

**Stat strip:** 57 FOCUS columns (v1.2). 42 present (4 of them with a deviation). 0 of 21 Mandatory columns missing. 4 deviations to fix.

**Recommendation:** Compute `ContractedCost` and `ContractedUnitPrice` from the discount STACKIT already knows, populate `ResourceType`, `SkuPriceId`, and `ResourceName`, then refresh the public sample and run a live export through the FOCUS Validator before applying for FinOps Certified FOCUS conformance.

### Readiness (RAG)

| Dimension | Rating |
|---|---|
| Cost | Partial |
| Granularity | Strong |
| Allocation | Strong |
| Coverage | Partial |
| FOCUS shape | Strong |
| **Overall band** | **Partially aligned** |

---

## Part 1: The conformance gap

STACKIT already emits a native FOCUS dataset, so this is a conformance review of an existing export rather than a mapping exercise. This section walks what STACKIT exposes, how conformance is judged, and where the export sits column by column.

### 1.1 The data source

The customer creates a FOCUS export schedule at customer-account level (Owner or Cost Management Cost Admin role). STACKIT writes the report to a bucket in the customer's own S3-compatible Object Storage at 12:00 UTC, using a service account and access key it provisions for that purpose. The report cannot be downloaded from the STACKIT Portal.

Characteristics relevant to FOCUS:

- **Versions and status:** STACKIT states support for FOCUS 1.1 and 1.2. The platform release notes announced FOCUS 1.2 availability on September 18, 2026, and the overview page no longer carries a Beta label.
- **Scope:** Billing-account level. Each customer account currently contains one billing account. Reseller customer accounts receive their end customers' costs alongside their own.
- **Format and delivery:** Gzip-compressed CSV, split into a new part file every one million records. The customer chooses month-to-date or day-to-date reporting and daily or monthly frequency, with optional overwrite of older files.
- **Granularity:** Daily charge periods, one row per resource component and SKU (for example, `<uuid>_flavor` and `<uuid>_storage` for a database instance).
- **Invoice alignment:** Invoices are issued around the fifth of each month. STACKIT then recreates the month-to-date reports for that month to add `InvoiceId` and any applied credits. Day-to-date reports are not recreated. `BilledCost` carries up to 11 decimal places, while the invoice rounds per project and SKU, and STACKIT documents the rounding method needed to reconcile.
- **Currency:** EUR in both `BillingCurrency` and `PricingCurrency`.
- **Extension columns:** `x_CustomerAccountId`, `x_CustomerAccountName`, `x_ProjectId` and `x_ProjectName` (both deprecated in favor of the SubAccount columns), `x_DiscountValue`, `x_DiscountValueType`, `x_BillingSubAccountId`, and `x_BillingSubAccountName`.
- **Published self-assessment:** STACKIT's conformance-gaps page lists columns without values, columns with deviating values, and support for each of the 16 v1.2 features.

Key limitations observed:

- The downloadable example report lags the documentation. It has 61 columns rather than 65 (the discount and billing sub-account `x_` columns are absent), leaves the SubAccount columns empty, populates `ResourceType` (which the gaps page says is empty), and pairs a May 2025 billing period with a November 2025 charge period.
- Taxes are not in the dataset. STACKIT says so directly in its reconciliation guide.
- STACKIT's folder hierarchy is not yet exposed; a folder path column is listed as planned.

### 1.2 How conformance is judged

FOCUS assigns every column a feature level: Mandatory (must be present and populated where the spec requires), Conditional (required when the provider's business model triggers the condition), Recommended, or Optional. Conformance is judged column by column against the FOCUS Requirements Model. A dataset is conformant when every Mandatory column is present and correctly typed, every applicable Conditional column is populated, and values honor FOCUS allowed-value sets, formats, and nullability rules.

Feature levels in this report were taken from the verified v1.2 reference and spot-checked live against the FOCUS specification on 2026-12-14 (`ContractedCost` Mandatory, `ChargeDescription` Mandatory and nullable, `ResourceName`, `ResourceType`, `RegionName`, `SkuPriceId`, and `SubAccountType` Conditional). STACKIT's `x_` columns follow the custom-column prefix rule.

### 1.3 Column-by-column status

Legend: Present; Present, deviation to fix; Missing: Mandatory; Missing: Recommended; Missing: Conditional; N/A: null valid. A column that ships in the header but is always empty where the spec expects a value is classed as Missing.

| FOCUS Column | Level | In the source? | Status |
|---|---|---|---|
| AvailabilityZone | R | Column present, empty for all services | Missing: Recommended |
| BilledCost | M | `BilledCost` (EUR, 11 decimals) | Present |
| BillingAccountId | M | `BillingAccountId` | Present |
| BillingAccountName | M | `BillingAccountName` | Present |
| BillingAccountType | C | `BillingAccountType` (`Billing Account`) | Present |
| BillingCurrency | M | `BillingCurrency` (EUR) | Present |
| BillingPeriodEnd | M | `BillingPeriodEnd` | Present |
| BillingPeriodStart | M | `BillingPeriodStart` | Present |
| CapacityReservationId | C | Column present, empty (no capacity reservations) | N/A: null valid |
| CapacityReservationStatus | C | Column present, empty | N/A: null valid |
| ChargeCategory | M | `ChargeCategory` (`Usage`; no `Tax` or `Adjustment`) | Present |
| ChargeClass | M | Column present, null (corrections handled by reissued invoices) | Present |
| ChargeDescription | M | Column present, empty for all services | Present, deviation to fix |
| ChargeFrequency | R | `ChargeFrequency` (`Usage-Based`) | Present |
| ChargePeriodEnd | M | `ChargePeriodEnd` (daily) | Present |
| ChargePeriodStart | M | `ChargePeriodStart` (daily) | Present |
| CommitmentDiscountCategory | C | Column present, empty | N/A: null valid |
| CommitmentDiscountId | C | Column present, empty | N/A: null valid |
| CommitmentDiscountName | C | Column present, empty | N/A: null valid |
| CommitmentDiscountQuantity | C | Column present, empty | N/A: null valid |
| CommitmentDiscountStatus | C | Column present, empty | N/A: null valid |
| CommitmentDiscountType | C | Column present, empty | N/A: null valid |
| CommitmentDiscountUnit | C | Column present, empty | N/A: null valid |
| ConsumedQuantity | C | `ConsumedQuantity` | Present |
| ConsumedUnit | C | `ConsumedUnit` (`Hours`, `Gigabyte Hours`) | Present |
| ContractedCost | M | `ContractedCost` (carries list cost) | Present, deviation to fix |
| ContractedUnitPrice | C | `ContractedUnitPrice` (carries list unit price) | Present, deviation to fix |
| EffectiveCost | M | `EffectiveCost` | Present |
| InvoiceId | R | `InvoiceId` (after invoice-driven recreation) | Present |
| InvoiceIssuerName | M | `InvoiceIssuerName` (`STACKIT GmbH & Co KG`) | Present |
| ListCost | M | `ListCost` | Present |
| ListUnitPrice | C | `ListUnitPrice` | Present |
| PricingCategory | C | `PricingCategory` (`Standard`) | Present |
| PricingCurrency | C | `PricingCurrency` (EUR) | Present |
| PricingCurrencyContractedUnitPrice | C | Mirrors `ContractedUnitPrice` (list value) | Present, deviation to fix |
| PricingCurrencyEffectiveCost | C | `PricingCurrencyEffectiveCost` | Present |
| PricingCurrencyListUnitPrice | C | `PricingCurrencyListUnitPrice` | Present |
| PricingQuantity | M | `PricingQuantity` | Present |
| PricingUnit | M | `PricingUnit` | Present |
| ProviderName | M | `ProviderName` (`STACKIT GmbH & Co KG`) | Present |
| PublisherName | M | `PublisherName` (`STACKIT GmbH & Co KG`) | Present |
| RegionId | C | `RegionId` (`eu01`) | Present |
| RegionName | C | `RegionName` (`eu01`) | Present |
| ResourceId | C | `ResourceId` (resource UUID plus component) | Present |
| ResourceName | C | Column present, empty (planned) | Missing: Conditional |
| ResourceType | C | Column present, empty per gaps page | Missing: Conditional |
| ServiceCategory | M | `ServiceCategory` (`Storage`, `Databases`) | Present |
| ServiceName | M | `ServiceName` | Present |
| ServiceSubcategory | R | `ServiceSubcategory` (`Block Storage`, `Relational Databases`, `Backup Storage`) | Present |
| SkuId | C | `SkuId` (for example, `ST-0065901`) | Present |
| SkuMeter | C | Column present, empty | Missing: Conditional |
| SkuPriceDetails | C | Column present, empty | Missing: Conditional |
| SkuPriceId | C | Column present, empty | Missing: Conditional |
| SubAccountId | C | `SubAccountId` (STACKIT project ID) | Present |
| SubAccountName | C | `SubAccountName` (STACKIT project name) | Present |
| SubAccountType | C | `SubAccountType` (not listed as a gap) | Present |
| Tags | C | `Tags` (JSON key-value object from resource labels) | Present |

**Reading the tally:** Of 57 v1.2 columns, all 57 are emitted. 42 are Present, 4 of them with a deviation (`ChargeDescription`, `ContractedCost`, `ContractedUnitPrice`, `PricingCurrencyContractedUnitPrice`). No Mandatory column is missing. 5 Conditional columns are Missing because STACKIT's model triggers them but they ship empty (`ResourceName`, `ResourceType`, `SkuMeter`, `SkuPriceDetails`, `SkuPriceId`). 1 Recommended column is Missing (`AvailabilityZone`). 9 Conditional columns are legitimately N/A (the seven-column commitment-discount family and the two capacity-reservation columns).

### 1.4 What is solved, and what remains

**Solved:**

- **Schema and shape.** Every v1.2 column ships under its FOCUS column ID, enums are valid members (`ChargeCategory` `Usage`, `ChargeFrequency` `Usage-Based`, `ServiceCategory` `Storage` and `Databases`), timestamps are ISO 8601 UTC with daily inclusive-start, exclusive-end periods, and extensions use the `x_` prefix.
- **Allocation.** `SubAccountId` and `SubAccountName` now carry the STACKIT project, which is the natural FOCUS sub-account. Combined with resource-level `ResourceId`, label-driven `Tags`, and the billing sub-account extension columns, costs can be allocated by project, label, and resource without leaning on proprietary columns. STACKIT is retiring `x_ProjectId` and `x_ProjectName` accordingly.
- **Billed and effective cost.** `BilledCost` and `EffectiveCost` reflect what STACKIT charges, credits are added when month-to-date reports are recreated after invoicing, and STACKIT documents a rounding method that reconciles the export to the invoice net amount. This is not the list-cost trap: STACKIT reconciles invoice-time adjustments back into the usage rows.
- **Invoice linkage.** `InvoiceId` is populated on recreated month-to-date reports.

**What remains, ordered by weight:**

- **Contracted cost is list cost (substantive in effect, plumbing in fix).** STACKIT applies discounts and exposes them per row in `x_DiscountValue`, yet `ContractedCost`, `ContractedUnitPrice`, and by extension `PricingCurrencyContractedUnitPrice` carry list values. The spec defines `ContractedCost` as contracted unit price times pricing quantity, defaulting to list cost only when negotiated discounts do not apply. Any customer with a negotiated discount gets a wrong savings calculation from list versus contracted cost. The data to fix it already exists in STACKIT's pipeline.
- **Three Conditional columns break MUST-level nullability rules.** `ResourceType` MUST NOT be null when `ResourceId` is not null; `SkuPriceId` MUST NOT be null on `Usage` and `Purchase` rows when the provider publishes price lists, which STACKIT does; `ResourceName` MUST NOT be null when the resource has a display name, and STACKIT resources do. STACKIT documents `ResourceName` as planned and tells users to look names up through each service API.
- **SKU price detail.** `SkuMeter` and `SkuPriceDetails` are empty. Both are Conditional on the provider supporting unit pricing concepts, which STACKIT does.
- **Taxes and adjustments.** The dataset excludes taxes, and STACKIT says `Tax` and `Adjustment` charge categories are not supported. Summed `BilledCost` therefore reconciles to the net, not gross, invoice amount, and credit rows' categorization is not documented.
- **Commitments.** The commitment-discount family is empty, and STACKIT's gaps page says commitments are not integrated into the report. If STACKIT sells commitment-based discounts, these seven columns move from N/A to Missing: Conditional.
- **Availability zone.** STACKIT runs zones (`eu01-1`, `eu01-2`, `eu01-3`, and the metro zone `eu01-m`), but `AvailabilityZone` is empty for every service. It is Recommended, so it does not block conformance.

### 1.5 Deviations to fix

- `ContractedCost`: Carries list cost. Compute it from the contracted unit price after negotiated discounts, so that `ListCost` minus `ContractedCost` equals the negotiated saving.
- `ContractedUnitPrice`: Carries list unit price. Emit the discounted unit price so that `ContractedUnitPrice` times `PricingQuantity` equals `ContractedCost`, as the spec requires.
- `PricingCurrencyContractedUnitPrice`: Mirrors `ContractedUnitPrice` in the sample, so it inherits the same list-price error. Fix it alongside.
- `ChargeDescription`: Empty for all services. The column is nullable, but the spec says it SHOULD NOT be null; a short human-readable summary (service, SKU, and unit price) is expected.

Observations worth reviewing, not counted as deviations:

- `ServiceName` values read as SKU-level product names with a region suffix (for example, `Block Storage for SQLServer Premium-Capacity-EU01`). The spec frames a service as a purchasable offering; collapsing these to service-level names (for example, `Block Storage`) would make service-level analysis cleaner.
- `RegionName` repeats `RegionId` (`eu01`). A display name such as "Germany South (EU01)" would be more useful, and STACKIT marks the v1.2 Location feature as unsupported.
- The public example report predates the current documentation (see 1.1). Since public sample data is a certification deliverable, refresh it to the current 65-column layout with consistent billing and charge periods.

**Already done right:** FOCUS column IDs throughout, all 21 Mandatory columns present, valid enum values, ISO 4217 currency, daily ISO 8601 periods, a populated SubAccount family, key-value tags, back-filled `InvoiceId`, disciplined `x_` extensions with a published deprecation path, and a public conformance-gaps page that states the export's limitations plainly.

---

## Part 2: The path forward

### 2.1 Which FOCUS version to target

Baseline conformance against v1.2, which STACKIT ships and which anchors the current certification badge. STACKIT lists FOCUS 1.3 adoption as planned. Design forward with two changes in mind: v1.3 deprecates `ProviderName` and `PublisherName` (removed in v1.4), and v1.3 is the point at which STACKIT should drop `x_ProjectId` and `x_ProjectName` as announced. v1.4 adds Invoice Detail and billing-period datasets for reconciliation, a natural fit given that STACKIT already back-fills `InvoiceId` and documents invoice rounding. The FOCUS specification site now also lists v1.5 as the newest release.

### 2.2 What certification requires

FOCUS conformance for data generators runs through the FinOps Foundation. STACKIT is listed as a Supported data generator, and the directory shows a published conformance gap report but no conformance certificate. STACKIT lists FOCUS conformant report certification as a planned feature. The Conformant designation is earned by submitting a conformant dataset, public sample data, a native-to-FOCUS mapping, and a Conformance Gap Report. Membership is required for certification; contributing to the spec is open and free. Contact `member-cert@finops.org` for the RFI. Validate output with the open-source FOCUS Validator against the Requirements Model.

### 2.3 Phased roadmap

**Phase 0: Validate what exists.** Run a current live export through the FOCUS Validator against v1.2 and record its findings. Refresh the public example report so it matches the documented 65-column layout and the live data.

**Phase 1: Fix the cost family.** Compute `ContractedCost`, `ContractedUnitPrice`, and `PricingCurrencyContractedUnitPrice` from the discount already applied per row. This clears the only MUST-level error in a Mandatory column.

**Phase 2: Close the MUST-level Conditional gaps.** Populate `ResourceType` for every row with a `ResourceId`, emit `SkuPriceId` (it may equal `SkuId` where a SKU has one price), and ship the planned `ResourceName`.

**Phase 3: Round out coverage.** Populate `ChargeDescription`, `SkuMeter`, `SkuPriceDetails`, and `AvailabilityZone`. Add `Tax` rows so `BilledCost` reconciles to the gross invoice, document how credits are categorized, and ship the planned folder path for hierarchy-based allocation. If commitment-based discounts exist, bring them into the report.

**Phase 4: Certify and mature.** Pursue FinOps Certified FOCUS conformance on v1.2, then adopt v1.3 (dropping the deprecated project extensions), and plan the v1.4 reconciliation datasets.

### 2.4 FOCUS Use Cases unlocked

- **Available today:** `Analyze costs by service name`, `Analyze service costs by region`, `Analyze service costs month over month`, `Analyze resource costs by SKU`, `Analyze costs of components of a resource`, `Compare resource usage month over month`, `Identify anomalous daily spending by subaccount and region`, `Analyze tag coverage`, and `Analyze service costs by subaccount`, all supported by daily, resource-level rows, a populated SubAccount family, and label-driven tags.
- **Unlocked by Phase 1:** negotiated-savings reporting that compares `ListCost` with `ContractedCost`, including `Determine effective savings rate`, which today understates savings for customers with negotiated discounts.
- **Unlocked by Phase 2 and Phase 3:** unit-price verification and tracking through `SkuPriceId` and `SkuPriceDetails`, `Analyze the different metered costs for a particular SKU` through `SkuMeter`, readable resource-level reports through `ResourceName`, resource-type trend analysis through `ResourceType`, and gross invoice reconciliation once tax rows exist.
- **Out of scope for this model:** capacity-reservation use cases (STACKIT offers no capacity reservations) and, unless STACKIT brings commitments into the report, commitment-discount coverage and utilization use cases. Multi-currency use cases do not apply, since STACKIT bills in EUR only.

---

## Part 3: Immediate next steps

1. Run a live v1.2 export through the FOCUS Validator and record the deviations it flags.
2. Correct `ContractedCost`, `ContractedUnitPrice`, and `PricingCurrencyContractedUnitPrice` using the discount behind `x_DiscountValue`.
3. Populate `ResourceType`, `SkuPriceId`, and `ResourceName`.
4. Replace the public example report with a current, internally consistent sample.
5. Populate `ChargeDescription`, decide on tax rows, and document credit categorization.
6. Engage `member-cert@finops.org` on the Conformant RFI once the export validates clean.

---

## Confidence summary

- **Supported status and GA (high):** The focus.finops.org directory lists STACKIT as v1.2, Generally Available, with a conformance gap report and no certificate; STACKIT's release notes announce FOCUS 1.2 availability on September 18, 2026.
- **Column presence (high):** All 57 v1.2 columns appear in the example CSV header, and STACKIT states that every Mandatory column is included.
- **Empty and deviating columns (high):** Taken from STACKIT's own conformance-gaps page (updated November 16, 2026) and consistent with the example data, except where noted below.
- **SubAccount population (medium):** STACKIT's documentation says `SubAccountId` and `SubAccountName` carry the project, and its reconciliation guide relies on them, but the public example report leaves them empty. `SubAccountType` is rated Present because the gaps page does not list it; this has not been seen populated in public data.
- **`ResourceType` (medium):** The gaps page says it is empty, while the older example report populates it. This report follows the newer documentation.
- **`PricingCurrencyContractedUnitPrice` deviation (medium):** Inferred from identical values in the sample and the documented `ContractedUnitPrice` deviation; STACKIT's page does not list it separately.
- **Commitment family as N/A (medium):** STACKIT's wording ("we do not have commitments integrated into the FOCUS report") leaves open whether commitment-based discounts exist outside the report.
- **Credit and tax handling (medium):** Credits are documented as added on recreation, but their `ChargeCategory` is not stated; taxes are documented as excluded.
- **Feature levels (high):** Verified against the bundled v1.2 reference and spot-checked live against the FOCUS specification on 2026-12-14. The bundled reference (stamped 2026-06-23) names v1.4 as latest; the live specification now lists v1.5, which does not affect the v1.2 baseline used here.
- **Not a certification result.** No FOCUS Validator run was performed for this report; ratings reflect public documentation and the published sample.

---

## Sources

- STACKIT docs, FOCUS report: https://docs.stackit.cloud/platform/cost-and-billing/focus/
- STACKIT docs, FOCUS conformance gaps: https://docs.stackit.cloud/platform/cost-and-billing/focus/conformance-gaps/
- STACKIT docs, FOCUS report storage and invoice data: https://docs.stackit.cloud/platform/cost-and-billing/focus/report-storage-and-updates/
- STACKIT docs, Reconcile FOCUS costs with your invoice: https://docs.stackit.cloud/platform/cost-and-billing/focus/reconcile-focus-costs-with-invoice/
- STACKIT docs, Create a FOCUS export schedule: https://docs.stackit.cloud/platform/cost-and-billing/focus/create-focus-export-schedule/
- STACKIT example FOCUS report (CSV, linked from the FOCUS report page): https://docs.stackit.cloud/platform/cost-and-billing/focus/
- STACKIT platform release notes, "FOCUS 1.2. is available at STACKIT" (September 18, 2026): https://docs.stackit.cloud/platform/release-notes/
- STACKIT docs, Regions and availability zones: https://docs.stackit.cloud/products/compute-engine/server/basics/regions-and-availability-zones/
- FOCUS provider directory: https://focus.finops.org/docs/implementation/get-started/get-started-with-focus-datasets/
- FOCUS Specification v1.2: https://focus.finops.org/docs/specification/v1-2/
- FOCUS Validator and Requirements Model: https://focus.finops.org/

---

Written by Beau Nelford, FOCUS Technical Community Architect, acting in a personal and community capacity. This is an unofficial community report based on public documentation. It is not a FOCUS or FinOps Foundation deliverable.

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Product names and marks belong to their owners.

The FinOps Open Cost and Usage Specification is published at https://focus.finops.org.

Found something wrong? Open an issue or pull request in this repository. Vendors and others are welcome to correct a report.
