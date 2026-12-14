---
title: "CoreWeave and FOCUS: Conformance Gap Analysis | Gap analyses | FOCUS community (unofficial)"
url: "https://beau-finopsorg.github.io/focus-gap-analyses/analyses/CoreWeave-FOCUS-Gap-Analysis.html"
source: "https://github.com/beau-finopsorg/focus-gap-analyses/blob/main/analyses/CoreWeave-FOCUS-Gap-Analysis.md"
---

# CoreWeave and FOCUS: Conformance Gap Analysis

*Analysis run: December 14, 2026*


> **About this report.** This is an unofficial community reading of public documentation on the "Analysis run" date above. It is not a certification result or an official project verdict, and it may be incomplete or out of date.
> Ratings use this scale: Aligned, Partially aligned, Not yet aligned (per public docs).
> It is not an official FOCUS, FinOps Foundation, or Linux Foundation publication.
> To correct it, open an issue or pull request in this repository with public evidence. See [DISCLAIMER.md](../DISCLAIMER.md).

**Provider:** CoreWeave
**Product in scope:** CoreWeave FOCUS Billing Export API (`GET https://api.coreweave.com/v1/billing/focus`), covering CoreWeave Kubernetes Service (CKS) usage
**Prepared:** 2026-12-14
**Source analyzed:** CoreWeave documentation, "FOCUS usage export API (Public Preview)" (row schema, data grain, query parameters, and scope statement)
**FOCUS baseline:** v1.0 (the version CoreWeave ships), with the distance to the v1.2 certification baseline assessed in Part 2
**Status:** CoreWeave is a Supported FOCUS data generator per the focus.finops.org directory (FOCUS v1.0, Public Preview). This analysis assesses the completeness of that v1.0 export. Supported is distinct from FinOps Certified FOCUS Conformant, which is earned after submitting a Conformance Gap Report.

---

## Executive summary

CoreWeave now ships a real FOCUS export, and it is a usage export, not a cost export. The FOCUS Billing Export API returns hourly CKS usage using FOCUS v1.0 column names, with CoreWeave-specific columns correctly prefixed `x_`, schema metadata in every response, and clean JSON and CSV output. Time grain is excellent: one row per hour, SKU, zone, and cluster, with valid `ChargeCategory`, `ChargeFrequency`, `ServiceCategory`, and `PricingCategory` values.

The gap is the one that matters most. CoreWeave's own documentation states that this preview returns "usage quantities only," and that cost fields "are planned for a later release on the same schema." As a result, five Mandatory columns are absent: `BilledCost`, `EffectiveCost`, `ListCost`, `ContractedCost`, and `BillingCurrency`. Four of them are substantive, because CoreWeave sells reservations, spot, and negotiated rates, so cost cannot be produced by copying a list price. Allocation is also thin: rows are aggregated across nodes, with no `ResourceId`, tags, or sub-account columns, and cluster identity is the finest allocation key.

This replaces the June 2026 report, which predated CoreWeave's export and rated a hypothetical mapping of CoreWeave billing data rather than a published FOCUS dataset.

**Stat strip:** 43 FOCUS columns (v1.0). 24 present (2 with a deviation). 4 of 5 Mandatory gaps are substantive (the four cost columns). 14 Conditional columns missing where the model applies.

**Recommendation:** Ship the planned cost columns (`BilledCost`, `EffectiveCost`, `ListCost`, `ContractedCost`) with `BillingCurrency`, and populate `PricingCategory` in the default view. Those changes close every Mandatory gap and turn a usage feed into a cost dataset. Then add resource-level rows, tags, and the commitment-discount columns for reservations, and move the schema to v1.2 before pursuing certification.

### Readiness (RAG)

| Dimension | Rating |
|---|---|
| Cost | Gap |
| Granularity | Strong |
| Allocation | Gap |
| Coverage | Partial |
| FOCUS shape | Partial |
| **Overall band** | **Partially aligned** |

---

## Part 1: The conformance gap

CoreWeave already emits FOCUS-named rows. This section covers what the export contains, how conformance is judged, and where each v1.0 column stands.

### 1.1 The data source

The FOCUS Billing Export API is a single paginated `GET` endpoint authenticated with an organization-scoped API token that holds the Billing Viewer role. FOCUS export must be enabled for the organization.

Characteristics relevant to FOCUS:

- **Scope:** CKS only in this preview (GPU and CPU instances, storage, and public IP addresses). Other CoreWeave products are not yet included.
- **Usage, not cost:** The documentation lists "Cost or dollar amounts" as excluded from the preview. Third-party tools that ingest the feed, such as Vantage, compute cost by multiplying usage by public list prices or customer-entered negotiated rates.
- **Time grain:** Hourly `[start, end)` charge periods in UTC. History begins 2025-12-31T22:00:00Z (the January 2026 invoice month). Each request covers at most 90 days.
- **Two mutually exclusive views:** `group_by=location` (the default) returns one row per hour, zone, cluster, and SKU, with `PricingCategory` and `x_CapacityPlan` null. `group_by=capacity_plan` returns one row per hour, SKU, and capacity plan (On-Demand, Reservation, Spot, Flex-Usage), with zone, region, and cluster null. Total `PricingQuantity` reconciles across the two.
- **Aggregation:** Usage is summed across all nodes and resources in a bucket. The API never emits per-node or per-resource rows.
- **Schema:** 29 columns: 25 FOCUS v1.0 columns and 4 extensions (`x_CapacityPlan`, `x_ClusterId`, `x_ClusterName`, `x_ProductFamily`). CSV headers use exact FOCUS column names, and inapplicable columns are left empty rather than dropped.
- **Constants:** `InvoiceIssuerName` is `CoreWeave, Inc.`; `ProviderName` and `PublisherName` are `CoreWeave`.
- **Excluded from the preview:** cost amounts, project-level attribution, resource tags, and per-resource rows. `ChargeClass`, `ChargeDescription`, and `ResourceType` are null in this release.

### 1.2 How conformance is judged

FOCUS assigns every column a feature level: Mandatory (must be present and populated), Conditional (required when the provider's business model triggers the condition), Recommended, or Optional. Conformance is judged column by column against the FOCUS Requirements Model. A dataset is conformant when every Mandatory column is present and correctly typed, every applicable Conditional column is populated, and values honor FOCUS allowed-value sets and formats.

Feature levels in this report come from the bundled v1.2 reference, adjusted to the 43-column v1.0 set, and were spot-checked live against the FOCUS v1.0 specification on 2026-12-14 (`BillingCurrency` and `ContractedCost` Mandatory, `ChargeDescription` Mandatory and nullable, `ChargeFrequency` Recommended, `ConsumedQuantity`, `PricingCategory`, and `ResourceId` Conditional). The live spec now lists v1.5 as the latest release; the certification badge remains anchored to v1.2.

### 1.3 Column-by-column status

Legend: Present; Present, deviation to fix; Missing: Mandatory; Missing: Recommended; Missing: Conditional; N/A: null valid.

| FOCUS Column | Level | In the source? | Status |
|---|---|---|---|
| AvailabilityZone | R | `AvailabilityZone` (location view) | Present |
| BilledCost | M | No | Missing: Mandatory |
| BillingAccountId | M | `BillingAccountId` (organization ID) | Present |
| BillingAccountName | M | `BillingAccountName` | Present |
| BillingCurrency | M | No | Missing: Mandatory |
| BillingPeriodEnd | M | `BillingPeriodEnd` | Present |
| BillingPeriodStart | M | `BillingPeriodStart` | Present |
| ChargeCategory | M | `ChargeCategory` (`Usage`) | Present |
| ChargeClass | M | `ChargeClass` (null) | Present |
| ChargeDescription | M | `ChargeDescription` (always null) | Present, deviation to fix |
| ChargeFrequency | R | `ChargeFrequency` (`Usage-Based`) | Present |
| ChargePeriodEnd | M | `ChargePeriodEnd` (hourly) | Present |
| ChargePeriodStart | M | `ChargePeriodStart` (hourly) | Present |
| CommitmentDiscountCategory | C | No | Missing: Conditional |
| CommitmentDiscountId | C | No | Missing: Conditional |
| CommitmentDiscountName | C | No | Missing: Conditional |
| CommitmentDiscountStatus | C | No | Missing: Conditional |
| CommitmentDiscountType | C | No | Missing: Conditional |
| ConsumedQuantity | C | `ConsumedQuantity` | Present |
| ConsumedUnit | C | `ConsumedUnit` | Present |
| ContractedCost | M | No | Missing: Mandatory |
| ContractedUnitPrice | C | No | Missing: Conditional |
| EffectiveCost | M | No | Missing: Mandatory |
| InvoiceIssuerName | M | `InvoiceIssuerName` (`CoreWeave, Inc.`) | Present |
| ListCost | M | No | Missing: Mandatory |
| ListUnitPrice | C | No | Missing: Conditional |
| PricingCategory | C | `PricingCategory` (null in the default location view) | Present, deviation to fix |
| PricingQuantity | M | `PricingQuantity` | Present |
| PricingUnit | M | `PricingUnit` (`GPU-Hours`, `vCPU-Hours`, `GiB-Hours`, `IP-Hours`, `Instance-Hours`) | Present |
| ProviderName | M | `ProviderName` (`CoreWeave`) | Present |
| PublisherName | M | `PublisherName` (`CoreWeave`) | Present |
| RegionId | C | `RegionId` (location view) | Present |
| RegionName | C | `RegionName` (location view) | Present |
| ResourceId | C | No (rows aggregated across resources) | Missing: Conditional |
| ResourceName | C | No | Missing: Conditional |
| ResourceType | C | `ResourceType` (null in this release) | Missing: Conditional |
| ServiceCategory | M | `ServiceCategory` (`Compute`, `Storage`) | Present |
| ServiceName | M | `ServiceName` (`GPU Compute`, `Object Storage`) | Present |
| SkuId | C | `SkuId` (`gd-8xh100ib-i128`) | Present |
| SkuPriceId | C | No | Missing: Conditional |
| SubAccountId | C | No (`x_ClusterId` only) | Missing: Conditional |
| SubAccountName | C | No (`x_ClusterName` only) | Missing: Conditional |
| Tags | C | No | Missing: Conditional |

**Reading the tally:** Of 43 v1.0 columns, 24 are Present (2 of them carrying a deviation), 5 Mandatory are missing, 14 Conditional are missing where CoreWeave's model triggers them (commitment discounts for reservations, unit prices, resource identity, SKU price identity, sub-accounts, and tags), 0 Recommended are missing, and 0 are N/A. `ResourceType` is emitted as an empty column and counts as missing because it carries no data.

### 1.4 What is solved, and what remains

**Solved:** The structural work is done well. Billing account, billing and charge periods, service identity, SKU, location, usage quantities, and units arrive with FOCUS column IDs and valid values. Hourly charge periods aligned to the invoice month are finer than most FOCUS exports. The fixed-literal Mandatory columns (`ProviderName`, `PublisherName`, `InvoiceIssuerName`, `ChargeClass`) are already present.

**The substantive gap is cost.** Four Mandatory cost columns are absent, and they are not a trivial copy of one another. CoreWeave prices the same SKU differently under On-Demand, Reservation, Spot, and Flex-Usage plans, and enterprise customers negotiate rates. That means `ListCost`, `ContractedCost`, `BilledCost`, and `EffectiveCost` diverge, and reservation fees must be amortized into `EffectiveCost`. Producing them requires rating each hourly row against the customer's actual plan and contract. CoreWeave has said these fields are planned on the same schema, which is the right design.

**The trivial Mandatory gap:** `BillingCurrency` is a single literal per account. It belongs in the same release as the cost columns, since it denominates them.

**Conditional gaps worth closing:**

- **Commitment discounts:** CoreWeave sells reservations and already labels them `Committed` in `PricingCategory`. The commitment-discount columns are required wherever a provider supports commitment-based discounts, so a reservation identifier, type, and used or unused status are needed.
- **Resource identity:** CKS bills provisioned nodes and volumes that carry identifiers, so `ResourceId`, `ResourceName`, and `ResourceType` apply. The current aggregation removes them.
- **Sub-accounts and tags:** The documentation lists project-level attribution and resource tags as excluded from the preview, which implies the constructs exist. Cluster identity through `x_ClusterId` is a useful stopgap but is not a FOCUS allocation column.
- **Unit prices:** `ListUnitPrice`, `ContractedUnitPrice`, and `SkuPriceId` arrive naturally once rows are rated.

### 1.5 Deviations to fix

- `PricingCategory`: Null in the default `location` view. In v1.0, `PricingCategory` must not be null on `Usage` rows when the provider supports more than one pricing category, which CoreWeave does. A row that carries both location and capacity plan would fix this and the next item together.
- **Split views:** Location (zone, region, cluster) and rate class (capacity plan) never appear on the same row. A consumer who needs regional cost by pricing model cannot join the two views, because they are pivots, not keyed subsets. Once cost columns arrive, the default view will have cost without pricing category, and the other will have cost without location. A single grain of hour, zone, cluster, SKU, and capacity plan would remove the trade-off.
- `ChargeDescription`: Always null. The column is Mandatory and nullable, but the spec says it should not be null. A short description built from the SKU and capacity plan would satisfy it.

**Already done right:** FOCUS column IDs used natively, `x_` prefixes on extensions, schema metadata (`FocusVersion`, column definitions) in every response, ISO 8601 hourly periods with inclusive start and exclusive end, valid enum values for `ChargeCategory`, `ChargeFrequency`, `ServiceCategory`, and `PricingCategory`, and a documented data-freshness timestamp (`data_as_of`).

---

## Part 2: The path forward

### 2.1 Which FOCUS version to target

CoreWeave ships v1.0. The certification badge is anchored to v1.2, and the latest ratified release is now v1.5.

The distance from v1.0 to v1.2 is modest for the Mandatory set: v1.2 has the same 21 Mandatory columns as v1.0, so the five Mandatory gaps above are the full Mandatory gap at v1.2 as well. v1.1 and v1.2 add 14 columns, and several apply to CoreWeave:

- `ServiceSubcategory` (Recommended): derivable from `x_ProductFamily` and the SKU.
- `SkuMeter` and `SkuPriceDetails` (Conditional): describe GPU, vCPU, and storage meters, which `x_ProductFamily` and the SKU naming already encode.
- `CommitmentDiscountQuantity` and `CommitmentDiscountUnit` (Conditional): apply if reservations are modeled as commitment discounts.
- `CapacityReservationId` and `CapacityReservationStatus` (Conditional): apply if reservations are modeled as reserved capacity. CoreWeave should decide which model fits its Reservation plan, or use both where a reservation both holds capacity and discounts the rate.
- `SubAccountType` (Conditional): follows from adding sub-accounts.
- `InvoiceId` (Recommended): useful for invoice reconciliation once cost is present.
- `BillingAccountType` (Conditional) and the four pricing-currency columns (Conditional): likely N/A if CoreWeave has one billing account type and prices and bills in the same currency.

Build the cost release directly to v1.2 rather than adding cost to v1.0 and migrating later. `ProviderName` and `PublisherName` are deprecated in v1.3 and removed in v1.4, so treat them as v1.2-scoped.

### 2.2 What certification requires

FOCUS conformance for data generators runs through the FinOps Foundation. CoreWeave is listed as a Supported data generator; the Conformant designation is earned by submitting a conformant dataset, public sample data, a native-to-FOCUS mapping, and a Conformance Gap Report (this analysis is its seed). Membership is required for certification; contributing to the spec is open and free. Contact `member-cert@finops.org` for the RFI. Validate output with the open-source FOCUS Validator against the Requirements Model. A usage-only dataset cannot pass, since the cost columns are Mandatory.

### 2.3 Phased roadmap

**Phase 0: Validate what exists.** Run a sample from both views through the FOCUS Validator at v1.0 to confirm types and surface deviations not visible in the documentation.

**Phase 1: Close the Mandatory gaps.** Add `BilledCost`, `EffectiveCost`, `ListCost`, `ContractedCost`, and `BillingCurrency`, rated per row against the customer's capacity plan and contract, with reservation fees amortized into `EffectiveCost`. This is the release CoreWeave has already announced as planned.

**Phase 2: Fix the deviations.** Merge the two views into one grain that carries location and capacity plan, so `PricingCategory` is never null on usage rows. Populate `ChargeDescription`.

**Phase 3: Round out Conditional columns.** Emit per-resource rows with `ResourceId`, `ResourceName`, and `ResourceType`. Add the commitment-discount columns for reservations, `ListUnitPrice`, `ContractedUnitPrice`, `SkuPriceId`, sub-accounts for projects, and `Tags` from Kubernetes labels or resource tags. Emit `Purchase` rows for reservation fees and `Credit` and `Tax` rows where they exist. Extend coverage beyond CKS.

**Phase 4: Move to v1.2 and certify.** Add the v1.1 and v1.2 columns listed in 2.1, exit public preview, and pursue the Conformant designation. Track v1.3 through v1.5 afterward and drop `Provider` and `Publisher` when moving past v1.2.

### 2.4 FOCUS Use Cases unlocked

- **Available today (usage only):** hourly usage trending by SKU, service, zone, region, and cluster, and rate-class mix from the capacity-plan view. No FOCUS cost use case is fully supported yet, because each relies on a cost column.
- **Unlocked by Phase 1:** `Analyze costs by service name`, `Analyze service costs by region`, `Analyze costs by availability zone for a subaccount` (at the zone level, without the sub-account), `Report costs by service category`, `Update budgets with billed costs`, and `Verify accuracy of provider invoices`.
- **Unlocked by Phase 3:** `Analyze resource costs by SKU` and `Analyze costs of components of a resource` once per-resource rows exist; `Analyze service costs by subaccount` and `Compare billed cost per subaccount to budget` once sub-accounts exist; `Analyze tag coverage` once tags exist; `Identify unused commitments`, `Report commitment discount purchases`, and `Determine effective savings rate` once reservations carry commitment-discount columns and `Purchase` rows.
- **Out of scope for this export:** `Analyze marketplace vendors costs`, since no marketplace or third-party charges appear in the CKS usage export.

---

## Part 3: Immediate next steps

1. Run a sample from each view through the FOCUS Validator at v1.0 and record what it flags.
2. Ship the planned cost columns and `BillingCurrency`, rated per row against the actual capacity plan and contract.
3. Merge the location and capacity-plan views into one grain, and populate `ChargeDescription`.
4. Decide how reservations map to FOCUS (commitment discount, capacity reservation, or both) and emit the matching columns.
5. Add per-resource rows, sub-accounts, and tags, then extend coverage beyond CKS.
6. Target v1.2 for the cost release and engage `member-cert@finops.org` once the dataset validates clean.

---

## Confidence summary

- **Data source (high):** CoreWeave's documentation publishes the full 29-column row schema, both views, and an explicit scope statement, so the mapping rests on published schema rather than inference.
- **Cost columns and BillingCurrency absent (high):** The documentation states the preview returns usage quantities only, and neither the row schema nor the page mentions `BillingCurrency` or any cost column.
- **Cost gap is substantive (high):** Multiple capacity plans and negotiated rates are documented; reservation amortization details are not public, so the exact `EffectiveCost` method is unknown.
- **Conditional classifications (moderate):** Sub-accounts and tags are classified as applicable because the documentation lists project-level attribution and resource tags as excluded from the preview. Whether CoreWeave models reservations as commitment discounts, capacity reservations, or both is not documented.
- **PricingCategory deviation (high):** The documentation states it is null in the default view, and the v1.0 text requires it on usage rows when a provider has more than one pricing category.
- **v1.2 applicability of the pricing-currency and BillingAccountType columns (moderate):** Classified as likely N/A on the basis of CoreWeave's US-dollar public pricing; the export does not document billing currency or account types, so this is not confirmed.
- **Feature levels (high):** Taken from the bundled reference adjusted to v1.0 and spot-checked live against the FOCUS v1.0 specification on 2026-12-14. The bundled table predates v1.5; no v1.0 or v1.2 levels relied on here changed.
- **Not run:** No live sample was available, so no Validator run was performed.

---

## Sources

- CoreWeave, "FOCUS usage export API (Public Preview)": https://docs.coreweave.com/billing/focus-export-api
- FOCUS, "Get started with FOCUS datasets" (provider directory): https://focus.finops.org/docs/implementation/get-started/get-started-with-focus-datasets/
- Vantage, "Vantage Launches Support for CoreWeave Costs in Public Preview": https://www.vantage.sh/blog/coreweave-cost-management
- FOCUS Specification v1.0: https://focus.finops.org/docs/specification/v1-0/
- FOCUS Specification v1.2: https://focus.finops.org/focus-specification/v1-2/
- FinOps Certified FOCUS v1.2 Conformant: https://www.finops.org/certification-for-organizations/finops-certified-focus-conformant/
- FOCUS Validator and Requirements Model: https://focus.finops.org/

---

Written by Beau Nelford, FOCUS Technical Community Architect, acting in a personal and community capacity. This is an unofficial community report based on public documentation. It is not a FOCUS or FinOps Foundation deliverable.

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Product names and marks belong to their owners.

The FinOps Open Cost and Usage Specification is published at https://focus.finops.org.

Found something wrong? Open an issue or pull request in this repository. Vendors and others are welcome to correct a report.
