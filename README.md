# MailPro Open Direct Mail Datasets (CC BY 4.0)

Open, reproducible public datasets maintained by **Mail Processing Associates (MailPro)**, a commercial print and direct mail facility operating in Lakeland, FL and mailing nationwide across all 50 states since 1989.

All files in this repository contain **aggregate, non-identifying public benchmarks only**: zero customer names, zero piece counts, zero job IDs, zero PII, and zero proprietary pricing.

- **Canonical Interactive Transit Exhibit:** https://www.mailpro.org/tools/usps-transit-index/
- **Canonical ZIP & Radius Audience Planner:** https://www.mailpro.org/list-builder/
- **Kaggle Dataset Mirror:** https://www.kaggle.com/datasets/mailproorg/usps-transit-index-and-us-direct-mail-zip-benchmarks
- **Machine-Readable Metadata:** [`datapackage.json`](datapackage.json) | [`CITATION.cff`](CITATION.cff) | [`NOTICE`](NOTICE) | [`LICENSE`](LICENSE)

---

## 1. USPS Transit Reality Index (Version 1: Sep 26 to Dec 9, 2026)

- **Canonical live tool & full exhibit:** https://www.mailpro.org/tools/usps-transit-index/
- **Files:**
  - [`usps-transit-reality-index/v1/transit-index.csv`](usps-transit-reality-index/v1/transit-index.csv): 42 verified regional (10) and state (32, across 19 states) corridors (RFC-4180 CSV, 12 columns)
  - [`usps-transit-reality-index/v1/latest.json`](usps-transit-reality-index/v1/latest.json): Machine-readable JSON feed (`Series MPA-USPS-TRI-V1`)

### Methodology
Elapsed 24-hour days (using recorded UTC offsets) from the first qualifying physical USPS processing scan in **Lakeland (`33805`)** or **Tampa (`33630`)** (codes `874`, `481`, or `891`) to the last recorded second-pass carrier sort (**USPS codes `899`, `913`, or `919`**) on the same routed Intelligent Mail barcode (IMb), grouped by routed destination. Paperwork filing dates are never used to start the clock.

> **Scope & Non-Guarantee Note:** Second-pass carrier sort (code `919`) occurs at the destination USPS processing plant when mail is sequenced for carrier routes; final mailbox delivery follows and is not measured. Historical scan percentiles are published strictly as operational benchmarks and are not a USPS service standard or delivery guarantee.

### Headline Observed Corridors (All Marketing Mail: Commercial & Nonprofit)

| Routed Destination | USPS Official Standard | Observed Median (to Code 919) | Observed 25th-75th Pct. (IQR) | Sample Status |
| :--- | :--- | ---: | ---: | :--- |
| **Florida (FL)** | 3-10 bus. days | **1.4 d** | 1.0-2.0 d | Standard |
| **Virginia (VA)** | 3-10 bus. days | **2.3 d** | 2.1-2.4 d | Standard |
| **California (CA)** | 3-10 bus. days | **2.4 d** | 2.1-2.9 d | Standard |
| **Texas (TX)** | 3-10 bus. days | **2.9 d** | 2.2-3.1 d | Standard |
| **Southeast Region** | 3-10 bus. days | **2.1 d** | 1.9-2.2 d | Standard |
| **Northeast Region** | 3-10 bus. days | **2.9 d** | 2.2-3.2 d | Standard |
| **West Region** | 3-10 bus. days | **2.9 d** | 2.2-3.2 d | Standard |
| **Midwest Region** | 3-10 bus. days | **4.0 d** | 3.1-4.1 d | Preliminary sample |

**Nonprofit (Verified Subset)** tracked closely across regions: **2.8 d** Northeast, **2.9 d** Southeast, **2.9 d** West, and **3.2 d** Midwest (preliminary). **First-Class Mail** recorded **1.9 d** median in the Southeast and **2.1 d** in the Northeast (preliminary), with state medians of **1.9 d** FL, **2.1 d** CT (preliminary), and **3.0 d** TX (preliminary) alongside USPS's published 1-5 business day First-Class official standard.

### How to Cite
```text
Mail Processing Associates (2026). MailPro USPS Transit Reality Index (Version 1: September 26-December 9, 2026, Lakeland/Tampa, FL Origin). https://www.mailpro.org/tools/usps-transit-index/
```

---

## 2. U.S. Direct Mail ZIP Code Benchmarks (ACS 2023 & CBP: 57 Summary Rows from 41,489 ZIP Codes)

- **Canonical live tool & ZIP/radius planner:** https://www.mailpro.org/list-builder/
- **File:**
  - [`us-zip-direct-mail-benchmarks/2026/us-zip-direct-mail-benchmarks-2026.csv`](us-zip-direct-mail-benchmarks/2026/us-zip-direct-mail-benchmarks-2026.csv): 57 summary rows (16 columns) covering the U.S. national baseline, 5 representative single-ZIP market archetypes, and all 50 U.S. states + District of Columbia.

### Data Sources
Derived deterministically from public U.S. Census Bureau **ACS 2023 5-Year ZCTA tables** (`B11001`, `B25003`, `B19013`, `B19001`, `B25024`, `B25038`, `B25007`) and **Census ZIP Business Patterns (CBP)** across all **41,489** indexed U.S. ZIP codes (`32,698` residential ZCTAs).

### Headline National & Sample State Benchmarks

| Scope | ZIPs Indexed | Res. ZCTAs | Total Households | Median HH / Res. ZIP | Res. ZIPs w/ 2,500+ HH | Homeowner Share | Annual Movers | Commercial Businesses |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **United States (All)** | 41,489 | 32,698 | 127,462,133 | 1,095 | 36.2% (11,843) | 65.0% | 4,282,657 | 7,876,322 |
| **Florida (FL)** | 1,473 | 983 | 8,550,890 | 8,286 | 77.4% (761) | 67.3% | 329,076 | 565,492 |
| **Texas (TX)** | 2,600 | 1,903 | 10,747,049 | 2,204 | 48.1% (916) | 62.6% | 450,689 | 599,151 |
| **California (CA)** | 2,593 | 1,727 | 13,434,530 | 6,192 | 62.1% (1,072) | 55.8% | 424,562 | 952,983 |
| **New York (NY)** | 2,154 | 1,754 | 7,649,119 | 1,239 | 37.1% (650) | 54.3% | 213,944 | 546,022 |

### How to Cite
```text
Mail Processing Associates (2026). "U.S. Direct Mail ZIP Code Benchmarks (ACS 2023 & CBP): 57 Summary Rows Derived from 41,489 U.S. ZIP Codes." https://www.mailpro.org/list-builder/
```

---

## License
Released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). See [`NOTICE`](NOTICE) for full scope and third-party Census attribution details.
