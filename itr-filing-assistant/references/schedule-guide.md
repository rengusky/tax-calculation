# ITR-2 Schedule-by-Schedule Filing Guide

## Schedule Selection Checklist

| Schedule | Select when |
|---|---|
| Part A-Gen | Always (mandatory) |
| Schedule S (Salary) | Have salary/pension income |
| Schedule HP (House Property) | Own any property (even self-occupied) |
| Schedule CG (Capital Gains) | Sold any capital asset (stocks, MF, property, gold) |
| Schedule OS (Other Sources) | Have interest, dividend, or any other income |
| Schedule CYLA | Mandatory (auto-computed) |
| Schedule BFLA | Mandatory (auto-computed) |
| Schedule CFL | Mandatory (auto-computed) |
| Schedule SI | Mandatory (auto-computed — special rate income) |
| Schedule VI-A | Have any deductions (80C, 80D etc.) — even if ₹0 |
| Schedule FSI | Received income from foreign sources |
| Schedule TR | Claiming foreign tax credit/relief |
| Schedule FA | Hold any foreign assets (mandatory, not optional) |
| Part B-TI | Always (mandatory — total income computation) |
| Tax Paid (TP) | Always (mandatory — TDS/advance tax details) |
| Part B-TTI | Always (mandatory — final tax liability) |

---

## Schedule S — Salary

**Key fields:**
- Salary u/s 17(1): as per Form 16
- Perquisites u/s 17(2): as per Form 12BA (e.g., gifts, car, accommodation)
- Profits in lieu of salary u/s 17(3): usually 0 for regular salaried employees — **if zero, leave blank** (don't enter "NA")
- Standard deduction u/s 16(ia): ₹75,000 (auto-populated in New Regime)
- Tax on employment u/s 16(iii): Professional Tax if deducted by employer

**Common error:** Empty "Profits in lieu of salary" breakup row with "NA" description causes validation failure. Delete any empty placeholder rows.

---

## Schedule OS — Other Sources

**Section 1 — Gross income at normal rates:**

| Sub-section | What goes here |
|---|---|
| 1(a) Dividends | Indian dividends + foreign dividends (add both here) |
| 1(b) Interest from deposits | FD + RD interest (bank certified figures preferred over AIS) |
| 1(a) SB interest | Savings bank account interest |
| 1(ix) Others | Any other income not covered above |

**Important:** Foreign dividends must appear in BOTH Schedule OS (for tax computation) AND Schedule FSI (for FTC claim). Omitting from OS causes validation error.

**Interest income — which figure to use:**
- Bank interest certificate (from bank's website/branch) > AIS figure
- Use "Interest Paid" column, not "Accrued Interest" (cash basis for individuals)
- TDS-194A entries in AIS may be separate from SFT-016 entries — add both if from different accounts

---

## Schedule CG — Capital Gains

**Section structure:**
- **Section 2**: STCG on equity/equity MF with STT (Section 111A) — 20% rate
- **Section 3**: LTCG on equity/equity MF with STT (Section 112A) — requires Schedule 112A sub-schedule
- Other sections: STCG/LTCG on other assets (property, debt MF, gold)

**Schedule 112A — LTCG on listed equity:**

For each sale lot, enter:
- Whether acquired before or after 31 Jan 2018
- ISIN code, company name, quantity, sale price/unit
- Full value of consideration (qty × sale price)
- If before 31 Jan 2018: FMV per unit as on 31 Jan 2018 (grandfathering)
- Cost of acquisition (actual purchase cost)
- Expenditure on transfer (brokerage etc.)

**Grandfathering rule (pre-Feb 2018 purchases only):**
Cost = HIGHER of (actual cost, LOWER of (FMV on 31 Jan 2018, sale price))
→ Effectively, FMV on 31 Jan 2018 acts as a "step-up" in cost basis

**Table F — Quarterly breakup (mandatory):**
Must split capital gains by quarter of sale:
- Q1 (Apr 1–Jun 15) / Q2 (Jun 16–Sep 15) / Q3 (Sep 16–Dec 15) / Q4 (Dec 16–Mar 15) / Q5 (Mar 16–Mar 31)
- Mismatch between Table F total and BFLA/Schedule SI causes validation error

**Section 54F deduction:**
Only if LTCG proceeds reinvested in residential house property — leave 0 otherwise.

---

## Schedule VI-A — Deductions

**New Regime:** Almost all deductions zero. Only 80CCD(2) (employer NPS) is valid.
**Old Regime:** 80C (up to ₹1.5L), 80D, 80G, 80E, 80TTA/80TTB, HRA (in Schedule S) etc.

Leave blank/zero for any section that doesn't apply. Don't enter placeholder values.

---

## Schedule CYLA / BFLA / CFL

All three are auto-computed from other schedules. No manual entry needed unless you have:
- Prior year capital losses brought forward (Schedule BFLA)
- Current year losses to carry forward (Schedule CFL)

For most salaried individuals with only positive income, these will all show zeros. Just confirm and proceed.

---

## Schedule SI — Special Rate Income

Auto-populated from Schedule CG. Shows:
- Section 111A income (STCG, 20%)
- Section 112A income (LTCG above ₹1.25L, 12.5%)

If showing zero despite capital gains being entered, re-confirm Schedule CG and check Table F quarterly breakup.

---

## Tax Paid (Schedule TP)

**Pre-filled from AIS/26AS:**
- TDS from salary (TDS1): from employer, matches Form 16
- TDS on other income (TDS2): from banks (if any TDS deducted on FD interest)

**Manual entry needed:**
- Self-Assessment Tax (Challan 280): BSR code + serial number + date + amount
- Advance Tax (if paid): same fields

**Order:** Pay Challan 280 FIRST, then enter details here. Portal verifies challan against bank records.

---

## Part B-TTI — Final Tax Liability

Auto-computed. Verify:
- Tax on total income (slab computation)
- Tax on special rate income (STCG/LTCG)
- Surcharge (if applicable, income >₹50L)
- Health & Education Cess (4%)
- Rebate u/s 87A (if applicable)
- Less: TDS (from Schedule TP)
- Less: Foreign Tax Credit (from Schedule TR)
- Net tax payable or refund due

Any refund goes to pre-validated bank account on file with IT portal (verify under Profile → My Bank Accounts).
