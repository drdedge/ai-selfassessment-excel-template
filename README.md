# UK Self Assessment 2025–26 (Excel model)

**Status:** active

This workbook is a simple, **conceptual** estimator for an individual's UK **Self Assessment position for the 2025/26 tax year**.  
It helps you pull together a few common income types (employment, savings interest, dividends) plus **capital gains** and **pension (SIPP) contributions**, and then shows an estimated **tax due / refund** position after PAYE.

> **Important:** This is a planning and sense‑check tool — not tax advice. UK tax can be situation‑specific. Always sanity‑check against HMRC guidance and your own records.

---

## What this model does

At a high level, the model:

- Adds up your **taxable income** for the year (from the *Inputs* sheet).
- Applies the key UK tax rules and allowances for 2025/26 (from the *Assumptions* sheet).
- Estimates:
  - **Income tax** across employment (non‑savings), savings interest, and dividends
  - **Capital Gains Tax (CGT)** on chargeable gains after losses and the annual exemption
  - **SIPP tax relief** (basic rate relief already in the pension + additional relief via Self Assessment)
- Compares your total liability with **PAYE already deducted** to show an estimated **net amount payable or refundable**.

---

## How it works (conceptually)

Think of the workbook as a pipeline:

1. **Inputs**  
   You enter (or paste) your figures: salary, PAYE, interest, dividends, gains, pension contributions, and any carry‑forwards.

2. **Assumptions**  
   The model uses a set of UK tax year parameters (allowances, thresholds, and rates).  
   These are centralised so you don't have to hunt for them across the file.

3. **Calculation sheets**  
   Separate sheets do the "math" for each category (employment, interest, dividends, pensions, CGT).  
   A single **Income Tax engine** brings employment + interest + dividends together so banding/allowances are applied consistently.

4. **Summary**  
   The *Summary* sheet is the front page: it shows totals, tax breakdown, SIPP relief, and your net position.

---

## Workbook map

| Sheet | What it's for | Typical user action |
|---|---|---|
| **Summary** | The "dashboard" view: income overview, tax by category, pension relief, net payable/refund | **Read-only** (where you review results) |
| **Inputs** | The only place you normally type numbers: income, deductions, gains, pension contributions, carry‑forwards | **Fill this in** |
| **Assumptions** | UK 2025/26 allowances, thresholds, and rates (with source links) | Usually **leave as-is**; update only if rules change |
| **Tax_Calc** | The core income tax logic (applies allowances and bands; reflects SIPP impact) | Read-only (for transparency / troubleshooting) |
| **Employment_Calc** | Combines employment items (salary, benefits, other employment income) and pulls PAYE | Read-only |
| **Interest_Calc** | Summarises savings interest and shows what's taxable vs tax‑free allowances | Read-only |
| **Dividend_Calc** | Summarises dividends and shows taxable amount after dividend allowance | Read-only |
| **CGT_Calc** | Calculates chargeable gain and CGT liability after losses/exemption | Read-only (unless extending) |
| **Pension_Calc** | SIPP relief summary + annual allowance headroom tracking (incl. carry forward) | Read-only (except if you extend logic) |

---

## What you need to input

Everything is entered on **Inputs**. The layout is grouped into sections.

### Employment (from P60 / P11D)
Enter your employment figures for the tax year, typically from:
- **P60** (salary, PAYE tax deducted, NI paid)
- **P11D** (benefits in kind)
- Any other taxable employment income

**Tip:** The input grid is monthly, but it's fine to put the full‑year value in a single month — the model works off the annual totals.

### Savings interest (by account)
Enter **gross interest received** (or credited) for each account you want to track.  
The model then applies the relevant 0% amounts (where applicable) and taxes the remainder based on your band.

### Dividends (by holding)
Enter **gross dividends received**.  
These are aggregated and taxed after the dividend allowance, using the appropriate dividend rates for your band.

### Capital gains (summary, not per disposal)
Enter your year's gains/losses at a high level (for example using a broker CGT report):
- Share disposal gains
- Share disposal losses
- Property gains
- Other asset gains

You also enter:
- **CGT losses brought forward** — the model provides a year-by-year tracker (2019/20 to 2024/25) with "Losses B/F" and "Used" columns

The model uses these figures to compute a **net gain/loss for the year**, applies available losses and the annual exemption, then estimates CGT.

### SIPP contributions (net paid)
Enter what **you actually paid out of pocket** into your SIPP(s) (net contributions).  
The model will:
- Convert net to a gross contribution using a **1.25× gross-up factor** (reflecting the 20% basic rate relief added to your pension by the provider)
- Estimate any **additional relief via Self Assessment** based on your overall income position

### Employer pension contributions (including salary sacrifice)
Enter employer contributions for the year. This includes **salary sacrifice** amounts, which are technically employer contributions (made before you receive the salary).

These are used for the **annual allowance headroom** calculation — tracking total pension contributions against the available allowance. Salary sacrifice doesn't involve relief-at-source mechanics, so the model just needs the total to calculate headroom correctly.

### Pension annual allowance carry forward
If you have unused annual allowance you can carry forward, enter:
- The prior years' allowances and how much was used

The model then estimates how much headroom remains for the current year, based on:
- Current year allowance (from Assumptions)
- Plus carry forward
- Less employer contributions (including salary sacrifice)
- Less your gross personal contributions

---

## What outputs you get

Start with **Summary**. Key outputs include:

- **Income overview**: gross income, tax already paid (PAYE), estimated tax liability, and net due/(refund) by category
- **Total tax due**: income tax (employment + interest + dividends) plus CGT
- **Net Self Assessment position**: total liability minus PAYE already paid
- **Taxpayer band** (after considering SIPP effects)
- **Pension relief view**:
  - Net contributions you paid
  - Basic rate relief added into the pension
  - Estimated additional relief via Self Assessment
  - Effective net cost after the SA rebate
- **Pension headroom**: how much more you can contribute (net) before hitting the modelled annual allowance limit
- **Capital gains summary**: gross gains, losses used, annual exemption used, chargeable gain, and CGT liability

> **TODO:** The `NET PAYABLE/(REFUND)` output currently shows positive numbers as amounts owed and negative numbers as refunds due. Consider adding conditional formatting (e.g. green for refunds, red for amounts owed) or explicit labels like "(REFUND)" to make interpretation clearer for users.

---

## Tax aspects that are covered

This model explicitly considers:

### Income tax (employment + interest + dividends)
- **Personal Allowance**, including **tapering for higher adjusted net income**
- **Income tax bands/rates** (rest‑of‑UK style setup)
- The standard ordering of income types so allowances and bands are applied consistently:
  - employment/non‑savings income
  - then savings interest
  - then dividends

### Savings interest
- **Starting rate for savings** (0% band where applicable)
- **Personal Savings Allowance (PSA)** driven by your taxpayer band

### Dividends
- **Dividend allowance** (0% on the first slice)
- Dividend tax rates by band (basic / higher / additional)

### SIPP (personal) contributions
- **Relief at source** treatment: net paid vs gross contribution (using a 1.25× gross-up factor stored in Assumptions)
- **Band extension** effects (where personal contributions widen the relevant rate bands)
- **Adjusted net income** reduction effect (which can interact with the Personal Allowance taper)
- An estimated **Self Assessment rebate** representing "additional relief" beyond basic rate

### Capital Gains Tax (CGT)
- **Annual exemption**
- **Current year losses** and **losses brought forward**
- Splitting chargeable gains between **lower vs higher CGT rates** based on your remaining basic rate band after income tax is applied

> The exact numeric rates/thresholds used are stored on **Assumptions** so they can be reviewed or updated.

---

## Not covered / important limitations

The workbook is intentionally streamlined. It does **not** currently model everything that can appear in a real Self Assessment calculation, for example:

- Scottish income tax rates / special regional cases
- Self‑employment income, rental income, partnership income, foreign income, etc.
- Student loan repayments
- High Income Child Benefit Charge
- Marriage Allowance, Blind Person's Allowance, other reliefs/adjustments
- Gift Aid and other band‑extending reliefs (unless you adapt the model)
- Pension annual allowance **tapering** and **MPAA** (assumptions exist, but the current calculations do not apply them)
- NI is captured as an input for reference, but **NI is not added to / netted into the Self Assessment tax due** on Summary

### CGT: Different rate scenarios

The model uses a single pair of CGT rates (18% lower / 24% higher) for all assets. This does **not** cover:

- **Business Asset Disposal Relief (BADR)**: 14% rate for 2025/26 on qualifying business/share disposals up to £1m lifetime limit
- **Investors' Relief**: 14% rate for 2025/26 on qualifying unlisted trading company shares
- **Carried interest**: 32% rate from April 2025 for investment fund managers
- **Employee Ownership Trust (EOT) disposals**: 0% on qualifying gains

> **TODO:** To support different CGT rate scenarios, add an input field for "BADR-qualifying gains" (or similar) with a separate rate lookup. The CGT_Calc sheet would then split chargeable gains between standard-rate and relief-rate pools, applying the appropriate rates to each before summing to total CGT liability.

### CGT: Loss ordering rules

The model pools all brought-forward losses into a single total. HMRC requires losses to be applied in a specific order: current-year losses first, then brought-forward losses in chronological order (oldest first), and only enough brought-forward losses to reduce gains to the annual exemption — not below it.

> **TODO:** To fix this, modify CGT_Calc to apply losses in strict FIFO order by year, stopping once chargeable gain reaches £3,000 (the AEA). This would require iterating through the year-by-year loss table rather than summing to a single pool.

Use the model as a structured checklist and estimator, and extend it if your situation needs more complexity.

---

## Recommended way to use it

1. Go to **Inputs** and enter your figures (monthly or as annual totals placed into a month).
2. Review **Summary** for headline outputs (tax due, net payable/refund, pension relief).
3. If something looks off, use the category sheets (**Employment_Calc**, **Interest_Calc**, **Dividend_Calc**, **CGT_Calc**, **Pension_Calc**) to see the breakdown.
4. Only change **Assumptions** if you intentionally want to update the tax‑year parameters.

---

## Disclaimer

This workbook is provided for general information and planning only. It may not reflect your full circumstances and does not replace professional advice or HMRC guidance. Always use your official tax documents and (if needed) consult a qualified tax professional.
