---
title: "Magalu Cloud and FOCUS: Conformance Gap Analysis | Gap analyses | FOCUS community (unofficial)"
url: "https://beau-finopsorg.github.io/focus-gap-analyses/analyses/magalu-FOCUS-Gap-Analysis.html"
source: "https://github.com/beau-finopsorg/focus-gap-analyses/blob/main/analyses/magalu-FOCUS-Gap-Analysis.md"
---

# Magalu Cloud and FOCUS: Conformance Gap Analysis

*Analysis run: December 14, 2026*


> **About this report.** This is an unofficial community reading of public documentation on the "Analysis run" date above. It is not a certification result or an official project verdict, and it may be incomplete or out of date.
> Ratings use this scale: Aligned, Partially aligned, Not yet aligned (per public docs).
> It is not an official FOCUS, FinOps Foundation, or Linux Foundation publication.
> To correct it, open an issue or pull request in this repository with public evidence. See [DISCLAIMER.md](../DISCLAIMER.md).

**Provider:** Magalu Cloud (Magazine Luiza group)
**Product in scope:** Magalu Cloud FOCUS cost and usage data (Consumption API `GET /consumption/usage` and the CSV download on the console's Invoices screen)
**Prepared:** 2026-12-14
**Source analyzed:** Magalu Cloud documentation, "FinOps FOCUS," "Glossário FOCUS" (field-level availability table), "API de Custo e Uso" (with a full sample record), and the Consumption API (v1) reference
**FOCUS baseline:** v1.0 (the version Magalu Cloud ships), with the distance to v1.2 (current certification baseline) assessed separately
**Status:** Magalu Cloud is a Supported FOCUS data generator per the focus.finops.org provider directory (FOCUS v1.0, Generally Available). This analysis assesses the completeness of that v1.0 export. Supported is distinct from FinOps Certified FOCUS Conformant, which is earned after submitting a Conformance Gap Report.

---

## Executive summary

Magalu Cloud now ships a native FOCUS v1.0 dataset, which changes the picture from the previous report: there is no longer a native-to-FOCUS transform to build. The Consumption API returns daily records with FOCUS column IDs, and all 21 v1.0 Mandatory columns are present, including the full cost family (`ListCost`, `ContractedCost`, `BilledCost`, `EffectiveCost`). Records carry `SkuId`, `ResourceId`, `ListUnitPrice`, consumed and pricing quantities, and a valid `ChargeFrequency`.

The gaps are in value correctness and allocation, not in column presence. The published sample emits invalid enum values (`ChargeClass: "Standard"`, `PricingCategory: "On-Demand"`), local-time timestamps with a `-03:00` offset instead of UTC, a zero-length charge period, an empty-string `ChargeDescription`, and a region code in `RegionName` with `RegionId` null. Allocation is the weakest area: `Tags`, `SubAccountId`, `SubAccountName`, `ResourceName`, and `ResourceType` are all documented as "coming soon" and return null, even though Magalu Cloud has tags (for virtual machines) and parent and sub-account billing groups. Credits are applied at the invoice, and the documented `ChargeCategory` set does not include `Credit`.

**Stat strip:** 43 FOCUS columns (v1.0, as shipped). 31 present (18 clean, 13 carrying a deviation to fix). 0 of 21 Mandatory columns missing. 7 Conditional columns missing (allocation, region ID, and SKU price ID). 14 columns added by v1.1 and v1.2: 4 to add, 2 to evaluate, 8 N/A.

**Recommendation:** Fix the enum and timestamp deviations, ship the "coming soon" allocation columns (`Tags`, `SubAccountId`, `SubAccountName`, `ResourceName`, `ResourceType`) and `SkuPriceId`, and emit invoice-level credits as `Credit` rows. That yields a clean v1.0 dataset; the step to v1.2 after that is small.

### Readiness (RAG)

| Dimension | Rating |
|---|---|
| Cost | Partial |
| Granularity | Strong |
| Allocation | Gap |
| Coverage | Partial |
| FOCUS shape | Partial |
| **Overall band** | **Structured** |

---

## Part 1: The conformance gap

Magalu Cloud already emits a FOCUS-shaped dataset. This section walks what it exposes, how conformance is judged, and where the export sits column by column.

### 1.1 The data source

Magalu Cloud publishes cost and usage data "in FOCUS v1.0 format" through two channels: the Consumption API and a CSV download from the Invoices screen in the console. The API is `GET https://api.magalu.cloud/consumption/usage`, authenticated with an API key scoped to the `tally-consumption-api` application, filtered by `start_date` and `end_date` (the older `accrual_period` parameter is deprecated), and paginated up to 1,000 records per page. An `include_sub_accounts` flag returns the consolidated consumption of all sub-accounts when the caller is the parent account of a billing group.

Characteristics relevant to FOCUS:

- **FOCUS-native field names:** Records use FOCUS column IDs directly. No renaming transform is needed.
- **Granularity and freshness:** The documentation says the API returns data aggregated by day. D-1 is the last complete day; the current day can appear with partial data. There is no fixed refresh time. The API reference sample shows a one-hour charge period, and the glossary calls `ChargePeriodStart` the time axis for hourly charts, so hourly records may also occur.
- **Currency:** BRL only (`BillingCurrency: "BRL"`). Pricing and billing currency are the same.
- **Billing model:** Pay-as-you-go with a monthly cycle. Taxes appear as their own `ChargeCategory` (the glossary lists usage, tax, and correction rows).
- **Discounts and credits:** Magalu Cloud has contractual discounts and account credits (promotional, onboarding, and contract-negotiated). Credits are deducted automatically from the invoice before payment. The documentation says a full-month query shows the billing composition "including applicable credits and discounts," but the glossary's `ChargeCategory` description does not list credits.
- **Tags and sub-accounts:** Tags (key and value) exist but currently apply only to virtual machines. Billing groups have parent and sub-accounts. Both are documented as "coming soon" in the FOCUS data.
- **Extra columns:** The export also emits `ServiceProviderName` and `HostProviderName`, which are not v1.0 columns.

Sample record (from the "API de Custo e Uso" page), abridged:

```json
{
  "SkuId": "BRSE10500102MD", "SkuPriceId": null,
  "ConsumedQuantity": "1.000000000000000", "ConsumedUnit": "InstanceSeconds",
  "ListUnitPrice": "0.000068489346", "PricingQuantity": "1.000000000000000",
  "PricingUnit": "InstanceSeconds", "ListCost": "0.000068489346000",
  "BilledCost": "0.000068489346000", "EffectiveCost": "0.000068489346000",
  "ContractedCost": "0.000068489346000", "ContractedUnitPrice": null,
  "BillingCurrency": "BRL",
  "BillingPeriodStart": "2026-07-31T00:00:00-03:00", "BillingPeriodEnd": "2026-08-31T00:00:00-03:00",
  "ChargePeriodStart": "2026-08-21T00:00:00-03:00", "ChargePeriodEnd": "2026-08-21T00:00:00-03:00",
  "ChargeCategory": "Usage", "ChargeClass": "Standard", "ChargeFrequency": "Usage-Based",
  "ChargeDescription": "", "PricingCategory": "On-Demand",
  "ServiceCategory": "Compute", "ServiceName": "Containers",
  "ProviderName": "Magalu Cloud", "PublisherName": "Magalu Cloud LTDA",
  "InvoiceIssuerName": "Magalu Cloud LTDA",
  "RegionName": "br-se1", "RegionId": null, "AvailabilityZone": "br-se1",
  "BillingAccountName": null, "ResourceName": null, "ResourceType": null,
  "SubAccountId": null, "SubAccountName": null, "Tags": null
}
```

### 1.2 How conformance is judged

FOCUS assigns every column a feature level: Mandatory (must be present and populated), Conditional (required when the provider's business model triggers the condition), Recommended, or Optional. Conformance is judged column by column against the FOCUS Requirements Model. A dataset is conformant when every Mandatory column is present and correctly typed, every applicable Conditional column is populated, and values honor FOCUS allowed-value sets and formats.

The bundled skill reference is anchored to v1.2, so the v1.0 feature levels in this report were pulled live from each of the 43 v1.0 column pages on focus.finops.org on 2026-12-14 (21 Mandatory, 20 Conditional, 2 Recommended). The v1.2 levels used in Part 2 match the bundled reference and were spot-checked live (`ServiceSubcategory` Recommended; `BillingAccountType`, `PricingCurrency`, `SkuMeter`, and `SkuPriceDetails` Conditional). The live specification now lists v1.5 as its newest release; the certification baseline remains v1.2.

### 1.3 Column-by-column status

Legend: Present; Present, deviation to fix; Missing: Mandatory; Missing: Recommended; Missing: Conditional; N/A: null valid.

| FOCUS Column | Level (v1.0) | In the source? | Status |
|---|---|---|---|
| AvailabilityZone | R | `AvailabilityZone` (`br-se1`, the region code) | Present, deviation to fix |
| BilledCost | M | `BilledCost` | Present |
| BillingAccountId | M | `BillingAccountId` | Present |
| BillingAccountName | M | `BillingAccountName` (null in sample) | Present |
| BillingCurrency | M | `BillingCurrency` (BRL) | Present |
| BillingPeriodEnd | M | `BillingPeriodEnd` (`-03:00` offset) | Present, deviation to fix |
| BillingPeriodStart | M | `BillingPeriodStart` (`-03:00` offset) | Present, deviation to fix |
| ChargeCategory | M | `ChargeCategory` (usage, tax, correction; no `Credit`) | Present, deviation to fix |
| ChargeClass | M | `ChargeClass` (`Standard`) | Present, deviation to fix |
| ChargeDescription | M | `ChargeDescription` (empty string) | Present, deviation to fix |
| ChargeFrequency | R | `ChargeFrequency` (`Usage-Based`) | Present |
| ChargePeriodEnd | M | `ChargePeriodEnd` (equals start; `-03:00` offset) | Present, deviation to fix |
| ChargePeriodStart | M | `ChargePeriodStart` (`-03:00` offset) | Present, deviation to fix |
| CommitmentDiscountCategory | C | null ("not applicable at the moment") | N/A: null valid |
| CommitmentDiscountId | C | null | N/A: null valid |
| CommitmentDiscountName | C | null | N/A: null valid |
| CommitmentDiscountStatus | C | null | N/A: null valid |
| CommitmentDiscountType | C | null | N/A: null valid |
| ConsumedQuantity | C | `ConsumedQuantity` | Present |
| ConsumedUnit | C | `ConsumedUnit` (`InstanceSeconds`) | Present, deviation to fix |
| ContractedCost | M | `ContractedCost` | Present |
| ContractedUnitPrice | C | `ContractedUnitPrice` (null in sample) | Present, deviation to fix |
| EffectiveCost | M | `EffectiveCost` | Present |
| InvoiceIssuerName | M | `InvoiceIssuerName` (`Magalu Cloud LTDA`) | Present |
| ListCost | M | `ListCost` | Present |
| ListUnitPrice | C | `ListUnitPrice` | Present |
| PricingCategory | C | `PricingCategory` (`On-Demand`) | Present, deviation to fix |
| PricingQuantity | M | `PricingQuantity` | Present |
| PricingUnit | M | `PricingUnit` (`InstanceSeconds`) | Present, deviation to fix |
| ProviderName | M | `ProviderName` (`Magalu Cloud`) | Present |
| PublisherName | M | `PublisherName` (`Magalu Cloud LTDA`) | Present |
| RegionId | C | null ("not applicable at the moment") | Missing: Conditional |
| RegionName | C | `RegionName` (`br-se1`, a region code) | Present, deviation to fix |
| ResourceId | C | `ResourceId` | Present |
| ResourceName | C | null ("coming soon") | Missing: Conditional |
| ResourceType | C | null ("coming soon") | Missing: Conditional |
| ServiceCategory | M | `ServiceCategory` (`Compute`) | Present |
| ServiceName | M | `ServiceName` (`Containers`) | Present |
| SkuId | C | `SkuId` | Present |
| SkuPriceId | C | null ("coming soon") | Missing: Conditional |
| SubAccountId | C | null ("coming soon") | Missing: Conditional |
| SubAccountName | C | null ("coming soon") | Missing: Conditional |
| Tags | C | null ("coming soon") | Missing: Conditional |

**Reading the tally:** Of 43 v1.0 columns, 31 are Present (13 of them carrying a deviation), 0 Mandatory are missing, 0 Recommended are missing, 7 Conditional are missing where the model triggers them (region ID, resource name and type, SKU price ID, sub-account, and tags), and 5 Conditional are legitimately N/A (the commitment-discount family, since Magalu Cloud sells no commitment-based discounts today).

### 1.4 What is solved, and what remains

**Solved:** Every v1.0 Mandatory column is in the export, and the cost family is emitted as four columns with distinct definitions: `ListCost` at list price, `ContractedCost` reflecting contractual conditions, `BilledCost` as the invoiced amount, and `EffectiveCost` equal to `BilledCost` for on-demand items. SKU, resource, service, and quantity columns are populated, `ListUnitPrice` multiplied by `PricingQuantity` equals `ListCost` in the sample, and `ChargeFrequency` uses a valid value. Daily, resource-level records with D-1 freshness are a solid base for most FinOps reporting.

**Substantive gaps:**

- **Credits are not visible as rows.** Credits are deducted from the invoice before payment, and the documented `ChargeCategory` values cover usage, tax, and correction only. FOCUS v1.0 requires the sum of `BilledCost` for a billing period to match the invoice. If credits live only at invoice time, that reconciliation fails for any account with credits. Emitting credits as `ChargeCategory: Credit` rows (negative `BilledCost`) closes it.
- **Allocation dimensions are absent.** `Tags`, `SubAccountId`, `SubAccountName`, `ResourceName`, and `ResourceType` are all "coming soon." Tags (for virtual machines) and billing-group sub-accounts both exist in the product, so these Conditional columns are triggered. Until they ship, allocation rests on `ResourceId` alone. The tags overview already tells customers they can view costs by tag "directly in the FOCUS invoice," which conflicts with the glossary and the sample.
- **`SkuPriceId` is null.** Magalu Cloud publishes a price list and a pricing API, so v1.0 requires `SkuPriceId` to be non-null on usage and purchase rows. The glossary lists it as "coming soon."

**Trivial or plumbing gaps:** `RegionId` is a move, not new data: the region code `br-se1` currently sits in `RegionName`. `ContractedUnitPrice` should equal `ContractedCost` divided by `PricingQuantity`, which is already computable.

### 1.5 Deviations to fix

- `ChargeClass`: The sample emits `Standard`. FOCUS v1.0 allows only `Correction`, and the column must be null on regular charges and on corrections within the current billing period.
- `PricingCategory`: The sample emits `On-Demand`, and the glossary describes `OnDemand` and `Commitment`. The allowed values are `Standard`, `Dynamic`, `Committed`, and `Other`; pay-as-you-go list pricing is `Standard`.
- `ChargeCategory`: Add `Credit` for invoice credits. The glossary also describes "correction" rows under `ChargeCategory`; a correction is flagged by `ChargeClass: Correction`, and the category should be the nature of the row (`Usage`, `Adjustment`, and so on).
- Date and time columns: `BillingPeriodStart`, `BillingPeriodEnd`, `ChargePeriodStart`, and `ChargePeriodEnd` use a `-03:00` offset (the API reference sample uses `+00:00`). FOCUS v1.0 requires UTC in the form `YYYY-MM-DDTHH:mm:ssZ`. Convert to UTC with a `Z` suffix, and confirm the billing period boundaries (the sample runs July 31 to August 31 local time for an August charge) after conversion.
- `ChargePeriodEnd`: The sample shows the same timestamp as `ChargePeriodStart`. The end is exclusive, so a daily record for August 21 should end at the start of August 22.
- `ChargeDescription`: Emitted as an empty string. FOCUS null handling forbids empty strings in place of values, and the column should not be null. Populate a readable description (for example, the SKU's display name).
- `RegionName` and `AvailabilityZone`: Both carry `br-se1`. Move the code to `RegionId`, give `RegionName` a readable display name, and emit the actual zone in `AvailabilityZone` or leave it null when a charge is not zone-specific.
- `ConsumedUnit` and `PricingUnit`: `InstanceSeconds` (and `instances*seconds` in the API reference) does not follow the FOCUS Unit Format. The format `<singular-unit>-<plural-time-units>` gives `Instance-Seconds`; use that one form across documentation and data.
- `ContractedUnitPrice`: Null in the sample. Because Magalu Cloud supports negotiated discounts, v1.0 requires it to be non-null on usage and purchase rows, with `ContractedUnitPrice` times `PricingQuantity` equal to `ContractedCost`.
- Extra columns: `ServiceProviderName` and `HostProviderName` are not v1.0 columns and must carry the `x_` prefix in a v1.0 or v1.2 dataset. They become standard columns in v1.3, so the values are useful later.
- Numeric values arrive as JSON strings (for example, `"0.000068489346000"`). This is harmless in the CSV download, but JSON consumers must cast them; publishing the precision and scale in the data definition would help.

**Already done right:** FOCUS column IDs used natively, the full cost family as distinct columns, ISO 4217 currency, a valid `ServiceCategory`, a valid `ChargeFrequency`, `SkuId` and `ResourceId` on usage rows, `InvoiceIssuerName` and `PublisherName` set to the legal entity, and daily records available D-1.

---

## Part 2: The path forward

### 2.1 Which FOCUS version to target

Finish v1.0 first, then move to v1.2, the current certification baseline. The step from v1.0 to v1.2 adds 14 columns:

- **To add (4):** `SkuMeter` and `SkuPriceDetails` (Conditional; triggered because Magalu Cloud publishes price lists), `ServiceSubcategory` (Recommended), and `InvoiceId` (Recommended; Magalu Cloud issues monthly invoices).
- **To evaluate (2):** `BillingAccountType` and `SubAccountType` (Conditional; required only if Magalu Cloud has more than one account type, which billing groups may trigger).
- **N/A (8):** `CapacityReservationId`, `CapacityReservationStatus`, `CommitmentDiscountQuantity`, `CommitmentDiscountUnit` (no reservations or commitments), and `PricingCurrency`, `PricingCurrencyContractedUnitPrice`, `PricingCurrencyEffectiveCost`, `PricingCurrencyListUnitPrice` (pricing and billing are both BRL).

`SkuPriceDetails` must be null whenever `SkuPriceId` is null, so it depends on shipping `SkuPriceId` first. For v1.3 and later, `ServiceProviderName` and `HostProviderName` become Mandatory and the export already carries them; `ProviderName` and `PublisherName` are deprecated in v1.3 and removed in v1.4.

### 2.2 What certification requires

FOCUS conformance for data generators runs through the FinOps Foundation. Magalu Cloud is already listed as a Supported data generator; the Conformant designation is earned by submitting a conformant dataset, public sample data, a native-to-FOCUS mapping, and a Conformance Gap Report (this analysis is its seed). The certification badge is anchored to v1.2, so a v1.0 dataset must first move to v1.2. Membership is required for certification; contributing to the spec is open and free. Contact `member-cert@finops.org` for the RFI. Validate output with the open-source FOCUS Validator against the Requirements Model.

### 2.3 Phased roadmap

**Phase 0: Validate what exists.** Run a month of Consumption API output and a console CSV through the FOCUS Validator at v1.0. Confirm record granularity (daily or hourly), whether credits and discounts appear as rows in full-month queries, and whether the CSV and API carry the same values.

**Phase 1: Close the substantive gaps.** Emit invoice credits as `ChargeCategory: Credit` rows so `BilledCost` reconciles to the invoice. Ship `SkuPriceId`, `Tags`, `SubAccountId`, `SubAccountName`, `ResourceName`, and `ResourceType`.

**Phase 2: Fix the deviations.** Correct `ChargeClass` (null unless a prior-period correction) and `PricingCategory` (`Standard`). Convert all timestamps to UTC with exclusive period ends. Move `br-se1` into `RegionId` and add a display `RegionName`. Populate `ChargeDescription` and `ContractedUnitPrice`. Normalize units. Prefix `ServiceProviderName` and `HostProviderName` with `x_` while on v1.0 or v1.2.

**Phase 3: Move to v1.2.** Add `SkuMeter`, `SkuPriceDetails`, `ServiceSubcategory`, and `InvoiceId`; decide on `BillingAccountType` and `SubAccountType`; add the N/A columns as null.

**Phase 4: Mature toward the latest version and certify.** Submit the v1.2 Conformance Gap Report, then track v1.3 and later, where `ServiceProviderName` and `HostProviderName` drop their prefix and `ProviderName` and `PublisherName` are retired.

### 2.4 FOCUS Use Cases unlocked

- **Available today:** spend by service, SKU, region, and resource; daily cost trends and anomaly detection on D-1 data; list versus contracted cost comparison; and tax visibility as separate rows.
- **Unlocked by Phase 1:** invoice reconciliation and credit reporting once `Credit` rows exist; tag-based and sub-account chargeback and showback once `Tags` and the sub-account columns ship; unit-price tracking once `SkuPriceId` is populated.
- **Unlocked by Phase 2:** corrections reporting for previously invoiced periods once `ChargeClass` is used correctly; reliable cross-provider time alignment once timestamps are UTC; cross-provider region analysis once `RegionId` is populated.
- **Out of scope for this model:** commitment-discount and capacity-reservation use cases; Magalu Cloud sells neither today, so those column families are correctly N/A.

---

## Part 3: Immediate next steps

1. Run a month of Consumption API output through the FOCUS Validator at v1.0 and record what it flags.
2. Fix the invalid enum values: `ChargeClass` (null, or `Correction`) and `PricingCategory` (`Standard`).
3. Convert all date and time columns to UTC and make `ChargePeriodEnd` exclusive.
4. Emit invoice credits as `ChargeCategory: Credit` rows.
5. Ship the "coming soon" columns: `Tags`, `SubAccountId`, `SubAccountName`, `ResourceName`, `ResourceType`, and `SkuPriceId`; move `br-se1` to `RegionId`.
6. Plan the v1.2 additions and engage `member-cert@finops.org` on the Conformant RFI when the dataset validates clean.

---

## Confidence summary

- **Data source (high):** Magalu Cloud publishes a field-level availability table and a full sample record, so the column mapping rests on published schema and data rather than inference. Documentation is in Portuguese and was translated for this report.
- **Mandatory columns present (high):** All 21 v1.0 Mandatory columns appear in the sample record and the glossary.
- **Enum and format deviations (high):** `ChargeClass: "Standard"`, `PricingCategory: "On-Demand"`, the `-03:00` offsets, the zero-length charge period, and the empty `ChargeDescription` are visible in the published sample. The API reference sample uses `+00:00` and an hourly period, so the live output may differ from either sample; a Validator run should settle it.
- **Credits as a substantive gap (moderate):** Credits are documented as applied at the invoice, and `Credit` is not among the documented `ChargeCategory` values. The consumption page says full-month queries include applicable credits and discounts, so credit rows may exist in some form not shown in the sample.
- **Allocation columns missing (high):** The glossary marks them "coming soon" and the sample returns null. The tags overview's statement that tag costs appear in the FOCUS invoice conflicts with this and may reflect a rollout in progress.
- **`BillingAccountName` (moderate):** Null in the sample and described as "when available." Classified as Present because the column is nullable when no display name is supported; confirm whether accounts carry display names.
- **v1.2 distance (moderate):** Column additions are certain; whether `BillingAccountType` and `SubAccountType` are triggered depends on account-type details not in the public docs.
- **Feature levels (high):** v1.0 levels were read from all 43 v1.0 column pages on focus.finops.org on 2026-12-14; v1.2 levels come from the bundled reference and were spot-checked live the same day. The directory listing (v1.0, Generally Available) was confirmed through the FOCUS provider record.

---

## Sources

- Magalu Cloud, "FinOps FOCUS": https://docs.magalu.cloud/docs/finops/bss/billing-info/focus-invoice
- Magalu Cloud, "Glossário FOCUS": https://docs.magalu.cloud/docs/finops/bss/billing-info/glossary-focus
- Magalu Cloud, "API de Custo e Uso": https://docs.magalu.cloud/docs/finops/bss/billing-info/consumption-api
- Magalu Cloud, Consumption API (v1) reference: https://docs.magalu.cloud/docs/devops-tools/apis/consumption
- Magalu Cloud, "Créditos": https://docs.magalu.cloud/docs/finops/bss/benefits/credits
- Magalu Cloud, "Visão Geral de Tags": https://docs.magalu.cloud/docs/finops/bss/tags/tags-overview
- Magalu Cloud, FinOps overview: https://docs.magalu.cloud/docs/finops/bss/overview
- FOCUS provider directory: https://focus.finops.org/docs/implementation/get-started/get-started-with-focus-datasets/
- FOCUS Specification v1.0: https://focus.finops.org/docs/specification/v1-0/
- FOCUS Specification v1.2: https://focus.finops.org/docs/specification/v1-2/
- FOCUS Validator and Requirements Model: https://focus.finops.org/

---

Written by Beau Nelford, FOCUS Technical Community Architect, acting in a personal and community capacity. This is an unofficial community report based on public documentation. It is not a FOCUS or FinOps Foundation deliverable.

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Product names and marks belong to their owners.

The FinOps Open Cost and Usage Specification is published at https://focus.finops.org.

Found something wrong? Open an issue or pull request in this repository. Vendors and others are welcome to correct a report.
