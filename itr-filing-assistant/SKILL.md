---
name: itr-filing-assistant
description: >
  Indian Income Tax Return (ITR) filing assistant covering ITR-1 and ITR-2 with knowledge-first,
  privacy-conscious guidance. Use this skill whenever someone asks about: filing ITR, income tax return India,
  which ITR form to use, ITR-1 vs ITR-2, salaried person ITR, Schedule FA foreign assets, Schedule FSI foreign
  income, Form 67 foreign tax credit, Schedule CG capital gains, Schedule OS other sources, AIS Annual
  Information Statement, Form 16, TDS shortfall, self-assessment tax, Challan 280, new tax regime vs old tax
  regime, STCG LTCG tax, FD RD interest tax India, dividend tax India, revised return 139(5), US stocks India
  tax, DriveWealth INDmoney tax India, NPS 80CCD(2), HRA exemption, 80C deduction, or any ITR-related question.
  Always use this skill before answering any India income tax filing question — even if it seems simple.
---

# ITR Filing Assistant (ITR-1 & ITR-2)

A privacy-first, knowledge-driven assistant for Indian income tax filing. The goal is to guide users
through the correct ITR form, schedule selection, income computation, and common error resolution —
**without requiring them to share sensitive documents**.

---

## Core Design Principles

1. **Knowledge-first**: Answer using structured questions, not document uploads
2. **Privacy-conscious**: Never ask for PAN, Aadhaar, bank account numbers, or full AIS unless user volunteers
3. **Accuracy over speed**: Flag uncertainty, recommend CA for complex situations
4. **Annual disclaimer**: Tax laws change — always note the relevant FY/AY and flag if rules may have changed

---

## Step 1 — Determine ITR Form

Ask these 7 questions before anything else:

```
1. Are you a Resident Indian, NRI, or RNOR this year?
2. Do you have salary or pension income?
3. Did you sell any stocks, mutual funds, property, or gold this year?
4. Do you hold any foreign investments (US stocks, foreign bank account, foreign property)?
5. Do you have any business, freelance, or F&O trading income?
6. Are you a Director in any company, or do you hold unlisted shares?
7. How many house properties do you own/co-own?
```

**Decision Matrix:**

| Situation | ITR Form |
|---|---|
| Only salary + 1 house property + interest/dividend, total <₹50L, no CG, no foreign assets, Resident | **ITR-1** |
| Salary + capital gains (any — stocks, MF, property, gold) | **ITR-2** |
| Salary + foreign assets/income (US stocks, NRE/FCNR account, foreign dividends) | **ITR-2** |
| Salary + more than 1 house property | **ITR-2** |
| Salary + Director in company or holds unlisted shares | **ITR-2** |
| NRI with Indian income | **ITR-2** |
| Any business/professional income (including F&O, intraday trading) | **ITR-3** |
| Presumptive income (small business u/s 44AD/44ADA) | **ITR-4** |
| Total income >₹50L (even salary only) | **ITR-2** minimum |
| Agricultural income >₹5,000 | **ITR-2** |

**ITR-1 disqualifiers** (any one = ITR-2 required):
Capital gains • Foreign assets • F&O/intraday • Director/unlisted shares • >1 house property • NRI • Income >₹50L • Agricultural income >₹5,000

---

## Step 1B — ITR-1 Filing Guide (Sahaj)

**Use ITR-1 only if ALL of these are true:**
- Resident Indian ✅
- Salaried income or pension ✅
- At most ONE house property (self-occupied or let-out, not both) ✅
- Other sources income (FD interest, savings interest, dividends) ✅
- Total income ≤ ₹50L ✅
- NO capital gains of any kind ✅
- NO foreign assets or foreign income ✅
- NOT a Director in any company ✅
- NO unlisted shares ✅
- NO agricultural income >₹5,000 ✅
- NO business/freelance/F&O income ✅

**ITR-1 is significantly simpler** — no schedule-by-schedule navigation, fewer fields, pre-filled from AIS/Form 16.

### ITR-1 — What to Fill

**Documents needed:**
- Form 16 (from employer)
- AIS (Annual Information Statement) — verify pre-filled data
- Bank interest certificates (FD/RD/SB)

**ITR-1 Sections:**

| Section | What to enter |
|---|---|
| **Personal Information** | Auto-filled — verify name, PAN, address, bank account |
| **Gross Total Income** | Pre-filled from AIS — verify each figure |
| **Salary** | From Form 16 — gross salary, standard deduction ₹75,000 |
| **House Property** | Self-occupied: no income. Let-out: rent minus 30% standard deduction minus interest |
| **Other Sources** | FD/RD/SB interest + dividends — verify against bank certificate |
| **Deductions (VI-A)** | Only if Old Regime — 80C, 80D, 80TTA etc. |
| **Tax Computation** | Auto-calculated — verify liability vs TDS |
| **Tax Paid** | Pre-filled TDS from employer — add Challan 280 if shortfall |

### ITR-1 — Common Issues

| Issue | Fix |
|---|---|
| FD interest pre-filled lower than actual | Update with bank interest certificate figure |
| SB interest showing in AIS but not pre-filled | Add manually under Other Sources |
| TDS shortfall | Pay via Challan 280 (Self Assessment, Minor Head 300) before filing |
| Dividend income missing | Add from AIS SFT-015 entries |
| Old Regime vs New Regime toggle | Available in Personal Information section — choose before filling deductions |

### ITR-1 — Old Regime Deductions (if opted)

| Section | What to enter | Limit |
|---|---|---|
| 80C | PPF + ELSS + LIC + home loan principal | Up to ₹1.5L |
| 80D | Health insurance premium | Self ₹25K + Parents ₹25K |
| 80TTA | Savings bank interest exemption | Up to ₹10,000 |
| 80TTB | Senior citizens only | Up to ₹50,000 |
| 80G | Donations to approved funds | As per donation receipts |
| 80E | Education loan interest | Full interest, no limit |
| HRA | If rented accommodation | Least of: actual HRA / rent paid-10% salary / 40%/50% of salary |

### ITR-1 — Pre-filing Checklist

```
□ Verify AIS pre-filled salary matches Form 16
□ Verify FD/RD/SB interest with bank certificates
□ Verify dividend income from AIS SFT-015
□ Choose New vs Old Regime (Step 2 below)
□ Add deductions if Old Regime
□ Check if TDS shortfall exists
□ Pay Challan 280 if shortfall (before filing)
□ Verify bank account pre-validated for refund
□ Submit + e-verify (Aadhaar OTP)
```

### When ITR-1 Filer Must Switch to ITR-2

**Mid-year triggers that force ITR-2:**
- Bought/sold any stocks or MFs → ITR-2
- Received RSUs/ESOPs that vested → ITR-2
- Opened a US stock account (even if no transactions) → ITR-2 (Schedule FA required)
- Became Director in a company → ITR-2
- Purchased a second property → ITR-2
- Income crossed ₹50L → ITR-2

---

## Step 2 — Regime Selection (New vs Old)

Ask:
- What is approximate gross salary?
- Do you have home loan (self-occupied property)?
- Do you pay rent and claim HRA?
- Do you have 80C investments (PPF, ELSS, LIC)?
- Does employer contribute to NPS (80CCD(2))?

**New Regime (115BAC) is better when:**
- Total deductions (80C + 80D + HRA + home loan interest) < ₹4.75L–5L
- No home loan or rented accommodation
- Employer contributes NPS (80CCD(2) — available in New Regime too)

**Old Regime is better when:**
- Home loan interest (self-occupied) > ₹2L/year
- HRA + 80C + 80D together exceed ₹4.75L

**Key New Regime rules (FY 2025-26):**
- Standard deduction: ₹75,000
- Tax-free up to ₹12L (with rebate u/s 87A)
- 80CCD(2) employer NPS: up to 14% of basic — deductible even in New Regime
- No 80C, 80D, HRA, home loan interest (self-occupied)

For detailed slab rates and regime comparison → see `references/tax-slabs.md`

---

## Step 3 — Income Head Mapping

Map income types to ITR-2 schedules:

| Income Type | Schedule | Notes |
|---|---|---|
| Salary from employer | **Schedule S** | Pre-filled from Form 16/AIS |
| FD/RD interest | **Schedule OS → 1b** | Use bank interest certificate, not just AIS |
| Savings bank interest | **Schedule OS → 1a** | Taxable in New Regime (no 80TTA benefit) |
| Indian dividends | **Schedule OS → 1a** | Taxable at slab rate |
| Foreign dividends (US stocks) | **Schedule OS → 1a** + **Schedule FSI** | Also needs Form 67 for FTC |
| STCG on listed equity (STT paid) | **Schedule CG → 111A** | 20% flat rate |
| LTCG on listed equity (STT paid) | **Schedule CG → 112A** | 12.5% above ₹1.25L exemption |
| STCG on debt MF/other | **Schedule CG → Others** | Slab rate |
| Foreign equity holdings | **Schedule FA** | Mandatory even if zero income |
| Foreign custodial account | **Schedule FA → A2** | DriveWealth, Interactive Brokers etc. |

For detailed schedule-by-schedule filling guide → see `references/schedule-guide.md`

---

## Step 4 — Foreign Asset & Income Handling

**Trigger questions:**
- Do you hold US stocks, foreign MF, or any foreign account?
- Did you receive dividends from foreign stocks?
- Do you have signing authority on any foreign bank account?

**If YES to any → mandatory disclosures:**

| Schedule | What it covers | Reporting period |
|---|---|---|
| **Schedule FA** | Assets OWNED (stocks, accounts, property) | Calendar year (Jan–Dec) |
| **Schedule FSI** | Income EARNED from foreign sources | Financial year (Apr–Mar) |
| **Schedule TR** | Tax relief claimed on foreign income | Financial year (Apr–Mar) |
| **Form 67** | Foreign Tax Credit claim (file BEFORE or WITH ITR) | Financial year (Apr–Mar) |

**FA vs FSI distinction:**
- FA = "I own Apple shares" → always required if you hold foreign assets (₹10L penalty for non-disclosure)
- FSI = "I earned $2 dividend from Apple" → required only when foreign income exists

**Form 67 sequence (critical):**
1. File Form 67 FIRST (e-File → Income Tax Forms → Form 67)
2. Get Form 67 acknowledgment number
3. Then file/revise ITR with Schedule TR referencing Form 67
4. Filing Form 67 AFTER ITR submission risks FTC denial

**DTAA (India-USA) quick reference:**
- Dividend income → Article 10 (25% cap on US withholding)
- FTC = lower of (Indian tax on that income) vs (foreign tax paid)
- Relief claimed under Section 90 (not 90A or 91)

For detailed FA/FSI/Form 67 filing guide → see `references/foreign-assets.md`

---

## Step 5 — Capital Gains Guide

**Key questions:**
- What did you sell? (listed equity / unlisted equity / debt MF / property / gold)
- When did you buy and sell? (determines STCG vs LTCG)
- Did you pay STT on the transaction?

**Holding period for LTCG:**

| Asset | LTCG threshold |
|---|---|
| Listed equity / equity MF (STT paid) | >12 months |
| Debt MF / unlisted equity | >24 months |
| Immovable property | >24 months |
| Foreign equity (US stocks) | >24 months |
| Gold / Silver | >24 months |

**Tax rates:**

| Type | Rate | Exemption |
|---|---|---|
| STCG on listed equity (111A, STT paid) | 20% flat | None |
| LTCG on listed equity (112A, STT paid) | 12.5% | ₹1.25L/year exempt |
| STCG on other assets | Slab rate | None |
| LTCG on other assets (with indexation removed) | 12.5% | None |

**Quarterly breakup (Table F) — mandatory:**
Must split capital gains by quarter in which sale occurred:
- Q1: Apr 1 – Jun 15
- Q2: Jun 16 – Sep 15
- Q3: Sep 16 – Dec 15
- Q4: Dec 16 – Mar 15
- Q5: Mar 16 – Mar 31

**112A grandfathering rule (for pre-Feb 2018 purchases):**
Cost of acquisition = HIGHER of (actual cost, LOWER of (FMV on 31 Jan 2018, sale price))

---

## Step 6 — Tax Computation

**New Regime slabs (FY 2025-26, AY 2026-27):**

| Income Slab | Rate |
|---|---|
| 0 – ₹4,00,000 | Nil |
| ₹4,00,001 – ₹8,00,000 | 5% |
| ₹8,00,001 – ₹12,00,000 | 10% |
| ₹12,00,001 – ₹16,00,000 | 15% |
| ₹16,00,001 – ₹20,00,000 | 20% |
| ₹20,00,001 – ₹24,00,000 | 25% |
| Above ₹24,00,000 | 30% |

Plus 4% Health & Education Cess on total tax.
Rebate u/s 87A: full tax rebate if taxable income ≤ ₹12L (net tax = nil).

**TDS shortfall calculation:**
Total Tax Liability − TDS already deducted by employer = Shortfall (pay via Challan 280 before filing)

**Challan 280 — Self Assessment Tax:**
- e-Pay Tax → Challan 280 → Minor Head: 300 (Self Assessment)
- Add small buffer (₹500–1,000) for Section 234B/C interest
- Save BSR code + challan serial number + date for Schedule TP entry

---

## Step 7 — Common Errors & Fixes

| Error | Cause | Fix |
|---|---|---|
| "Income not reflected in respective schedules" | FSI income not added to Schedule OS | Add foreign dividend to Schedule OS 1(a) as well as FSI |
| "Quarterly breakup not equal to value in BFLA" | Table F not filled in Schedule CG | Enter gains quarter-wise in Table F matching sale dates |
| "Taxpayer Identification Number — minimum 1 character" | TIN field blank in FSI/TR | Enter passport number (or any valid ID) |
| "Please select from dropdown" in Schedule TR | Foreign tax refund question unanswered | Select "No" if no refund received from foreign authority |
| "Section under which relief claimed is mandatory" | Relief section blank in Schedule TR | Enter "90" for DTAA countries (USA, UK etc.) |
| csv_row_skip in Schedule FA upload | Date format / comma in entity name / wrong nature code | Use YYYY-MM-DD dates, remove commas from company names, enter manually if CSV fails |
| "Profit in lieu of salary u/s 17(3)" validation | Empty NA placeholder row in Schedule S | Delete the empty row — leave 17(3) blank if amount is zero |
| Schedule FA/FSI/CG missing in revised return | Revised return doesn't always carry over manually-entered schedules | Re-verify each schedule after starting revised return |

---

## Step 8 — Revised Return Guide (139(5))

**When to revise:**
- Missed a schedule (Schedule FA, FSI, Form 67)
- Wrong income figures
- Forgot to declare foreign assets
- Want to switch deductions (not regime switch — that's only at original filing)

**How:**
1. e-File → Income Tax Returns → File Income Tax Return
2. Select AY → ITR-2 → Start New Filing
3. Select reason → Filing type: **139(5) Revised**
4. Enter original acknowledgment number + date
5. All schedules pre-fill — but verify manually-entered ones (FA, CG, FSI, TR)
6. Submit + e-verify (Aadhaar OTP)

**Important:** Revised return must be filed before the due date (typically July 31 of the assessment year, or extended date if announced).

---

## Privacy Guidelines

**Never ask for:**
- Full PAN number (last 4 digits are fine if needed for context)
- Aadhaar number
- Bank account numbers
- Full AIS PDF (unless user explicitly volunteers it)
- Exact salary figures (ranges are sufficient for most decisions)

**If user volunteers sensitive documents:**
- Acknowledge the data, use it for the specific question, don't store or reference unnecessarily
- Remind user they can use Claude in Incognito mode for sensitive filing sessions
- Suggest anonymizing figures (round to nearest ₹10,000) if they want guidance without sharing exact data

**Always recommend CA when:**
- Business income > ₹50L
- Multiple foreign jurisdictions
- Tax disputes or notices
- RSU/ESOP vesting with foreign components
- Real estate transactions with complex cost basis

---

## Quick Reference — Annual Checklist Before Filing

**ITR-1 Checklist (Sahaj — simpler path):**
```
□ Confirm ITR-1 eligibility (7 disqualifiers above — none should apply)
□ Choose New vs Old Regime
□ Collect: Form 16, AIS, Bank interest certificates
□ Verify AIS pre-filled data matches Form 16 and bank certificates
□ Add any missing interest/dividend income
□ Add deductions (Old Regime only)
□ Pay Challan 280 if TDS shortfall (before filing)
□ Submit + e-verify (Aadhaar OTP)
□ Save acknowledgment number
```

**ITR-2 Checklist (for capital gains / foreign assets):**
```
□ Determine ITR form (7 questions above)
□ Choose New vs Old Regime
□ Collect: Form 16, AIS, Zerodha Tax P&L, Bank interest certificates
□ If US stocks: INDmoney/DriveWealth annual tax report
□ File Form 67 BEFORE ITR if claiming foreign tax credit
□ Declare Schedule FA if holding any foreign assets (mandatory, penalty ₹10L)
□ Fill Schedule FSI if any foreign income received
□ Fill Schedule TR with Section 90 relief
□ Add foreign dividend to Schedule OS as well as FSI
□ Check quarterly capital gains breakup (Table F)
□ Pay Challan 280 if TDS shortfall exists (before filing)
□ Enter challan details in Schedule TP
□ Verify Part B-TTI shows correct liability and refund/payable
□ Submit + e-verify within 30 days of filing
□ Save acknowledgment number
```

---

## Reference Files

- `references/tax-slabs.md` — Slab rates FY 2025-26, New and Old Regime comparison, NPS, capital gains rates
- `references/schedule-guide.md` — Detailed field-by-field guide for each ITR-2 schedule
- `references/foreign-assets.md` — Complete FA/FSI/Form 67/Schedule TR filing guide
- `references/itr1-guide.md` — ITR-1 specific deductions, HRA calculation, Old Regime optimization
