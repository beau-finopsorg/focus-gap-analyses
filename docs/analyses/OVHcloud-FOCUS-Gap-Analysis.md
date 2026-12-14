---
title: "OVHcloud and FOCUS: Conformance Gap Analysis | Gap analyses | FOCUS community (unofficial)"
url: "https://beau-finopsorg.github.io/focus-gap-analyses/analyses/OVHcloud-FOCUS-Gap-Analysis.html"
source: "https://github.com/beau-finopsorg/focus-gap-analyses/blob/main/analyses/OVHcloud-FOCUS-Gap-Analysis.md"
---

# OVHcloud and FOCUS: Conformance Gap Analysis

*Analysis run: December 14, 2026*


> **About this report.** This is an unofficial community reading of public documentation on the "Analysis run" date above. It is not a certification result or an official project verdict, and it may be incomplete or out of date.
> Ratings use this scale: Aligned, Partially aligned, Not yet aligned (per public docs).
> It is not an official FOCUS, FinOps Foundation, or Linux Foundation publication.
> To correct it, open an issue or pull request in this repository with public evidence. See [DISCLAIMER.md](../DISCLAIMER.md).

**Provider:** OVHcloud
**Product in scope:** Cost Center FOCUS export ("Export FOCUS"), configured through the OVHcloud API (`/finops/bucketExport`) or the OVHcloud Console, delivering FOCUS 1.3 CSV files to a customer-owned S3-compatible bucket
**Prepared:** 2026-12-14
**Source analyzed:** OVHcloud documentation, "Exporting billing data to a bucket" (last updated 2026-11-17); OVHcloud Labs Cost Center and FinOps FOCUS pages; OVHcloud Data Platform tutorial "FinOps use case with FOCUS and Superset"; OVHcloud public roadmap issues for Cost Center
**FOCUS baseline:** v1.3 (the version OVHcloud ships), with v1.2 noted as the current certification baseline
**Status:** OVHcloud is a Supported FOCUS data generator per the focus.finops.org provider directory (FOCUS v1.3, Generally Available). This analysis assesses the completeness of that v1.3 export. Supported is distinct from FinOps Certified FOCUS Conformant, which is earned after submitting a Conformance Gap Report; the directory records no gap report or certificate for OVHcloud.

---

## Executive summary

OVHcloud has replaced the approach described in the previous version of this report. The earlier report covered a best-effort FOCUS 1.0 extractor from OVHcloud Labs plus a native-API mapping. OVHcloud now ships a managed FOCUS 1.3 export under its new Cost Center: a declarative API resource that pushes a CSV of billing data, converted to FOCUS 1.3, to any S3-compatible bucket the customer owns, daily at a chosen UTC hour or every hour. The export is free; the customer pays only for bucket storage. The old extractor at finops.labs.ovh.net is being retired as Cost Center opens.

The strongest finding is structural: OVHcloud emits FOCUS 1.3 natively, with a clean delivery mechanism. The weakest is documentation. OVHcloud's guide says it covers the bucket configuration only and defers column meaning to the FOCUS specification. There is no published field list, data dictionary, sample file, or custom-column list. Column-level status below therefore rests on OVHcloud's stated FOCUS 1.3 conformance, corroborated for a handful of columns by OVHcloud's own Superset tutorial, and on limits OVHcloud itself publishes.

Those published limits are the real gaps. OVHcloud states that limitations remain on product categorization and on VMware compute, that custom and contractual deals are not yet reflected correctly, that the service is unavailable in the US, that eligibility requires at least one Public Cloud project, and that each file covers the current month to date only, with no history backfill. OVHcloud's Labs page and API reference also still label Cost Center as beta, while the focus.finops.org directory lists it as Generally Available.

**Stat strip:** 65 FOCUS v1.3 Cost and Usage columns. 29 present per OVHcloud's stated v1.3 conformance (3 with a deviation to fix), including all 23 Mandatory. 0 of 23 Mandatory columns missing; 2 Mandatory columns carry a deviation OVHcloud has acknowledged. 26 applicable Conditional or Recommended columns are undocumented. 10 are N/A.

**Recommendation:** Treat OVHcloud as a FOCUS 1.3 data generator with sound delivery and thin public documentation. Publish the column list and a sample file, close the acknowledged categorization and contractual-pricing gaps, and confirm how Savings Plans surface in the commitment-discount columns before pursuing the Conformant designation.

### Readiness (RAG)

| Dimension | Rating |
|---|---|
| Cost | Partial |
| Granularity | Partial |
| Allocation | Partial |
| Coverage | Partial |
| FOCUS shape | Strong |
| **Overall band** | **Partially aligned** |

---

## Part 1: The conformance gap

OVHcloud already emits a FOCUS-shaped dataset. This section walks what it exposes, how conformance is judged, and where the export sits column by column.

### 1.1 The data source

The export is a declarative resource under the OVHcloud v2 API. A customer sends `POST /finops/bucketExport` with a `targetSpec` (bucket credentials, endpoint host, region, path prefix, `exportHour`, `period`, `filePolicy`). OVHcloud validates the configuration by connecting to the bucket, moves the resource to `READY` or `ERROR`, and then runs the export on schedule. Updates use `PUT`; deletion stops the export but leaves written files in place. The same feature appears in the OVHcloud Console under Cost Center > Export FOCUS.

Characteristics relevant to FOCUS:

- **Format and version:** CSV, described by OVHcloud as following "the FOCUS 1.3 CSV standard."
- **Refresh cadence:** `DAILY` (default, at `exportHour` UTC) or `HOURLY`. The cadence controls how often data refreshes, not the charge-period grain of the rows, which is not documented.
- **Window:** every run covers the current calendar month from the 1st to the moment of the run. The file grows through the month.
- **File layout:** `<nichandle>/<YYYY>/<MM>/<DD>/focus.csv` (daily, `CREATE`), an hourly sub-folder variant, or a single monthly file overwritten in place (`REPLACE`). The NIC handle, OVHcloud's account identifier, keys the path.
- **History:** no backfill is documented. OVHcloud's roadmap carries an open item, "Longer FOCUS export history," to extend depth.
- **Eligibility and coverage:** customers with at least one Public Cloud project; all regions and OVHcloud universes except the US; "some limitations remain on VMware compute services and on product categorisation." A separate open roadmap item, "Cost Explorer for all OVHcloud products," targets Public Cloud, Hosted Private Cloud, Bare Metal, and Web in both Cost Explorer and the FOCUS export, which indicates coverage beyond Public Cloud is still being completed.
- **Pricing models:** OVHcloud sells Public Cloud Savings Plans, a commitment-discount mechanic. An open roadmap item, "Cost visibility for custom and contractual deals," states that custom discounts and manual billing can be "missing or misleading" in FinOps views today.
- **Column evidence:** OVHcloud's Data Platform tutorial builds dashboards on OVHcloud FOCUS data using `BilledCost`, `BillingPeriodStart`, `BillingAccountName`, `SubAccountName`, `RegionName`, `ResourceId`, `ServiceCategory`, and `ServiceSubcategory`. That tutorial uses the legacy extractor, so it corroborates OVHcloud's mapping choices rather than the new export's schema.

### 1.2 How conformance is judged

FOCUS assigns every column a feature level: Mandatory (must be present and populated), Conditional (required when the provider's business model triggers the condition), Recommended, or Optional. Conformance is judged column by column against the FOCUS Requirements Model. A dataset is conformant when every Mandatory column is present and correctly typed, every applicable Conditional column is populated, and values honor FOCUS allowed-value sets and formats.

Feature levels in this report come from the live FOCUS v1.3 Cost and Usage dataset table, retrieved on 2026-12-14, and match the bundled v1.2 reference for every column the two versions share. Spot checks: `ContractApplied` is Conditional, `HostProviderName` is Mandatory, and `ProviderName` and `PublisherName` remain Mandatory but deprecated in v1.3. The bundled reference was stale on one point: the live specification now lists v1.5 as the newest release, after v1.4. The certification program still certifies against v1.2.

v1.3 has 65 Cost and Usage columns: 23 Mandatory, 37 Conditional, and 5 Recommended. It adds eight columns to v1.2's 57 (the five split-cost-allocation columns, `ContractApplied`, `HostProviderName`, and `ServiceProviderName`) and introduces a separate Contract Commitment dataset, required only when a provider supports contract commitments.

### 1.3 Column-by-column status

Legend: Present; Present (confirm in sample); Present, deviation to fix; Undocumented: Conditional or Recommended; Missing: Mandatory; Missing: Conditional; N/A: null valid.

"Present (confirm in sample)" marks a column that OVHcloud's stated FOCUS 1.3 conformance implies, but that no public field list confirms. "Undocumented" marks an applicable Conditional or Recommended column whose presence cannot be judged from public material.

| FOCUS Column | Level | In the source? | Status |
|---|---|---|---|
| AllocatedMethodDetails | R | No split cost allocation documented | N/A: null valid |
| AllocatedMethodId | C | No split cost allocation documented | N/A: null valid |
| AllocatedResourceId | C | No split cost allocation documented | N/A: null valid |
| AllocatedResourceName | C | No split cost allocation documented | N/A: null valid |
| AllocatedTags | C | No split cost allocation documented | N/A: null valid |
| AvailabilityZone | R | Not documented (3-AZ regions exist) | Undocumented: Recommended |
| BilledCost | M | Implied; used in OVHcloud tutorial | Present (confirm in sample) |
| BillingAccountId | M | Implied (NIC handle keys the file path) | Present (confirm in sample) |
| BillingAccountName | M | Implied; used in OVHcloud tutorial | Present (confirm in sample) |
| BillingAccountType | C | Not documented | Undocumented: Conditional |
| BillingCurrency | M | Implied | Present (confirm in sample) |
| BillingPeriodEnd | M | Implied | Present (confirm in sample) |
| BillingPeriodStart | M | Implied; used in OVHcloud tutorial | Present (confirm in sample) |
| CapacityReservationId | C | No capacity-reservation construct | N/A: null valid |
| CapacityReservationStatus | C | No capacity-reservation construct | N/A: null valid |
| ChargeCategory | M | Implied | Present (confirm in sample) |
| ChargeClass | M | Implied (month-to-date window limits corrections) | Present (confirm in sample) |
| ChargeDescription | M | Implied | Present (confirm in sample) |
| ChargeFrequency | R | Not documented | Undocumented: Recommended |
| ChargePeriodEnd | M | Implied | Present (confirm in sample) |
| ChargePeriodStart | M | Implied | Present (confirm in sample) |
| CommitmentDiscountCategory | C | Not documented (Savings Plans exist) | Undocumented: Conditional |
| CommitmentDiscountId | C | Not documented (Savings Plans exist) | Undocumented: Conditional |
| CommitmentDiscountName | C | Not documented (Savings Plans exist) | Undocumented: Conditional |
| CommitmentDiscountQuantity | C | Not documented (Savings Plans exist) | Undocumented: Conditional |
| CommitmentDiscountStatus | C | Not documented (Savings Plans exist) | Undocumented: Conditional |
| CommitmentDiscountType | C | Not documented (Savings Plans exist) | Undocumented: Conditional |
| CommitmentDiscountUnit | C | Not documented (Savings Plans exist) | Undocumented: Conditional |
| ConsumedQuantity | C | Not documented | Undocumented: Conditional |
| ConsumedUnit | C | Not documented | Undocumented: Conditional |
| ContractApplied | C | Not documented; applicability unclear | Undocumented: Conditional |
| ContractedCost | M | Implied (custom and contractual deals not yet reflected) | Present, deviation to fix |
| ContractedUnitPrice | C | Not documented | Undocumented: Conditional |
| EffectiveCost | M | Implied | Present (confirm in sample) |
| HostProviderName | M | Implied (v1.3 Mandatory) | Present (confirm in sample) |
| InvoiceId | R | Not documented (window includes uninvoiced charges) | Undocumented: Recommended |
| InvoiceIssuerName | M | Implied | Present (confirm in sample) |
| ListCost | M | Implied | Present (confirm in sample) |
| ListUnitPrice | C | Not documented | Undocumented: Conditional |
| PricingCategory | C | Not documented | Undocumented: Conditional |
| PricingCurrency | C | Not documented | Undocumented: Conditional |
| PricingCurrencyContractedUnitPrice | C | Pricing and billing currency coincide | N/A: null valid |
| PricingCurrencyEffectiveCost | C | Pricing and billing currency coincide | N/A: null valid |
| PricingCurrencyListUnitPrice | C | Pricing and billing currency coincide | N/A: null valid |
| PricingQuantity | M | Implied | Present (confirm in sample) |
| PricingUnit | M | Implied | Present (confirm in sample) |
| ProviderName | M | Implied (deprecated in v1.3) | Present (confirm in sample) |
| PublisherName | M | Implied (deprecated in v1.3) | Present (confirm in sample) |
| RegionId | C | Implied; region is native | Present (confirm in sample) |
| RegionName | C | Used in OVHcloud tutorial | Present (confirm in sample) |
| ResourceId | C | Used in OVHcloud tutorial | Present (confirm in sample) |
| ResourceName | C | Not documented | Undocumented: Conditional |
| ResourceType | C | Not documented | Undocumented: Conditional |
| ServiceCategory | M | Used in OVHcloud tutorial (categorization limits acknowledged) | Present, deviation to fix |
| ServiceName | M | Implied | Present (confirm in sample) |
| ServiceProviderName | M | Implied (v1.3 Mandatory) | Present (confirm in sample) |
| ServiceSubcategory | R | Used in OVHcloud tutorial (categorization limits acknowledged) | Present, deviation to fix |
| SkuId | C | Not documented | Undocumented: Conditional |
| SkuMeter | C | Not documented | Undocumented: Conditional |
| SkuPriceDetails | C | Not documented | Undocumented: Conditional |
| SkuPriceId | C | Not documented | Undocumented: Conditional |
| SubAccountId | C | Implied (Public Cloud project) | Present (confirm in sample) |
| SubAccountName | C | Used in OVHcloud tutorial | Present (confirm in sample) |
| SubAccountType | C | Not documented | Undocumented: Conditional |
| Tags | C | Not documented (IAM resource tags exist) | Undocumented: Conditional |

**Reading the tally:** Of 65 v1.3 columns, 29 are present on the strength of OVHcloud's stated conformance (26 to confirm in a sample, 3 carrying a deviation), covering all 23 Mandatory columns. 26 Conditional or Recommended columns apply to OVHcloud's model but are undocumented. 10 are N/A: the split-cost-allocation family (OVHcloud documents no shared-cost splitting), capacity reservations (no such construct), and the three pricing-currency columns (OVHcloud prices and bills in the same subsidiary currency). Against the v1.2 certification baseline, the same reading applies to the 57 shared columns; the eight v1.3 additions fall away.

### 1.4 What is solved, and what remains

**Solved:** OVHcloud has done the hardest organizational step. It ships a managed, automated, FOCUS-native export at v1.3, with self-service configuration, permission validation, clear error states, and flexible file policies. FOCUS column IDs are the output, so no native-to-FOCUS transform is needed on the customer side. This supersedes the previous report's recommendation to build a join of the hourly usage and monthly invoice APIs.

**No Mandatory column is known to be missing.** That conclusion depends on OVHcloud's claim, not on a published schema, which is why every Mandatory column carries a confirm-in-sample or deviation status.

**Substantive gaps, all acknowledged by OVHcloud:**

- **Contractual pricing:** OVHcloud's roadmap states that custom discounts, non-standard catalog deals, and manual or contractual billing are not yet reflected correctly. For affected customers, `ContractedCost` and `EffectiveCost` cannot be trusted to carry negotiated rates, which is the core of FOCUS cost semantics.
- **Product categorization:** OVHcloud states that limitations remain on product categorization and plans to replace "opaque billing-system category names" in both Cost Explorer and the FOCUS export. `ServiceCategory` must use the FOCUS allowed-value set, so this is a conformance risk on a Mandatory column, not only a usability issue.
- **Coverage:** VMware compute has known limitations, US accounts are excluded, and all-product coverage (Hosted Private Cloud, Bare Metal, Web) remains a roadmap item.

**Gaps of evidence, not necessarily of data:** The commitment-discount family is the most important undocumented set. OVHcloud sells Savings Plans, so all seven `CommitmentDiscount*` columns must be populated on affected rows, and `EffectiveCost` must amortize the commitment. Nothing public shows whether the export does this. `Tags`, SKU columns, consumed quantity and unit, and `ResourceName`/`ResourceType` are similarly undocumented.

### 1.5 Deviations to fix

- `ContractedCost` (and by extension `ContractedUnitPrice` and `EffectiveCost`): Reflect negotiated and contractual pricing, or state clearly which billing types are excluded, as OVHcloud's own roadmap item proposes.
- `ServiceCategory`: Confirm every emitted value belongs to the FOCUS v1.3 allowed-value set, and map OVHcloud product families onto it consistently.
- `ServiceSubcategory`: Replace billing-system category names with FOCUS-defined subcategories aligned to the parent `ServiceCategory`.
- Window and history: Each file covers the current month to date. Charges or corrections that post after a month closes need a defined path into the dataset, either by re-exporting the closed month or by emitting `ChargeClass` `Correction` rows in a later period. Neither is documented.
- Documentation: Publish the populated column list, any `x_` custom columns, and a sample file. FOCUS requires custom columns to be documented by the data generator.

**Already done right:** native FOCUS 1.3 output, CSV delivery to any S3-compatible bucket over HTTPS, hourly or daily refresh, account-keyed file paths, idempotent monthly-file option, and a free export with no portal download step.

---

## Part 2: The path forward

### 2.1 Which FOCUS version to target

OVHcloud ships v1.3, which is a sound build baseline: it already includes `HostProviderName` and `ServiceProviderName`, the replacements for the deprecated `ProviderName` and `PublisherName`. Certification remains anchored to v1.2, and a v1.3 dataset carries every v1.2 column, so the same export can be validated against v1.2 requirements. OVHcloud's roadmap has an open item, "FOCUS export version upgrade," for v1.4 or v1.5. Moving to v1.4 removes `ProviderName` and `PublisherName` and adds Invoice Detail and billing-period datasets that would also address the month-close reconciliation gap.

### 2.2 What certification requires

FOCUS conformance for data generators runs through the FinOps Foundation. OVHcloud is already listed as a Supported data generator; the Conformant designation, currently for v1.2, is earned by submitting a conformant dataset, public sample data, a native-to-FOCUS mapping, and a Conformance Gap Report (this analysis is its seed). Membership is required for certification; contributing to the spec is open and free. Contact `member-cert@finops.org` for the RFI. Validate output with the open-source FOCUS Validator against the Requirements Model.

### 2.3 Phased roadmap

**Phase 0: Validate and publish.** Run real exports, including an account with a Savings Plan and an account with a contractual deal, through the FOCUS Validator. Publish the column list, custom columns, and a sample file.

**Phase 1: Close the Mandatory deviations.** Fix `ServiceCategory` values and reflect contractual pricing in `ContractedCost` and `EffectiveCost`, or document the excluded billing types.

**Phase 2: Confirm commitment and allocation columns.** Populate the `CommitmentDiscount*` family for Savings Plans with amortized `EffectiveCost`, emit `Tags` from IAM resource tags, and add `ConsumedQuantity`/`ConsumedUnit`, `ResourceName`/`ResourceType`, and the SKU columns.

**Phase 3: Extend coverage and history.** Complete Hosted Private Cloud, Bare Metal, Web, and VMware compute coverage; open the US; add history backfill; define month-close correction handling.

**Phase 4: Mature and certify.** Move to v1.4 or later per the open roadmap item and pursue the Conformant designation.

### 2.4 FOCUS Use Cases unlocked

- **Available today, subject to a sample check:** spend by service, region, and Public Cloud project (sub-account); resource-level cost visibility; billed-cost trending within the month; and loading FOCUS data into third-party FinOps tools or a customer data lake without a transform.
- **Unlocked by Phase 1:** reliable effective-cost and savings reporting for customers with negotiated pricing, and category-level reporting that compares cleanly with other providers.
- **Unlocked by Phase 2:** Savings Plan coverage and utilization analysis, tag-based allocation, and unit-cost analysis.
- **Unlocked by Phase 3:** multi-month trending and budgeting from the export alone, and corrections reporting for previously invoiced periods.
- **Out of scope for this model:** capacity-reservation use cases (no reservation construct) and split-cost-allocation use cases (no documented shared-cost splitting).

---

## Part 3: Immediate next steps

1. Run a current export through the FOCUS Validator and record the populated columns and any deviations.
2. Publish the column list, `x_` custom columns, and a sample file alongside the bucket-export guide.
3. Confirm how Savings Plans appear in the `CommitmentDiscount*` columns and in `EffectiveCost`.
4. Align `ServiceCategory` and `ServiceSubcategory` with the FOCUS allowed values.
5. Reflect contractual pricing in the cost columns, or document which billing types the export excludes.
6. Reconcile release status: the directory lists the export as Generally Available, while OVHcloud labels Cost Center as beta.
7. Engage `member-cert@finops.org` on the Conformant RFI when the dataset validates clean.

---

## Confidence summary

- **Export exists, ships FOCUS 1.3 CSV, and delivers to customer buckets (high):** Stated directly in OVHcloud's documentation, Labs page, and API reference, and consistent with the focus.finops.org directory entry.
- **Delivery mechanics, refresh cadence, month-to-date window, and file layout (high):** Documented field by field in the bucket-export guide.
- **Acknowledged limits on categorization, VMware compute, contractual deals, US availability, all-product coverage, and history (high):** Stated by OVHcloud on its Labs page and in open roadmap items.
- **All 23 Mandatory columns present (moderate):** Inferred from OVHcloud's stated FOCUS 1.3 conformance and the Supported listing; no public field list or sample confirms it. Eight columns are corroborated by OVHcloud's Superset tutorial, which used the legacy extractor.
- **Status of the 26 undocumented Conditional and Recommended columns (low):** Not judgeable from public material; a sample export or Validator run would settle each.
- **N/A classifications (moderate):** Capacity reservations do not exist in OVHcloud's model. Split cost allocation and differing pricing currency are not documented, but a sample could show otherwise.
- **Release status (moderate):** The directory says Generally Available; OVHcloud's Labs page, API reference, and roadmap still say beta. This report takes the directory listing for the Status line and records the discrepancy.
- **Feature levels (high):** Taken from the live FOCUS v1.3 Cost and Usage dataset table on 2026-12-14, spot-checked at column level, and consistent with the bundled v1.2 reference. The bundled reference was refreshed for the appearance of v1.5.

---

## Sources

- OVHcloud, "Exporting billing data to a bucket": https://docs.ovhcloud.com/en/guides/manage-and-operate/cost-center/export-billing-data-to-bucket
- OVHcloud Labs, Cost Center: https://labs.ovhcloud.com/en/cost-center/
- OVHcloud Labs, FinOps FOCUS (superseded by Cost Center): https://labs.ovhcloud.com/en/finops-focus/
- OVHcloud API reference, Cost Center: https://developers.eu.ovhcloud.com/reference/manage-operate/cost-center
- OVHcloud, "FinOps use case with FOCUS and Superset": https://docs.ovhcloud.com/en/guides/public-cloud/data-platform/tutorials-finops-focus-superset
- OVHcloud roadmap, "Export FOCUS to S3 bucket (beta)": https://github.com/ovh/management-security-operations-roadmap/issues/185
- OVHcloud roadmap, "Cost Explorer for all OVHcloud products": https://github.com/ovh/management-security-operations-roadmap/issues/211
- OVHcloud roadmap, "Clearer product categories in Cost Explorer and FOCUS": https://github.com/ovh/management-security-operations-roadmap/issues/215
- OVHcloud roadmap, "Cost Center in US": https://github.com/ovh/management-security-operations-roadmap/issues/216
- OVHcloud roadmap, "Cost visibility for custom and contractual deals": https://github.com/ovh/management-security-operations-roadmap/issues/217
- OVHcloud roadmap, "FOCUS export version upgrade": https://github.com/ovh/management-security-operations-roadmap/issues/220
- OVHcloud roadmap, "Longer FOCUS export history": https://github.com/ovh/management-security-operations-roadmap/issues/221
- OVHcloud roadmap, "Savings plan for 3AZ deployment": https://github.com/ovh/public-cloud-roadmap/issues/677
- FOCUS provider directory: https://focus.finops.org/docs/implementation/get-started/get-started-with-focus-datasets/
- FOCUS Specification v1.3, Cost and Usage dataset: https://focus.finops.org/docs/specification/v1-3/datasets/cost-and-usage/
- FOCUS Specification v1.2: https://focus.finops.org/focus-specification/v1-2/
- FinOps Certified FOCUS Conformant: https://www.finops.org/certification-for-organizations/finops-certified-focus-conformant/

---

Written by Beau Nelford, FOCUS Technical Community Architect, acting in a personal and community capacity. This is an unofficial community report based on public documentation. It is not a FOCUS or FinOps Foundation deliverable.

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Product names and marks belong to their owners.

The FinOps Open Cost and Usage Specification is published at https://focus.finops.org.

Found something wrong? Open an issue or pull request in this repository. Vendors and others are welcome to correct a report.
