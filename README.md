# Theory of Interest Financial Mathematics Portfolio (`APM1132`)

**Author:** Rachelle Erika D. Borja  
**Program:** BS Applied Mathematics, Specialization in Mathematical Finance — Far Eastern University (Manila)  
**Workbook:** `Borja_Theory of Interest_Portfolio.xlsx`  
**Contact:** borja.rachelle.erika@gmail.com | [GitHub](https://github.com/rakellee)

---

## Overview

This repository houses a **14-sheet Excel workbook** (`Portfolio Overview` + 13 interactive calculator modules) developed for **Theory of Interest (`APM1132`)**. Across **35 worked problems**, **116 editable numeric inputs**, and **592 live formulas**, each module pairs closed-form actuarial equations with dynamic algebraic substitution strings and built-in Excel verification functions (`PV`, `FV`, `PMT`, `NPER`, `LN`, `EXP`, and `INT`).

---

## Workbook Structure

| Module | Worksheet Name | Problems | Core Topics |
| :--- | :--- | :---: | :--- |
| **Overview** | `Portfolio Overview` | — | Title banner, modeling color legend, and module index (I–XIII) |
| **I** | `1. Accumulation & Amount` | 2 | Linear amount function $A(t)$, linear accumulation function $a(t)$, and growth factor |
| **II** | `2. Simple, Compound & Discount` | 2 | Simple vs. compound FV comparison and interest-to-discount rate conversion |
| **III** | `3. Present & Future Value` | 2 | Simple vs. compound FV and PV comparisons |
| **IV** | `4. Interest Measures` | 3 | Nominal rates $i^{(m)}$, annual effective rate $i$, force of interest $\delta$, and continuous discounting |
| **V** | `5. Unknown Time` | 3 | Investment horizon under annual compound, nominal monthly, and constant force of interest |
| **VI** | `6. Annuity Values` | 2 | Basic annuities-immediate and annuities-due (PV/AV), and level sinking-fund deposits |
| **VII** | `7. Current Value & Perpetuities` | 3 | Intermediate current annuity value ($t = k$), perpetuities-immediate/due, and deferred perpetuities |
| **VIII** | `8. Annuities Payable` | 3 | Mismatched payment ($p$) and compounding ($m$) frequencies, and biennial payments |
| **IX** | `9. Continuous Annuities` | 3 | Continuous level annuities, continuous perpetuities, and deferred continuous cash-flow streams |
| **X** | `10. Varying Annuities` | 3 | Arithmetic increasing annuities (immediate and due) and geometric increasing annuities |
| **XI** | `11. Loan & Balances` | 3 | Prospective vs. retrospective balances, unknown loan term (drop/balloon payments), and monthly paydown |
| **XII** | `12. Amortization & Sinking Fund` | 3 | Level-payment loans, interest/principal decomposition of payment $k$, and sinking-fund net loan |
| **XIII** | `13. Bonds & Stocks` | 3 | Quarterly bond coupon cash flows, stock capital gain/HPR/dividend yield, and security classification |

---

## Modeling Conventions & Excel Functions

* **Blue text / light-blue fill (`Column D`):** Hardcoded, editable problem variables
* **Black text / white fill (`Columns G–J`):** Live Excel formulas, dynamic substitution strings, and computed outputs
* **Green text (legend reference):** Reserved in the overview legend for cross-sheet summary links; current sheets operate as self-contained module calculators

**Excel Functions Used**
* **Financial & Verification:** `PV` (21), `FV` (20), `PMT` (15), `NPER` (4)
* **Math & Logic:** `LN` (20), `EXP` (16), `INT` (2), `IF` (2), `ABS` (2)
* **Dynamic Algebraic Display:** `TEXT()` (150 formula calls rendering live substitution steps)

---

## Repository Structure

```text
theory-of-interest-portfolio/
├── Borja_Theory of Interest_Portfolio.xlsx
├── Borja_Theory of Interest_Portfolio.pdf
└── README.md
```

---

## How to Use

1. Download `Borja_Theory of Interest_Portfolio.xlsx` and open it in Microsoft Excel.
2. Open any module worksheet (`1.` through `13.`).
3. Modify any **blue** input cell in `Column D` to automatically recompute the formula string, substitution display, computed result, and built-in Excel verification check.
4. For quick browser preview without Excel, open `Borja_Theory of Interest_Portfolio.pdf`.

---

## Planned Enhancements

* Adding dynamic period-by-period schedules for varying annuities (Module 10) and loan amortization/sinking funds (Module 12)
* Expanding Module 13 with bond pricing, yield calculations, and price-yield sensitivity analysis
* Adding embedded growth and amortization charts plus internal navigation hyperlinks and live cross-sheet summary checks on `Portfolio Overview`
* Standardizing typography to **10 pt sans-serif** body text (**14 pt Bold** Row 2 module banners) and consolidating duplicate answer columns into `Result` + `Check (Δ)`

---

## Scope & Verification

* Built for academic coursework and portfolio demonstration using `APM1132` problem sets in Philippine peso (`₱`) notation.
* Closed-form time-value equations are paired with built-in Excel financial functions (`PV`, `FV`, `PMT`, `NPER`) where applicable for cross-validation.
