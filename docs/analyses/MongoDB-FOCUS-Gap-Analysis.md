---
title: "MongoDB Atlas and FOCUS: Conformance Gap Analysis | Gap analyses | FOCUS community (unofficial)"
url: "https://beau-finopsorg.github.io/focus-gap-analyses/analyses/MongoDB-FOCUS-Gap-Analysis.html"
source: "https://github.com/beau-finopsorg/focus-gap-analyses/blob/main/analyses/MongoDB-FOCUS-Gap-Analysis.md"
---

# MongoDB Atlas and FOCUS: Conformance Gap Analysis

*Analysis run: December 14, 2026*


> **About this report.** This is an unofficial community reading of public documentation on the "Analysis run" date above. It is not a certification result or an official project verdict, and it may be incomplete or out of date.
> Ratings use this scale: Aligned, Partially aligned, Not yet aligned (per public docs).
> It is not an official FOCUS, FinOps Foundation, or Linux Foundation publication.
> To correct it, open an issue or pull request in this repository with public evidence. See [DISCLAIMER.md](../DISCLAIMER.md).

**Provider:** MongoDB (MongoDB Atlas)
**Product in scope:** MongoDB Atlas FOCUS Cost and Usage Report (Atlas console download and the FOCUS Data API, `POST /api/atlas/v2/orgs/{orgId}/invoices/{invoiceId}/reports`)
**Prepared:** 2026-12-14
**Source analyzed:** MongoDB Atlas documentation, "Access the FOCUS Cost and Usage Report" (column reference, endpoints, limitations), and the MongoDB product update "Now GA: MongoDB Atlas Support for FOCUS v1.3 Cost and Usage Reports" (August 19, 2026)
**FOCUS baseline:** v1.3 (the version MongoDB ships); certification baseline v1.2 noted where relevant
**Status:** MongoDB is a Supported FOCUS data generator per the focus.finops.org provider directory (FOCUS v1.3, Generally Available). This analysis assesses the completeness of that v1.3 export. Supported is distinct from FinOps Certified FOCUS Conformant, which is earned after submitting a Conformance Gap Report.

---

## Executive summary

MongoDB Atlas now ships a real FOCUS v1.3 export, and it is a strong one. The full cost family is emitted as distinct values in billing currency (`ListCost`, `ContractedCost`, `EffectiveCost`, `BilledCost`, plus both unit prices), and the pricing-currency columns carry the same figures in Atlas Credits, a virtual currency that v1.3 explicitly allows. The account hierarchy maps cleanly (organization to billing account, project to sub-account, cluster to resource name), tags and region are present, the SKU family is complete, and the v1.3 participating-entity columns (`ServiceProviderName`, `HostProviderName`) and `ContractApplied` are already in place.

The column gaps are small and none is a data problem: three Mandatory columns are not documented (`ChargeClass`, plus the deprecated `ProviderName` and `PublisherName`, which v1.3 still requires), and all three are fixed literals or a nullable flag. The substantive gap is coverage, not columns. MongoDB states the export covers usage-based costs only and omits tax line items, adjustments and refunds, and shortfall charges for Monthly or Flex commitments, so the export does not sum to the invoice. MongoDB also sells contract commitments (prepaid and commitment-based Atlas Credits) but publishes no v1.3 Contract Commitment dataset.

**Stat strip:** 65 FOCUS columns (v1.3 Cost and Usage). 39 present. 0 of 3 Mandatory gaps are substantive (fixed literals or a nullable flag). 3 deviations to fix. The substantive gaps sit at row and dataset level: tax, adjustment, refund, and shortfall rows are excluded, and no Contract Commitment dataset is published.

**Recommendation:** Add the three trivial Mandatory columns, rename `InvoiceIssuer` to `InvoiceIssuerName`, and bring `ContractApplied` to the FOCUS JSON shape. Then close the coverage gap by adding tax, adjustment, refund, and shortfall rows and a Contract Commitment dataset. With those done the export is a sound basis for a Conformance Gap Report submission.

### Readiness (RAG)

| Dimension | Rating |
|---|---|
| Cost | Strong |
| Granularity | Strong |
| Allocation | Strong |
| Coverage | Partial |
| FOCUS shape | Strong |
| **Overall band** | **Near-ready** |

---

## Part 1: The conformance gap

MongoDB Atlas emits a FOCUS-shaped dataset generated per invoice. This section walks what it exposes, how conformance is judged, and where the export sits column by column.

### 1.1 The data source

Atlas produces the FOCUS Cost and Usage Report in two ways: as a "CSV FOCUS Cost & Usage Report" download from the Invoices page in the Atlas console, or through the FOCUS Data API, which adds three endpoints to the Atlas Administration API. `GET /associatedInvoices` lists invoices for an organization (optionally including linked organizations under cross-org billing), `POST /invoices/{invoiceId}/reports` requests an asynchronous report (`reportType: FOCUS`, `reportFormat: CSV`, `formatSpecVersion: 1.3`), and `GET /invoices/{invoiceId}/reports/{reportId}` returns the state and a download URL valid for 15 minutes. Reports remain available for seven days. Access requires the Organization Billing Admin, Organization Owner, or Organization Billing Viewer role.

Characteristics relevant to FOCUS:

- **FOCUS-native field names:** The report uses FOCUS v1.3 column IDs directly, with five documented custom columns correctly prefixed `x_` (`x_AtlasSku`, `x_BilledDateStart`, `x_BilledDateEnd`, `x_PricingCurrencyRate`, `x_SkuCategory`).
- **Granularity:** `ChargePeriodStart` maps to the legacy CSV "Usage Date" and to line-item `startDate`, so charge records are day-level. Each report is scoped to one invoice (one billing period, one organization). The current, pending month can be queried, but values are not final until the invoice closes.
- **Currency:** Cost columns are in billing currency. `PricingCurrency` is Atlas Credits, with `x_PricingCurrencyRate` giving the credit-to-billing-currency rate, which removes the manual Atlas Credit Unit conversion customers previously did.
- **Account hierarchy:** `BillingAccountId` is the 24-hex organization ID, `SubAccountId` and `SubAccountName` are the project, and `ResourceName` is the cluster name.
- **Contracts and credits:** `ContractApplied` identifies the Atlas Credit that covered the usage and whether it is Prepaid, Promotional, or Elastic.
- **Format:** CSV only.
- **Documented limitations:** The export "covers usage-based costs only." It excludes shortfall charges (Monthly or Flex commitment differences), tax line items, and adjustments or refunds. MongoDB points users to the full invoice in the console for those.

### 1.2 How conformance is judged

FOCUS assigns every column a feature level: Mandatory (must be present and populated), Conditional (required when the provider's business model triggers the condition), Recommended, or Optional. Conformance is judged column by column against the FOCUS Requirements Model. A dataset is conformant when every Mandatory column is present and correctly typed, every applicable Conditional column is populated, and values honor FOCUS allowed-value sets and formats. From v1.3, the specification also defines datasets: Cost and Usage is required, and Contract Commitment is required when the service provider supports contract commitments.

Feature levels in this report were taken from the live v1.3 Cost and Usage dataset definition (65 columns: 23 Mandatory, 37 Conditional, 5 Recommended) on 2026-12-14, because the bundled reference table is anchored to v1.2 and stamped 2026-06-23. Spot checks against the live column pages: `ChargeClass` Mandatory and nullable, `HostProviderName` Mandatory, `ContractApplied` Conditional with a required `Elements` JSON schema, `ResourceId` Conditional, and `PricingCurrency` Conditional with virtual currencies permitted by the Currency Format attribute. The v1.2 levels for columns common to both versions match the bundled reference. The FOCUS specification service now lists v1.5 as its newest release; v1.2 remains the certification baseline.

### 1.3 Column-by-column status

Legend: Present; Present, deviation to fix; Missing: Mandatory; Missing: Recommended; Missing: Conditional; N/A: null valid.

| FOCUS Column | Level | In the source? | Status |
|---|---|---|---|
| AllocatedMethodDetails | R | No | N/A: null valid |
| AllocatedMethodId | C | No | N/A: null valid |
| AllocatedResourceId | C | No | N/A: null valid |
| AllocatedResourceName | C | No | N/A: null valid |
| AllocatedTags | C | No | N/A: null valid |
| AvailabilityZone | R | No | Missing: Recommended |
| BilledCost | M | `BilledCost` | Present |
| BillingAccountId | M | `BillingAccountId` (organization ID) | Present |
| BillingAccountName | M | `BillingAccountName` (organization name) | Present |
| BillingAccountType | C | No | Missing: Conditional |
| BillingCurrency | M | `BillingCurrency` | Present |
| BillingPeriodEnd | M | `BillingPeriodEnd` | Present |
| BillingPeriodStart | M | `BillingPeriodStart` | Present |
| CapacityReservationId | C | No | N/A: null valid |
| CapacityReservationStatus | C | No | N/A: null valid |
| ChargeCategory | M | `ChargeCategory` (documented as `usage`) | Present, deviation to fix |
| ChargeClass | M | No | Missing: Mandatory (trivial) |
| ChargeDescription | M | `ChargeDescription` | Present |
| ChargeFrequency | R | No | Missing: Recommended |
| ChargePeriodEnd | M | `ChargePeriodEnd` | Present |
| ChargePeriodStart | M | `ChargePeriodStart` (usage date) | Present |
| CommitmentDiscountCategory | C | No | N/A: null valid |
| CommitmentDiscountId | C | No | N/A: null valid |
| CommitmentDiscountName | C | No | N/A: null valid |
| CommitmentDiscountQuantity | C | No | N/A: null valid |
| CommitmentDiscountStatus | C | No | N/A: null valid |
| CommitmentDiscountType | C | No | N/A: null valid |
| CommitmentDiscountUnit | C | No | N/A: null valid |
| ConsumedQuantity | C | `ConsumedQuantity` | Present |
| ConsumedUnit | C | `ConsumedUnit` | Present |
| ContractApplied | C | `ContractApplied` (credit name and type) | Present, deviation to fix |
| ContractedCost | M | `ContractedCost` | Present |
| ContractedUnitPrice | C | `ContractedUnitPrice` | Present |
| EffectiveCost | M | `EffectiveCost` | Present |
| HostProviderName | M | `HostProviderName` (AWS, Azure, GCP) | Present |
| InvoiceId | R | No (report is generated per `invoiceId`) | Missing: Recommended |
| InvoiceIssuerName | M | `InvoiceIssuer` (`MongoDB` or `marketplace`) | Present, deviation to fix |
| ListCost | M | `ListCost` | Present |
| ListUnitPrice | C | `ListUnitPrice` | Present |
| PricingCategory | C | No | Missing: Conditional |
| PricingCurrency | C | `PricingCurrency` (Atlas Credits) | Present |
| PricingCurrencyContractedUnitPrice | C | `PricingCurrencyContractedUnitPrice` | Present |
| PricingCurrencyEffectiveCost | C | `PricingCurrencyEffectiveCost` | Present |
| PricingCurrencyListUnitPrice | C | `PricingCurrencyListUnitPrice` | Present |
| PricingQuantity | M | `PricingQuantity` | Present |
| PricingUnit | M | `PricingUnit` | Present |
| ProviderName | M (deprecated) | No | Missing: Mandatory (trivial) |
| PublisherName | M (deprecated) | No | Missing: Mandatory (trivial) |
| RegionId | C | `RegionId` | Present |
| RegionName | C | `RegionName` | Present |
| ResourceId | C | No (cluster name only) | Missing: Conditional |
| ResourceName | C | `ResourceName` (cluster name) | Present |
| ResourceType | C | No (`x_SkuCategory` is custom) | Missing: Conditional |
| ServiceCategory | M | `ServiceCategory` (`Databases`) | Present |
| ServiceName | M | `ServiceName` (`MongoDB Atlas`) | Present |
| ServiceProviderName | M | `ServiceProviderName` (`MongoDB`) | Present |
| ServiceSubcategory | R | No (`x_SkuCategory` is custom) | Missing: Recommended |
| SkuId | C | `SkuId` | Present |
| SkuMeter | C | `SkuMeter` | Present |
| SkuPriceDetails | C | `SkuPriceDetails` (JSON key-value) | Present |
| SkuPriceId | C | `SkuPriceId` | Present |
| SubAccountId | C | `SubAccountId` (project ID) | Present |
| SubAccountName | C | `SubAccountName` (project name) | Present |
| SubAccountType | C | No | N/A: null valid |
| Tags | C | `Tags` | Present |

**Reading the tally:** Of 65 v1.3 Cost and Usage columns, 39 are Present (3 of them carrying a deviation to fix), 3 Mandatory are missing (all trivial), 4 Recommended are missing, 4 Conditional are missing where the model plausibly triggers them (`BillingAccountType`, `PricingCategory`, `ResourceId`, `ResourceType`), and 15 are legitimately N/A (the commitment-discount family, capacity reservations, the split-cost-allocation family, and `SubAccountType`, since projects are the only sub-account type). Of the 23 Mandatory columns, 20 are present.

Against the v1.2 certification baseline (57 columns), the picture is the same: the export lacks the same three Mandatory columns, and it carries v1.3-only columns (`ContractApplied`, `HostProviderName`, `ServiceProviderName`) that v1.2 does not define.

### 1.4 What is solved, and what remains

**Solved (the substantive work):** The cost columns are the load-bearing part of any FOCUS dataset, and Atlas emits them as distinct values in billing currency, with `EffectiveCost` defined as amortized cost after reduced rates and discounts and `BilledCost` as the invoiced amount. This removes the list-cost trap the previous review found in the native invoice API, where credits and adjustments lived only at the invoice grain. The virtual-currency model, which is how Atlas actually meters, is represented the way v1.3 intends: Atlas Credits in `PricingCurrency`, the pricing-currency cost columns, and the conversion rate in `x_PricingCurrencyRate`. Allocation dimensions (organization, project, cluster, region, tags), the full SKU family, and day-level charge periods are present.

**The three Mandatory gaps are trivial, not substantive:**

- `ChargeClass`: Mandatory but nullable, populated only to flag corrections to a previously invoiced period. Adding the column and leaving it null on normal charges satisfies the requirement.
- `ProviderName` and `PublisherName`: deprecated in v1.3 but still Mandatory there, and removed in v1.4. Both are the literal `MongoDB` for direct billing and can mirror `ServiceProviderName`.

No missing Mandatory column represents data that does not exist in the source.

**The substantive gaps are coverage:**

- **Excluded rows.** Tax, adjustments, refunds, and Monthly or Flex shortfall charges are not in the export. FOCUS expects the Cost and Usage dataset to represent every charge, with `ChargeCategory` values `Tax`, `Adjustment`, `Credit`, and `Purchase` alongside `Usage`. Until those rows are added, `BilledCost` summed over the export will not reconcile to the invoice total, which blocks invoice reconciliation from FOCUS data alone. MongoDB holds this data on the invoice, so this is a reconciliation and packaging task rather than missing data.
- **No Contract Commitment dataset.** Atlas sells contract commitments (prepaid and commitment-based credits), so v1.3 requires the Contract Commitment dataset, which describes each contract and commitment term and joins to `ContractApplied` through `ContractCommitmentId`. The documentation describes only the Cost and Usage report.

**Conditional gaps worth closing:** `ResourceId` should carry a stable cluster identifier, since cluster names are not guaranteed unique across projects. `ResourceType` and `ServiceSubcategory` can be promoted from the custom `x_SkuCategory` (Clusters, Backup, and so on). `PricingCategory` applies because Atlas distinguishes on-demand from commitment-based pricing. `BillingAccountType` applies where cross-org billing distinguishes paying and linked organizations. `InvoiceId` is a trivial add, since every report is generated for a known `invoiceId`.

### 1.5 Deviations to fix

- **`InvoiceIssuerName`:** The documented column ID is `InvoiceIssuer`, not the FOCUS column ID `InvoiceIssuerName`, so a validator will report the Mandatory column as missing. The documented marketplace value is the generic `marketplace`; FOCUS expects the name of the invoicing entity (for example, the specific cloud marketplace).
- **`ChargeCategory`:** The documentation gives the value as lowercase `usage`. FOCUS requires one of the allowed values, which is spelled `Usage`. Emitted values should match the FOCUS spelling exactly.
- **`ContractApplied`:** Documented as identifying the name and type (Prepaid, Promotional, Elastic) of the Atlas Credit used. FOCUS requires a JSON object with an `Elements` array whose objects carry `ContractCommitmentID`, `ContractCommitmentAppliedCost`, `ContractCommitmentAppliedQuantity`, and `ContractCommitmentAppliedUnit`, with any credit type carried as an `x_` custom key.

**Already done right:** FOCUS column IDs used natively, custom columns correctly prefixed `x_`, the full distinct-value cost family, virtual currency handled through the pricing-currency columns, inclusive-start and exclusive-end periods, day-level charge records, project-level sub-accounts, the v1.3 participating-entity columns, a populated SKU family with JSON `SkuPriceDetails`, and a valid `ServiceCategory` (`Databases`).

---

## Part 2: The path forward

### 2.1 Which FOCUS version to target

MongoDB builds to v1.3, and that is the right target for the current export: it is the first version that models virtual currencies, contract commitments, and host-versus-service provider cleanly, all of which fit Atlas. The certification badge has been anchored to v1.2; the column fixes above satisfy both, because the three missing Mandatory columns are required in v1.2 and v1.3 alike. Moving to v1.4 drops `ProviderName` and `PublisherName` and adds Invoice Detail and billing-period datasets, which align naturally with Atlas's invoice-scoped report model and would carry the tax and adjustment detail the current export omits.

### 2.2 What certification requires

FOCUS conformance for data generators runs through the FinOps Foundation. MongoDB is already listed as a Supported data generator; the Conformant designation is earned by submitting a conformant dataset, public sample data, a native-to-FOCUS mapping, and a Conformance Gap Report (this analysis is its seed). Membership is required for certification; contributing to the spec is open and free. Contact `member-cert@finops.org` for the RFI, including which version applies to a v1.3 export. Validate output with the open-source FOCUS Validator against the Requirements Model.

### 2.3 Phased roadmap

**Phase 0: Validate what exists.** Run a real FOCUS report through the FOCUS Validator at v1.3 to confirm types, casing, and the `Tags` and `ContractApplied` JSON shapes. Publish a public sample file.

**Phase 1: Close the trivial Mandatory gaps and the header deviation.** Add `ChargeClass` (nullable), `ProviderName` and `PublisherName` (`MongoDB`), rename `InvoiceIssuer` to `InvoiceIssuerName` with the named marketplace as the value, and emit `ChargeCategory` as `Usage`.

**Phase 2: Close the coverage gap.** Add tax (`Tax`), adjustment and refund (`Adjustment` or `Credit`), and shortfall (`Purchase` or `Usage`, per the commitment terms) rows so the export reconciles to the invoice, and set `ChargeClass` to `Correction` where an adjustment corrects a prior period.

**Phase 3: Model contracts and round out Conditional columns.** Bring `ContractApplied` to the `Elements` schema and publish the Contract Commitment dataset. Add `ResourceId`, `ResourceType`, `PricingCategory`, `BillingAccountType`, and the Recommended `InvoiceId`, `ServiceSubcategory`, and `ChargeFrequency`.

**Phase 4: Mature toward the latest version.** Track v1.4 and later, drop `ProviderName` and `PublisherName`, adopt the Invoice Detail dataset, and pursue the Conformant designation.

### 2.4 FOCUS Use Cases unlocked

- **Available today:** `Determine effective savings rate`, `Determine effective savings rate by service`, `Analyze service costs by subaccount`, `Analyze service costs by region`, `Analyze tag coverage`, `Analyze resource costs by SKU`, `Identify anomalous daily spending by subaccount, region, and service`, `Analyze effective cost by pricing currency`, `Calculate consumption of virtual currency within a billing period`, and `Analyze cost by participating entities`, all supported by the present cost family, dimensions, and day-level records.
- **Unlocked by Phase 1:** `Report corrections for a previously invoiced billing period` once `ChargeClass` exists, and `Analyze marketplace vendors costs` once `InvoiceIssuerName` names the marketplace.
- **Unlocked by Phase 2:** `Verify accuracy of provider invoices aka invoice reconciliation`, `Update budgets with billed costs`, and `Analyze credit memos`, all of which need tax, adjustment, and refund rows.
- **Unlocked by Phase 3:** `Join contract commitment details with usage charges`, `Track contract commitment burn-down over time`, and `Report on initial contract commitments`, which need the Contract Commitment dataset and a conformant `ContractApplied`.
- **Out of scope for this model:** commitment-discount and capacity-reservation use cases; Atlas models its commitments as contract commitments, not resource-based commitment discounts or capacity reservations, so those column families are correctly N/A.

---

## Part 3: Immediate next steps

1. Run a live v1.3 report through the FOCUS Validator and record the deviations it flags.
2. Add `ChargeClass`, `ProviderName`, and `PublisherName`, and rename `InvoiceIssuer` to `InvoiceIssuerName`.
3. Emit `ChargeCategory` values with the exact FOCUS spelling (`Usage`).
4. Add tax, adjustment, refund, and shortfall rows so the export reconciles to the invoice.
5. Reshape `ContractApplied` to the FOCUS `Elements` schema and publish a Contract Commitment dataset.
6. Engage `member-cert@finops.org` on the Conformant RFI when the dataset validates clean.

---

## Confidence summary

- **Data source (high):** MongoDB's documentation lists every column in the FOCUS export with definitions, endpoints, and limitations, and the focus.finops.org directory lists MongoDB as v1.3, Generally Available. The mapping rests on published schema. No public sample file was available, so values were not inspected directly.
- **Cost columns present and distinct (high):** All four cost columns, both unit prices, and the three pricing-currency columns are individually documented with distinct definitions.
- **Missing Mandatory columns are trivial (high):** `ChargeClass` is nullable, and `ProviderName` and `PublisherName` are fixed literals. None of the three appears in MongoDB's documented column list.
- **Coverage gap (high):** The exclusion of tax, adjustments, refunds, and shortfall charges is stated in MongoDB's own Limitations section.
- **Deviations (medium):** The `InvoiceIssuer` header, the lowercase `usage` value, and the `ContractApplied` description come from documentation prose and may differ from emitted files. The `Tags` JSON shape is not documented and should be confirmed in a live report.
- **Granularity (medium to high):** Day-level records are inferred from `ChargePeriodStart` mapping to the legacy "Usage Date" and line-item `startDate`; the documentation does not state the grain explicitly.
- **Conditional gaps (medium):** `ResourceId`, `ResourceType`, `PricingCategory`, and `BillingAccountType` are classified as missing because the model plausibly triggers them; MongoDB may judge some not applicable.
- **Feature levels (high):** Taken from the live v1.3 Cost and Usage dataset definition on 2026-12-14, because the bundled reference covers v1.2 in full; spot checks for columns common to both versions matched the bundled table. The specification service lists v1.5 as the newest release, newer than the bundled reference's stamp.

---

## Sources

- MongoDB Atlas, "Access the FOCUS Cost and Usage Report": https://www.mongodb.com/docs/atlas/billing/focus-report/
- MongoDB, "Now GA: MongoDB Atlas Support for FOCUS v1.3 Cost and Usage Reports" (August 19, 2026): https://www.mongodb.com/products/updates/now-ga-mongodb-atlas-support-for-focus-v1-3-cost-and-usage-reports/
- MongoDB Atlas, "Manage Invoices": https://www.mongodb.com/docs/atlas/billing/invoices/
- FOCUS provider directory: https://focus.finops.org/docs/implementation/get-started/get-started-with-focus-datasets/
- FOCUS Specification v1.3, Cost and Usage dataset: https://focus.finops.org/docs/specification/v1-3/datasets/cost-and-usage/
- FOCUS Specification v1.3, Contract Commitment dataset: https://focus.finops.org/docs/specification/v1-3/datasets/contract-commitment/
- FOCUS Specification v1.2: https://focus.finops.org/focus-specification/v1-2/
- FOCUS column library: https://focus.finops.org/focus-columns/
- FOCUS Validator and Requirements Model: https://focus.finops.org/

---

Written by Beau Nelford, FOCUS Technical Community Architect, acting in a personal and community capacity. This is an unofficial community report based on public documentation. It is not a FOCUS or FinOps Foundation deliverable.

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Product names and marks belong to their owners.

The FinOps Open Cost and Usage Specification is published at https://focus.finops.org.

Found something wrong? Open an issue or pull request in this repository. Vendors and others are welcome to correct a report.
