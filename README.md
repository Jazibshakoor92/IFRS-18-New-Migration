# IFRS-18-New-Migration
IFRS 18 Implementation

IFRS 18 *Presentation and Disclosure in Financial Statements* replaces IAS 1 for annual periods beginning on or after **1 January 2027** (early application permitted). It applies retrospectively, so 2026 comparatives must be restated. Recognition and measurement do not change; presentation and disclosure do.

## Contents

| File | What it is |
|---|---|
| `IFRS18_Overview.pptx` | 16-slide deck: what changes under IFRS 18 and how to implement it |
| `IFRS18_Template.xlsx` | Excel template that restates an IAS 1 profit or loss into IFRS 18 presentation |

---

## IFRS18_Overview.pptx

| # | Slide | Key message |
|---|---|---|
| 1 | IFRS 18: what changes and how we implement it | Title |
| 2 | IFRS 18 at a glance | 1 Jan 2027 effective; 5 categories; 2 new subtotals; 1 MPM note |
| 3 | Why the IASB replaced IAS 1 | Inconsistent P&L structure, unaudited adjusted measures, poor aggregation |
| 4 | IAS 1 today versus IFRS 18 from 2027 | Side-by-side comparison table |
| 5 | Key requirements | Section divider |
| 6 | Five categories for every item of income and expense | Operating, investing, financing, income taxes, discontinued operations |
| 7 | The new statement of profit or loss | Illustrative P&L with operating profit and profit before financing and income taxes |
| 8 | MPMs move inside the audited financial statements | What an MPM is and what the single note must disclose |
| 9 | Grouping rules and expenses by nature | Aggregation/disaggregation; five specified expenses when presenting by function |
| 10 | Consequential changes to IAS 7 and other standards | Operating profit as cash flow starting point; interest/dividend classification; IAS 8, 34, 33 |
| 11 | Implementing IFRS 18 | Section divider |
| 12 | Transition: 2026 comparatives must be restated | Timeline and first-year reconciliation requirement |
| 13 | A five-phase implementation roadmap | Assess, Decide, Build, Dry run, Report |
| 14 | Who needs to act, beyond financial reporting | Systems, covenants, investor relations, controls, tax, training |
| 15 | Using the Excel template to restate your P&L | Walkthrough of the five working sheets |
| 16 | Next steps | Run the template, agree judgements, start dual reporting |

### Key requirements in brief

- **Five categories in profit or loss.** *Operating* is the default. *Investing* covers associates and JVs, cash and cash equivalents, and assets earning a return individually (e.g. investment property). *Financing* covers liabilities that raise finance plus interest on other liabilities (provisions, pensions). Plus *income taxes* and *discontinued operations*.
- **Two new required subtotals:** operating profit, and profit before financing and income taxes.
- **Management-defined performance measures (MPMs):** disclosed in one note with a description, a reconciliation to the closest IFRS subtotal, and the tax and NCI effect of each reconciling item.
- **Aggregation and disaggregation:** group by shared characteristics; avoid uninformative "other" lines.
- **Expenses by function:** disclose depreciation, amortisation, employee benefits, impairment losses and inventory write-downs, with the line item each sits in.
- **IAS 7:** the indirect method starts from operating profit; for most corporates, interest and dividends received go to investing and those paid go to financing.
- **Transition:** in the first year, reconcile each comparative P&L line from IAS 1 to IFRS 18 (in interim reports too).
- **Main business activities:** banks, insurers and investment entities classify some investing and financing items in operating.

---

## IFRS18_Template.xlsx

| Sheet | Purpose | You edit? |
|---|---|---|
| Instructions | Step-by-step guide, colour legend, classification rules | No |
| Mapping | Paste IAS 1 lines (up to 150) with current and comparative amounts; choose IAS 1 caption, IFRS 18 line and expense nature from dropdowns | **Yes** |
| IFRS 18 P&L | Restated statement with the required subtotals, year-on-year change and checks | NCI only |
| Category Summary | Totals by category, key subtotals, operating margin and a chart | No |
| Nature Note | The five specified expenses by nature, split by function line, with checks | CY/PY switch |
| MPM Reconciliation | Two example MPMs reconciled to IFRS subtotals with tax and NCI effects | **Yes** |
| Transition Recon | Bridge from each IAS 1 caption to the IFRS 18 categories (comparative year) | CY/PY switch |
| Lists | Dropdown values (presentation lines, natures, IAS 1 captions) | Optional |

**Conventions:** yellow cells with blue text are inputs; black text is formulas; green text is pulled from another sheet. Income is positive and expenses are negative. Amounts are in thousands.

### How to use

1. On **Mapping**, set the currency and current year (I1:I2), clear the sample rows, and paste your lines.
2. For each line choose the IAS 1 caption, the IFRS 18 presentation line and, for expenses, the nature. The category fills in automatically.
3. Make sure column I shows **OK** on every row and **All mapped** in the total row.
4. Review **IFRS 18 P&L**. The checks at the bottom must show OK (IFRS 18 profit equals IAS 1 profit).
5. Complete **MPM Reconciliation** for the adjusted measures you use publicly.
6. Use **Transition Recon** (set to PY) for the first-year reconciliation.

### Sample data results (USD '000)

| | FY2027 | FY2026 |
|---|---:|---:|
| Revenue | 135,000 | 123,500 |
| **Operating profit** | **35,620** | **33,050** |
| **Profit before financing and income taxes** | **39,020** | **35,900** |
| Profit before income taxes | 36,120 | 32,780 |
| **Profit for the year** | **27,020** | **25,180** |
| Adjusted operating profit (MPM) | 37,420 | 33,050 |

---

## Sources

- IFRS Foundation: [IFRS 18 Presentation and Disclosure in Financial Statements](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-18-presentation-and-disclosure-in-financial-statements/)
- EY: [Applying IFRS: A closer look at IFRS 18 (updated April 2026)](https://www.ey.com/en_gl/technical/ifrs-technical-resources/applying-ifrs-a-closer-look-at-ifrs-18-updated-april-2026)
- KPMG: [Q2 2026 new IFRS Accounting Standards and amendments](https://kpmg.com/us/en/articles/2026/q2-2026-new-ifrs-accounting-standards-amendments-are-you-ready.html)

> The sample data and the classification defaults in the template are illustrative, for a general corporate entity. Confirm judgements against the standard and with your auditors.
