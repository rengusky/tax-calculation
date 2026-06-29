# Foreign Assets & Income Filing Guide

## When Is This Relevant?

File Schedule FA + FSI + TR + Form 67 if you:
- Hold US stocks, foreign ETFs, or any foreign equity
- Have a foreign brokerage account (DriveWealth, Interactive Brokers etc.)
- Received dividends from foreign companies
- Have a foreign bank account (not NRE/NRO — those are Indian accounts)
- Have signing authority on any foreign account

**Penalty for non-disclosure of Schedule FA: ₹10L flat under Black Money Act** — regardless of income amount.

---

## Schedule FA — Foreign Assets Declaration

**Reporting period: Calendar Year (Jan 1 – Dec 31, 2025)** — NOT the Indian financial year.

**Sections of Schedule FA:**

| Section | What it covers |
|---|---|
| A1 | Foreign bank accounts (savings, current) |
| A2 | Foreign custodial accounts (brokerage accounts — DriveWealth etc.) |
| A3 | Foreign equity and debt interest (individual stock/fund holdings) |
| A4 | Foreign cash value insurance / annuity contracts |
| B | Foreign immovable property |
| C | Foreign other capital assets |
| D | Foreign trusts with beneficial interest |
| E | Foreign accounts with signing authority |

**Most common for Indian retail investors: A2 + A3**

### A2 — Foreign Custodial Account (one row per brokerage)

| Field | Example (DriveWealth) |
|---|---|
| Country | United States of America (002) |
| Name of institution | DriveWealth, LLC |
| Address | 15 Exchange Place, Jersey City, NJ 07302 |
| ZIP Code | 07302 |
| Account Number | Your account ID |
| Status | Beneficial Owner |
| Account Opening Date | Date you opened (YYYY-MM-DD or DD/MM/YYYY) |
| Peak Balance During Period | Maximum account value in INR during Jan–Dec 2025 |
| Closing Balance | Account value as on Dec 31, 2025 in INR |
| Nature of Amount | No amount paid/credited (if account itself earned no interest) |
| Amount | 0 |

### A3 — Foreign Equity Holdings (one row per lot/purchase)

| Field | Notes |
|---|---|
| Country | United States of America (002) |
| Name of entity | Company name (no commas — causes CSV errors) |
| Address | Country name or "USA" |
| ZIP Code | Company HQ ZIP (Apple: 95014, Microsoft: 98052, Tesla: 78725) |
| Nature of entity | Company |
| Date of acquiring interest | Date of purchase (YYYY-MM-DD format) |
| Initial value of investment | INR value at time of purchase |
| Peak value during period | Maximum INR value during Jan–Dec 2025 |
| Closing balance | INR value as on Dec 31, 2025 |
| Total gross amount paid/credited | Dividend received in INR from this specific lot |
| Total gross proceeds from sale | INR proceeds if sold during calendar year (0 if not sold) |

**INR conversion:** Use SBI TT Buy rates on the relevant dates (INDmoney report provides these pre-converted).

**CSV upload tips:**
- Date format: YYYY-MM-DD (ISO format)
- Remove commas from company names (e.g., "Tesla Inc" not "Tesla, Inc.")
- Nature of entity: "Company" (exact spelling matters)
- If CSV keeps failing, enter manually — tedious but reliable

---

## Schedule FSI — Foreign Source Income

**Reporting period: Financial Year (Apr 2025 – Mar 2026)**

One row per country per income head:

| Field | Example |
|---|---|
| Country Code | 002 (USA) |
| Country Name | United States of America |
| Tax Identification Number | Passport number (if no US TIN) |
| Head of Income | Other Sources (for dividends) |
| Income from outside India (c) | ₹175 (total foreign dividend in INR) |
| Tax paid outside India (d) | ₹46 (total withheld in INR) |
| Tax payable in India on this income (e) | Computed at your marginal slab rate |
| Tax relief [lower of (c) or (d)] (f) | Min(d, e) = FTC claimed |
| Relevant article of DTAA | Article 10 (for US dividends) |

**Important:** Income entered in FSI must ALSO be entered in Schedule OS. Omitting from OS triggers validation error: "income in FSI not reflected in respective schedule."

---

## Form 67 — Foreign Tax Credit Claim

**File Form 67 BEFORE submitting ITR.** Late filing risks FTC denial.

**Path:** e-File → Income Tax Forms → File Income Tax Forms → "Double Taxation Relief (Form 67)"

### Part A — Income & Tax Details

| Field | Value |
|---|---|
| Country | United States of America |
| Source of Income | Dividend |
| Income from outside India | ₹175 (total INR) |
| Tax paid outside India — Amount | ₹46 |
| Tax paid outside India — Rate (%) | 25% (DTAA rate) or actual effective rate |
| Tax payable under normal provisions in India | At your slab rate (30% of ₹175 + cess = ~₹55) |
| Tax payable under Section 115JB/JC | 0 (not applicable for salaried individuals) |
| Article No. of DTAA | Article 10 |
| Rate of tax as per DTAA (%) | 25 |
| Amount claimed under Section 90/90A | ₹46 (lower of tax paid abroad vs tax payable in India) |
| Credit claimed under Section 91 | 0 (not applicable — USA has DTAA with India) |
| Total foreign tax credit claimed | ₹46 (auto-calculated) |

### Part B

- Whether refund of foreign tax claimed in prior year due to carry-backward losses: **No**
- Whether credit claimed is under dispute: **No**

### Attachment Required (Rule 128(8)(ii))
Upload proof of foreign tax paid — INDmoney/DriveWealth annual tax report PDF showing:
- Your name and PAN
- Dividend amounts received (transaction-wise)
- Tax withheld per transaction
- Exchange rates used
- Financial year clearly mentioned

---

## Schedule TR — Tax Relief Summary

Links Form 67 to the ITR:

| Field | Value |
|---|---|
| Country Code | 002 |
| Country Name | United States of America |
| Tax Identification Number | Passport number |
| Total taxes paid outside India | ₹46 |
| Total tax relief available | From Schedule FSI total column (e) |
| Tax relief claimed under section | **90** (for DTAA countries) |
| Tax relief available u/s 90/90A | From Schedule FSI |
| Tax relief available u/s 91 | 0 |
| Whether tax paid outside India has been refunded? | **No** |

**Section reference guide:**
- Section 90: Relief under bilateral DTAA (India-USA, India-UK, India-Singapore etc.)
- Section 90A: Relief under inter-association agreements (rare)
- Section 91: Relief when no DTAA exists (e.g., some African countries)

---

## India-USA DTAA Quick Reference

| Income Type | DTAA Article | Max Withholding Rate |
|---|---|---|
| Dividends (portfolio investors) | Article 10 | 25% |
| Interest | Article 11 | 15% |
| Royalties | Article 12 | 15% |
| Capital gains | Article 13 | Taxed in country of residence (India) |
| Employment income | Article 15 | Taxed where work performed |
| Elimination of double taxation | Article 25 | — |

**For most Indian investors in US stocks:**
- Dividends: Article 10 + 25% withholding cap
- Capital gains on US stocks: Article 13 — taxed only in India (no US withholding on gains)
- Relief mechanism: Section 90 (bilateral DTAA)

---

## Revised Return with Foreign Assets

When filing revised return (139(5)) after original filing:

**Schedules that typically carry over:**
- Schedule S (Salary) ✅
- Schedule OS ✅
- Schedule FSI ✅ (verify)
- Schedule TR ✅ (verify)

**Schedules that often need re-entry:**
- Schedule CG ❌ (frequently resets)
- Schedule FA ❌ (frequently resets — all 9 equity rows + custodial account)
- Schedule 112A ❌ (resets with CG)

**Always verify Schedule FA and CG after starting a revised return before proceeding to submission.**
