---
title: "Pinecone and FOCUS: Conformance Gap Analysis | Gap analyses | FOCUS community (unofficial)"
url: "https://beau-finopsorg.github.io/focus-gap-analyses/analyses/Pinecone-FOCUS-Gap-Analysis.html"
source: "https://github.com/beau-finopsorg/focus-gap-analyses/blob/main/analyses/Pinecone-FOCUS-Gap-Analysis.md"
---

# Pinecone and FOCUS: Conformance Gap Analysis

*Analysis run: December 14, 2026*


> **About this report.** This is an unofficial community reading of public documentation on the "Analysis run" date above. It is not a certification result or an official project verdict, and it may be incomplete or out of date.
> Ratings use this scale: Aligned, Partially aligned, Not yet aligned (per public docs).
> It is not an official FOCUS, FinOps Foundation, or Linux Foundation publication.
> To correct it, open an issue or pull request in this repository with public evidence. See [DISCLAIMER.md](../DISCLAIMER.md).

**Provider:** Pinecone (vector database)
**Product in scope:** Pinecone cost and usage export (console Usage page and Admin API `POST /admin/cost-usage-exports`, Enterprise plan)
**Prepared:** 2026-12-14
**Source analyzed:** Pinecone documentation, "Download a usage report"; Admin API reference, "Create a cost usage export" (45-column list and row semantics); Pinecone's published sample CSV (`cost-usage-export-sample.csv`); Pinecone release notes (October 14, 2026); "Understanding cost" (minimum usage and prepaid credits)
**FOCUS baseline:** v1.4 Cost and Usage dataset (the version Pinecone ships, ratified 2026-06-04). **Certification baseline:** v1.2 (current certification baseline).
**Status:** Pinecone is a Supported FOCUS data generator per the focus.finops.org provider directory (FOCUS v1.4, Generally Available). This analysis assesses the completeness of that v1.4 export. Supported is distinct from FinOps Certified FOCUS Conformant, which is earned after submitting a Conformance Gap Report.

---

## Executive summary

Pinecone ships a FOCUS v1.4 Cost and Usage export, and it is one of the cleaner native exports in this series. All 21 Mandatory v1.4 columns are present under their FOCUS column IDs, including the v1.4 participating-entity pair (`ServiceProviderName`, `HostProviderName`). The cost family carries distinct values: `ListCost` at list price, `ContractedCost` after the negotiated discount, and `EffectiveCost` and `BilledCost` alongside. Rows are daily, per project (`SubAccountId`), per resource, and per SKU, with `SkuId`, `SkuPriceId`, `SkuMeter`, `InvoiceId`, and key-value `Tags`. Pinecone-specific fields use the `x_` prefix, as FOCUS requires.

The gaps are narrow but real. Four present columns carry deviations. The unit prices are back-calculated from costs rounded to three decimals, so the same `SkuPriceId` shows different `ListUnitPrice` and `ContractedUnitPrice` values on different rows. `ResourceName` is populated for embedding and reranking models while `ResourceId` is null, which the spec forbids. Project-level tags sit in the custom `x_ProjectMetadata` column instead of `Tags`. The larger open question is cost completeness: Pinecone sells prepaid credits, committed-use contracts, and plans with a monthly minimum usage commitment, yet the export documentation does not say how credit drawdown, prepayment amortization, or minimum-commitment shortfall rows appear, and `ContractApplied` and `CommitmentProgramEligibilityDetails` are absent. The FOCUS export is also limited to the Enterprise plan.

**Stat strip:** 65 FOCUS Cost and Usage columns (v1.4). 42 present. 0 of 21 Mandatory columns missing. 4 deviations to fix.

**Recommendation:** Treat the Pinecone export as a sound FOCUS v1.4 dataset for allocation and reporting today. To close the gap, emit the published unit price per `SkuPriceId`, null `ResourceName` where `ResourceId` is null (or give models a `ResourceId`), fold project tags into `Tags`, and document and emit how prepaid credits, committed-use contracts, and minimum-usage shortfall flow through `EffectiveCost`, `BilledCost`, and `ContractApplied`.

### Readiness (RAG)

| Dimension | Rating |
|---|---|
| Cost | Partial |
| Granularity | Strong |
| Allocation | Strong |
| Coverage | Partial |
| FOCUS shape | Strong |
| **Overall band** | **Near-ready** |

---

## Part 1: The conformance gap

Pinecone already emits a FOCUS-shaped dataset. This section walks what it exposes, how conformance is judged, and where the export sits column by column.

### 1.1 The data source

Pinecone delivers usage and cost data from the **Settings > Usage** page in the console and, on the Enterprise plan, through the Admin API. The API flow takes three requests: `POST /admin/cost-usage-exports` with a `period_start` and an exclusive `period_end` (whole UTC days, up to 365 days back, defaulting to the trailing 30 complete days), a poll on `GET /admin/cost-usage-exports/{id}`, and a download from a signed URL. Pinecone announced the Admin API export in its release notes on October 14, 2026.

Characteristics relevant to FOCUS:

- **FOCUS-native field names:** The archive holds CSV files whose 45 columns follow the FOCUS v1.4 Cost and Usage dataset: 42 FOCUS columns plus three Pinecone extensions (`x_OrganizationId`, `x_CloudId`, `x_ProjectMetadata`). No native-to-FOCUS renaming transform is needed.
- **Packaging:** A zip archive of CSV parts, each capped at 800,000 rows, plus a `manifest.json` listing the export window, row count, column names, and per-part row counts. Rows are ordered by `ChargePeriodStart`, `SubAccountName`, `ResourceName`, `ChargeDescription`, `SkuId`, and `ResourceId`.
- **Granularity:** The sample shows one-day charge periods (`2026-10-14T00:00:00Z` to `2026-10-15T00:00:00Z`) inside a calendar-month billing period, one row per project, resource, and SKU.
- **Entity mapping:** Organization maps to `x_OrganizationId` and `BillingAccountName`; project maps to `SubAccountId`, `SubAccountName`, and `SubAccountType` (`Project`); resources map to `ResourceId`, `ResourceName`, and `ResourceType` (`index`, `assistant`, `backup`, `collection`, or `environment` for Bring Your Own Cloud). `BillingAccountId` holds the billing customer ID, not the organization ID.
- **Hosting:** `HostProviderName` names the cloud the customer selected (`AWS`, `GCP`), `Pinecone` for hosted inference, and is null for the support fee. `ServiceProviderName` and `InvoiceIssuerName` are `Pinecone`.
- **Currency:** USD only, in `BillingCurrency`.
- **Discounts and credits:** In the sample, `ContractedCost` is 20 percent below `ListCost` on discounted SKUs, and `EffectiveCost` and `BilledCost` equal `ContractedCost`. Separately, Pinecone documents prepaid credits ($8,000 to $25,000, applied at list price), committed-use contracts, and a monthly minimum usage commitment on Builder, Standard, and Enterprise plans, with any shortfall billed as a single invoice line. The export documentation does not describe how any of these appear in the FOCUS rows.
- **Operational limits:** Cost data lags usage by up to three days. Files are deleted two days after the export finishes, download links last one hour, and an organization may run one export at a time and five per hour. `InvoiceId` is provisional while a billing period is open.
- **Plan gating:** The FOCUS v1.4 archive is documented for Enterprise plans. Standard plans can download a usage CSV from the console, but the documentation does not describe that file as FOCUS.

### 1.2 How conformance is judged

FOCUS assigns every column a feature level: Mandatory (must be present and populated), Conditional (required when the provider's business model triggers the condition), Recommended, or Optional. Conformance is judged column by column against the FOCUS Requirements Model. A dataset is conformant when every Mandatory column is present and correctly typed, every applicable Conditional column is populated, and values honor FOCUS allowed-value sets and formats.

The bundled reference for this method is anchored to v1.2, so the v1.4 column set and presence rules were refreshed from the live FOCUS v1.4 specification on 2026-12-14. The v1.4 Cost and Usage dataset defines 65 columns: 21 Mandatory, 3 Recommended (`AvailabilityZone`, `ChargeFrequency`, `ServiceSubcategory`), and 41 Conditional. Spot checks against the live column pages confirmed `HostProviderName` (Mandatory, nullable for non-infrastructure services), `ChargeClass` (Mandatory, nullable), `InvoiceId` and `InvoiceDetailId` (Conditional on payable invoices), and `ServiceSubcategory` (Recommended). v1.4 removes `ProviderName` and `PublisherName`, which v1.2 required. FOCUS v1.5 was ratified on December 3, 2026; Pinecone's v1.4 export is one version behind the latest, not out of date.

### 1.3 Column-by-column status

Legend: Present; Present, deviation to fix; Missing: Mandatory; Missing: Recommended; Missing: Conditional; N/A: null valid.

| FOCUS Column | Level | In the source? | Status |
|---|---|---|---|
| AllocatedMethodDetails | C | No | N/A: null valid |
| AllocatedMethodId | C | No | N/A: null valid |
| AllocatedResourceId | C | No | N/A: null valid |
| AllocatedResourceName | C | No | N/A: null valid |
| AllocatedTags | C | No | N/A: null valid |
| AvailabilityZone | R | No | Missing: Recommended |
| BilledCost | M | `BilledCost` | Present |
| BillingAccountId | M | `BillingAccountId` (billing customer ID) | Present |
| BillingAccountName | M | `BillingAccountName` (organization name) | Present |
| BillingAccountType | C | `BillingAccountType` (`Organization`) | Present |
| BillingCurrency | M | `BillingCurrency` (USD) | Present |
| BillingPeriodEnd | M | `BillingPeriodEnd` | Present |
| BillingPeriodStart | M | `BillingPeriodStart` | Present |
| CapacityReservationId | C | No | N/A: null valid |
| CapacityReservationStatus | C | No | N/A: null valid |
| ChargeCategory | M | `ChargeCategory` (`Usage`, `Purchase`) | Present |
| ChargeClass | M | `ChargeClass` (null) | Present |
| ChargeDescription | M | `ChargeDescription` | Present |
| ChargeFrequency | R | `ChargeFrequency` (`Usage-Based`, `Recurring`) | Present |
| ChargePeriodEnd | M | `ChargePeriodEnd` | Present |
| ChargePeriodStart | M | `ChargePeriodStart` | Present |
| CommitmentDiscountCategory | C | No | N/A: null valid |
| CommitmentDiscountId | C | No | N/A: null valid |
| CommitmentDiscountName | C | No | N/A: null valid |
| CommitmentDiscountQuantity | C | No | N/A: null valid |
| CommitmentDiscountStatus | C | No | N/A: null valid |
| CommitmentDiscountType | C | No | N/A: null valid |
| CommitmentDiscountUnit | C | No | N/A: null valid |
| CommitmentProgramEligibilityDetails | C | No | Missing: Conditional |
| ConsumedQuantity | C | `ConsumedQuantity` | Present |
| ConsumedUnit | C | `ConsumedUnit` | Present |
| ContractApplied | C | No | Missing: Conditional |
| ContractedCost | M | `ContractedCost` | Present |
| ContractedUnitPrice | C | `ContractedUnitPrice` (back-calculated, varies per row) | Present, deviation to fix |
| EffectiveCost | M | `EffectiveCost` | Present |
| HostProviderName | M | `HostProviderName` (`AWS`, `GCP`, `Pinecone`) | Present |
| InvoiceDetailId | C | No | Missing: Conditional |
| InvoiceId | C | `InvoiceId` (provisional while period is open) | Present |
| InvoiceIssuerName | M | `InvoiceIssuerName` (`Pinecone`) | Present |
| ListCost | M | `ListCost` | Present |
| ListUnitPrice | C | `ListUnitPrice` (back-calculated, varies per row) | Present, deviation to fix |
| PricingCategory | C | `PricingCategory` (`Standard`) | Present |
| PricingCurrency | C | No | N/A: null valid |
| PricingCurrencyContractedUnitPrice | C | No | N/A: null valid |
| PricingCurrencyEffectiveCost | C | No | N/A: null valid |
| PricingCurrencyListUnitPrice | C | No | N/A: null valid |
| PricingQuantity | M | `PricingQuantity` | Present |
| PricingUnit | M | `PricingUnit` | Present |
| RegionId | C | `RegionId` (`us-east-1`) | Present |
| RegionName | C | `RegionName` | Present |
| ResourceId | C | `ResourceId` | Present |
| ResourceName | C | `ResourceName` (model name with null `ResourceId`) | Present, deviation to fix |
| ResourceType | C | `ResourceType` | Present |
| ServiceCategory | M | `ServiceCategory` (`Databases`, `AI and Machine Learning`, `Other`) | Present |
| ServiceName | M | `ServiceName` (`Database`, `Inference`, `Assistants`, `Support`) | Present |
| ServiceProviderName | M | `ServiceProviderName` (`Pinecone`) | Present |
| ServiceSubcategory | R | `ServiceSubcategory` (`NoSQL Databases`, `AI Platforms`, `Generative AI`, `Other (Other)`) | Present |
| SkuId | C | `SkuId` | Present |
| SkuMeter | C | `SkuMeter` | Present |
| SkuPriceDetails | C | No | Missing: Conditional |
| SkuPriceId | C | `SkuPriceId` | Present |
| SubAccountId | C | `SubAccountId` (project) | Present |
| SubAccountName | C | `SubAccountName` | Present |
| SubAccountType | C | `SubAccountType` (`Project`) | Present |
| Tags | C | `Tags` (index tags; project tags in `x_ProjectMetadata`) | Present, deviation to fix |

**Reading the tally:** Of 65 v1.4 Cost and Usage columns, 42 are Present (4 of them carrying a deviation), 0 Mandatory are missing, 1 Recommended is missing (`AvailabilityZone`), 4 Conditional are missing where Pinecone's model triggers them (`ContractApplied`, `CommitmentProgramEligibilityDetails`, `InvoiceDetailId`, `SkuPriceDetails`), and 18 Conditional columns are legitimately N/A (split cost allocation, capacity reservations, the commitment-discount family, and the pricing-currency columns, which collapse because Pinecone prices and bills only in USD).

### 1.4 What is solved, and what remains

**Solved (the substantive work):** Every Mandatory column is present, typed, and populated with plausible values, which most generators in this series have not achieved. The cost family is not a list-cost copy: `ContractedCost` reflects the negotiated discount, and the sample's arithmetic holds (`ListUnitPrice` x `PricingQuantity` = `ListCost`, and likewise for contracted). Allocation dimensions are complete: project as sub-account, index and other resources with IDs and types, region, SKU, and key-value tags. Values for `ChargeCategory`, `ChargeFrequency`, `ServiceCategory`, and `ServiceSubcategory` are valid members of the v1.4 allowed-value sets, and each subcategory sits under its correct parent category. The v1.4 participating-entity columns are used as intended: the customer-selected cloud appears in `HostProviderName`, and the support fee leaves it null, as the spec allows for services with no underlying infrastructure.

**No Mandatory gaps.** Nothing in the Mandatory set needs to be added.

**The substantive gap is commitment and credit representation:**

- **Prepaid credits:** Pinecone sells $8,000 to $25,000 prepaid credit packages, drawn down at list price. FOCUS expects the prepayment as a `Purchase` charge and the drawdown reflected in `BilledCost` and `EffectiveCost` on usage rows. The export documentation and sample show neither, so a customer with prepaid credits cannot tell from public material whether `BilledCost` on usage rows is what they are actually invoiced. Producing this correctly means reconciling the credit ledger back to usage lines, which is real data work, not plumbing.
- **Minimum usage commitment:** Builder, Standard, and Enterprise plans carry a monthly minimum, and a shortfall is billed as one invoice line. FOCUS requires charges for the unused portion of a commitment when it is not fully used. The export documentation does not say whether that shortfall line is emitted, or how it is categorized.
- **Committed-use contracts:** Pinecone advertises committed-use contracts with larger discounts for larger commitments. In v1.4 these are contract commitments, which trigger `ContractApplied` (linking each charge to the Contract Commitment dataset) and `CommitmentProgramEligibilityDetails`. Neither column is emitted.

**Conditional gaps that are plumbing:** `SkuPriceDetails` is required because Pinecone publishes price lists; it can carry block-size and tier properties per `SkuPriceId`. `InvoiceDetailId` is required because Pinecone issues payable invoices and already emits `InvoiceId`; it depends on Pinecone also producing the v1.4 Invoice Detail dataset.

### 1.5 Deviations to fix

- `ListUnitPrice` and `ContractedUnitPrice` (two deviations): The values are back-calculated from costs rounded to three decimals, not taken from the price list. In the sample, `SkuPriceId` `pr_Rd4Lp8wN3c` (serverless read units) shows a `ListUnitPrice` of 0.0000159999... on one row and 0.0000159960... on another, and `pr_Sv7Kd2mQx9` (serverless storage) shows 0.000450258... and 0.000445596.... FOCUS defines `ListUnitPrice` as the provider-published price for a single `PricingUnit`, so one `SkuPriceId` should carry one price. Emit the published rate and carry `ListCost` and `ContractedCost` at full precision rather than three decimals.
- `ResourceName`: Rows for embedding and reranking models put the model name (for example, `llama-text-embed-v2`) in `ResourceName` while `ResourceId` is null. The spec requires `ResourceName` to be null when `ResourceId` is null. Either give model usage a `ResourceId` or move the model name to `ChargeDescription` (already done) and a custom column.
- `Tags`: Index tags appear in `Tags`, but project tags appear in the custom `x_ProjectMetadata` column. The spec requires `Tags` to include all user-defined and provider-defined tags. With two user-defined tag schemes (project and index), keys from all but one scheme must also carry a documented prefix, so project tags should merge into `Tags` under a prefix such as `project/`.

Worth tightening, though not counted as deviations: `PricingUnit` reads `Units` for both read units and write units, which is valid but less descriptive than `Read Units` and `Write Units`; and `RegionId` is null on the sample's Assistant row hosted on GCP, which is correct only if that assistant is not operated in a distinct region.

**Already done right:** FOCUS column IDs used natively, `x_` prefixes on every extension, all 21 Mandatory columns present, distinct list and contracted cost, valid enums for charge and service classification, the v1.4 `ServiceProviderName` and `HostProviderName` split, `ChargeClass` present and null on normal charges, ISO 4217 currency, ISO 8601 UTC periods with inclusive start and exclusive end, tags as a JSON key-value object, and a machine-readable manifest.

---

## Part 2: The path forward

### 2.1 Which FOCUS version to target

Pinecone builds to v1.4 and should stay there while it closes the deviations above, then track v1.5 (ratified December 3, 2026). The certification badge has historically been anchored to v1.2. A v1.2 reading of this export would flag `ProviderName` and `PublisherName` as missing Mandatory columns, but both were removed in v1.4 in favor of `ServiceProviderName` and `HostProviderName`, which Pinecone emits. Adding the deprecated columns back would be a step backward; confirm with the certification program which version it will assess before choosing whether to emit them.

### 2.2 What certification requires

FOCUS conformance for data generators runs through the FinOps Foundation. Pinecone is already listed as a Supported data generator; the Conformant designation is earned by submitting a conformant dataset, public sample data, a native-to-FOCUS mapping, and a Conformance Gap Report (this analysis is its seed). Pinecone has already published sample data and an entity mapping, which covers two of the four deliverables in part. Membership is required for certification; contributing to the spec is open and free. Contact `member-cert@finops.org` for the RFI. Validate output with the open-source FOCUS Validator against the Requirements Model.

### 2.3 Phased roadmap

**Phase 0: Validate what exists.** Run a real Enterprise export through the FOCUS Validator against the v1.4 Requirements Model, and confirm how prepaid credits, minimum-usage shortfall, and marketplace-billed customers appear in the rows.

**Phase 1: Close the substantive cost gap.** Document and emit prepaid-credit purchases and drawdown, minimum-commitment shortfall charges, and their effect on `BilledCost` and `EffectiveCost`. Add `ContractApplied` and `CommitmentProgramEligibilityDetails` for committed-use contracts and prepaid credits, and publish the matching Contract Commitment dataset.

**Phase 2: Fix the deviations.** Emit the published unit price per `SkuPriceId` and full-precision costs, null `ResourceName` where `ResourceId` is null (or assign model usage a `ResourceId`), and merge project tags into `Tags` with a documented prefix.

**Phase 3: Round out Conditional columns.** Add `SkuPriceDetails` and `InvoiceDetailId` with the Invoice Detail dataset. Consider extending the FOCUS export to Standard-plan organizations and lengthening file retention beyond two days.

**Phase 4: Mature toward the latest version.** Track v1.5 and pursue the Conformant designation.

### 2.4 FOCUS Use Cases unlocked

- **Available today:** `Analyze service costs by subaccount`, `Analyze resource costs by SKU`, `Analyze service costs by region`, `Analyze costs by service name`, `Analyze tag coverage`, `Analyze cost by participating entities`, `Identify anomalous daily spending by subaccount`, `Identify anomalous daily spending by subaccount, region, and service`, `Compare billed cost per subaccount to budget`, `Calculate unit economics`, `Determine effective savings rate`, and `Discount effectiveness by service`, all supported by the present daily rows, dimensions, and list-versus-contracted cost family.
- **Unlocked by Phase 1:** `Join contract commitment details with usage charges`, `Identify unused commitments`, `Identify eligible uncovered spend by program type`, and a reliable `Cash vs. accrual comparison by billing period` and `Identify sources of billed cost` for customers on prepaid credits.
- **Unlocked by Phase 2:** trustworthy unit-rate tracking in `Get historical usage and rates to enable cost forecasting`, and complete tag-based allocation once project tags join `Tags`.
- **Out of scope for this model:** capacity-reservation use cases, commitment-discount use cases built on reserved-instance or savings-plan style instruments, multi-currency and virtual-currency use cases, and split cost allocation (`Analyze total cost by allocated resource`); Pinecone offers none of these mechanics.

---

## Part 3: Immediate next steps

1. Run a live Enterprise export through the FOCUS Validator and record the deviations it flags.
2. Document how prepaid credits, minimum-usage shortfall, and committed-use contracts appear in the export, and emit them as FOCUS charges.
3. Add `ContractApplied` and `CommitmentProgramEligibilityDetails`, with a Contract Commitment dataset.
4. Replace back-calculated unit prices with the published rate per `SkuPriceId`, and carry costs at full precision.
5. Null `ResourceName` where `ResourceId` is null, and merge project tags into `Tags`.
6. Add `SkuPriceDetails` and `InvoiceDetailId`, then engage `member-cert@finops.org` on the Conformant RFI when the dataset validates clean.

---

## Confidence summary

- **Data source (high):** Pinecone publishes the 45-column list, row ordering, entity mapping, and a sample CSV, so the per-column mapping rests on published schema and real sample rows rather than inference.
- **All Mandatory columns present (high):** Each of the 21 v1.4 Mandatory columns appears in both the documented column list and the sample header.
- **Unit-price, ResourceName, and Tags deviations (high for unit prices and ResourceName; medium for Tags):** The unit-price variance and the `ResourceName` with null `ResourceId` are visible in the sample. That `x_ProjectMetadata` holds project tags is inferred from the documentation's reference to "project and index tags" and the sample values; Pinecone does not define the column in prose.
- **Commitment and credit representation (medium):** Prepaid credits, minimum usage, and committed-use contracts are documented on Pinecone's pricing and cost pages. Their absence from the export documentation and sample is established; whether a live export already emits shortfall or credit rows is not, because the sample covers one day for one organization with no credits.
- **Commitment-discount family N/A (medium):** Classified N/A on the reading that Pinecone's committed-use contracts and prepaid credits are contract-level spend commitments, served by `ContractApplied`, not SKU-level commitment-discount instruments. Pinecone's public material does not describe the contract mechanics in enough detail to rule out the alternative.
- **Coverage (medium):** The FOCUS v1.4 format is documented for Enterprise exports; the Standard-plan console download is not described as FOCUS, and marketplace-billed customers' `InvoiceIssuerName` treatment is undocumented.
- **Feature levels (high):** The bundled reference is a v1.2 baseline, so the v1.4 Cost and Usage column set and presence rules were refreshed from the live FOCUS v1.4 specification on 2026-12-14, with column-level spot checks noted in section 1.2. FOCUS v1.5 (ratified December 3, 2026) postdates the export version and was not used for scoring.

---

## Sources

- Pinecone, "Download a usage report": https://docs.pinecone.io/admin/billing/download-usage-report
- Pinecone Admin API, "Create a cost usage export": https://docs.pinecone.io/reference/api/latest/admin/cost-usage-exports/create-a-cost-usage-export
- Pinecone sample export CSV: https://docs.pinecone.io/admin/billing/cost-usage-export-sample.csv
- Pinecone release notes, 2026: https://docs.pinecone.io/release-notes/2026
- Pinecone, "Understanding cost": https://docs.pinecone.io/guides/cost/understand-cost
- Pinecone pricing: https://www.pinecone.io/pricing/
- FOCUS provider directory: https://focus.finops.org/docs/implementation/get-started/get-started-with-focus-datasets/
- FOCUS Specification v1.4, Cost and Usage dataset: https://focus.finops.org/docs/specification/v1-4/datasets/cost-and-usage/
- FinOps Foundation, "Introducing FOCUS 1.5": https://www.finops.org/insights/introducing-focus-1-5/
- FOCUS Validator and Requirements Model: https://focus.finops.org/

---

Written by Beau Nelford, FOCUS Technical Community Architect, acting in a personal and community capacity. This is an unofficial community report based on public documentation. It is not a FOCUS or FinOps Foundation deliverable.

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Product names and marks belong to their owners.

The FinOps Open Cost and Usage Specification is published at https://focus.finops.org.

Found something wrong? Open an issue or pull request in this repository. Vendors and others are welcome to correct a report.
