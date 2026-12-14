# Britannia Industries | Integrated Financial Model, DCF Valuation & Equity Research

**Excel financial modelling · Three-statement forecast · FCFF DCF · Relative valuation · Equity research**

> An independent, educational portfolio project analysing Britannia Industries Limited (NSE: BRITANNIA). The workbook combines an integrated three-statement model with a discounted cash flow valuation, scenario analysis and a supporting equity research report.

## Project at a glance

| Component | Coverage |
|---|---|
| Historical financials | FY23A–FY26A, consolidated |
| Forecast period | FY27E–FY31E |
| Currency | ₹ crore, except per-share data and multiples |
| Financial model | 13 worksheets, including 3 linked statements |
| Model integrity | 10 automated checks; workbook reports **ALL CHECKS PASS** in the Base scenario |
| Valuation | FCFF DCF, extended DCF cross-check, peer P/E and EV/EBITDA cross-check |
| Scenarios | Base, Bull and Bear |
| Research report | 7-page equity research report, dated 14 December 2026 |

## Deliverables

- **[Integrated financial model and DCF valuation (Excel)](model/Britannia_DCF_Valuation_Model.xlsx)**
- **[Equity research report (PDF)](research-report/Britannia_Equity_Research_Report.pdf)**

## Project previews

### Equity research report – cover and investment thesis

![Equity research report cover](previews/report-cover-1.png)

### DCF valuation and scenario analysis

![Valuation and scenarios](previews/valuation-and-scenarios-4.png)

*These preview images are rendered from the accompanying equity research report. The Excel workbook contains the underlying model and calculations.*

## 1. Model architecture

The Excel workbook contains 13 worksheets:

| Worksheet | Purpose |
|---|---|
| `Cover` | Workbook guide, scope, sources and model conventions |
| `Summary` | Key operating metrics, DCF outputs, valuation and charts |
| `DCF` | FCFF forecast, WACC, terminal value, equity bridge, implied price, reverse DCF and sensitivity tables |
| `Valuation_Summary` | Peer P/E, EV/EBITDA cross-check, target-price reconciliation and rating framework |
| `Assumptions` | Forecast drivers and Base/Bull/Bear scenario selector (cell `C5`) |
| `Hist_Data` | Audited consolidated historical financial inputs for FY23–FY26 |
| `Schedules` | Fixed assets, working capital, debt and leases, cash and treasury investments, equity-accounted investments, reserves and dividends |
| `Income_Statement` | Historical and forecast income statement |
| `Balance_Sheet` | Historical and forecast balance sheet |
| `Cash_Flow` | Historical and forecast cash flow statement |
| `Ratios` | Growth, profitability, returns, leverage and working-capital metrics |
| `Checks` | Ten automated historical and forecast integrity checks |
| `Review_Log` | Record of model review points and how they were addressed |

## 2. Modelling methodology

### 2.1 Historical financial analysis

The model uses consolidated historical financial information for FY23–FY26. Historical revenue, operating costs, profitability, balance-sheet balances and cash-flow items are organised in `Hist_Data` and linked into the three financial statements. The workbook's review log records the historical reconciliation work and key data limitations. FY22 is excluded because it was not verified for this version.

### 2.2 Revenue and operating forecast

Revenue is forecast using volume and price/mix growth assumptions:

\[\text{Revenue}_t = \text{Revenue}_{t-1}\times(1+\text{Volume Growth}_t)\times(1+\text{Price/Mix Growth}_t)\]

Materials costs and employee/other operating expenses are forecast using revenue-linked assumptions. EBITDA and EBITDA margin are then calculated from the forecast operating statement.

### 2.3 Supporting schedules

The schedules build the forecast balance sheet and cash flow drivers:

- **Fixed assets:** opening net block, capital expenditure, depreciation and other movements.
- **Working capital:** inventories, receivables, payables, other operating assets and other operating liabilities, each with a separate driver and cash-flow impact.
- **Debt and leases:** opening balances, borrowings/repayments, lease movements and financing costs.
- **Cash and treasury:** cash and bank balances are distinguished from treasury investments and deposits; strategic equity-accounted investments are tracked separately.
- **Equity and distributions:** reserves roll-forward and dividend assumptions.

### 2.4 Three-statement integration

The Income Statement, Balance Sheet and Cash Flow Statement are linked through formulas and supporting schedules. Profit after tax feeds into reserves; depreciation is added back in operating cash flow; capital expenditure feeds fixed assets and investing cash flow; working-capital movements feed operating cash flow; and financing activity updates debt, leases, cash and equity balances.

The forecast cash and bank balance is the balancing asset in the model. The workbook documentation states that the model does not use a revolver or an arbitrary cash plug.

### 2.5 Scenario analysis

The scenario selector is in `Assumptions!C5` (1 = Base, 2 = Bull, 3 = Bear). The scenario selection flows through the operating forecast and DCF.

| Driver adjustment vs Base | Bull | Bear |
|---|---:|---:|
| Volume growth | +2.0 percentage points | −3.0 percentage points |
| Materials cost as % of revenue | −0.5 percentage points | +0.7 percentage points |

### 2.6 FCFF DCF valuation

The DCF uses Free Cash Flow to Firm from the operating forecast:

\[\text{FCFF}=\text{EBIT}\times(1-\text{Operating Tax Rate})+\text{D\&A}-\text{CapEx}-\Delta\text{NWC}\]

The primary DCF method discounts the explicit FY27E–FY31E FCFF forecast using WACC and calculates terminal value using the Gordon Growth formula:

\[\text{Terminal Value}_{FY31}=\frac{\text{FCFF}_{FY31}\times(1+g)}{\text{WACC}-g}\]

Present value of forecast FCFF and terminal value are combined to calculate enterprise value. The equity bridge then adjusts for cash, treasury investments, strategic investments, debt, leases and non-controlling interests before deriving implied value per share. The workbook also includes an extended growth-fade DCF cross-check, reverse DCF and WACC-versus-terminal-growth sensitivity tables.

### 2.7 Relative valuation and target-price framework

The `Valuation_Summary` worksheet includes peer P/E analysis, an EV/EBITDA cross-check and a weighted reconciliation to a 12-month target value. The report explains that peer EV/EBITDA data was unavailable from the sources used; therefore, the EV/EBITDA cross-check is anchored to Britannia's own trading multiple and receives the lowest weight. Rating thresholds are defined in advance in the model.

## 3. Selected outputs (Base Case)

The following are outputs shown in the supplied model and research report. They are scenario- and assumption-dependent, not forecasts or guarantees.

| Metric | Model / report output |
|---|---:|
| FY31E revenue | ₹29,945 crore |
| FY26A–FY31E revenue CAGR | 9.4% |
| WACC | 11.09% |
| Terminal growth rate | 6.0% |
| FCFF DCF value per share (Method A) | ₹2,564 |
| Extended DCF cross-check (Method B) | ₹2,493 |
| Blended 12-month target value | ₹4,353 |
| Reference market price (11-Dec-2026 close) | ₹4,959 |
| Model's rule-based rating | HOLD |

The DCF output is particularly sensitive to discount-rate and terminal-growth assumptions: the report notes that approximately 80% of Method A enterprise value comes from the present value of terminal value. The sensitivity tables and reverse DCF are included to make this dependency visible.

## 4. Model validation

The `Checks` worksheet contains ten automated checks covering:

1. Balance sheet balances across historical and forecast years.
2. Historical model assets and liabilities reconcile to reported totals.
3. Historical CFO, CFI and CFF reconcile to reported cash-flow totals.
4. Historical opening cash plus net cash flow reconciles to closing cash.
5. Historical PBT and net profit reconcile to reported figures.
6. Forecast cash flow reconciles through an independent balance-sheet movement route.
7. Forecast reserves roll forward from PAT and dividends.
8. Forecast cash and bank balances remain above the model minimum.
9. Forecast borrowings and leases do not become negative.
10. Forecast net block rolls forward from opening balance, capex and depreciation.

The supplied workbook currently displays **ALL CHECKS PASS** for the active Base Case. Its check rows also show the historical and forecast checks passing in their applicable periods. Re-run the checks after changing assumptions or editing formulas.

## 5. Data sources, assumptions and limitations

- Historical financials: Britannia audited consolidated financial results and filings for FY23–FY26, as documented in the workbook's `Cover`, `Hist_Data` and `Review_Log` worksheets.
- Market data and listed peer data: Screener.in snapshots referenced in the report, with market data dated 11 December 2026.
- Quarterly operating context and industry information: sources described in the equity research report.
- WACC inputs include analyst assumptions for beta (0.70) and equity risk premium (5.5%); these are not presented as company-reported facts.
- Peer EV/EBITDA data was not available from the sources used; the EV/EBITDA cross-check is consequently based on Britannia's own trading multiple and carries a low weight.
- The report identifies certain industry/share data and operating metrics as third-party estimates or unverified inputs. Refer to the report and workbook source notes before relying on them.
- Forecasts depend on assumptions and modelling judgement. Actual results may differ materially.

## 6. How to use the workbook

1. Download and open `Britannia_DCF_Valuation_Model.xlsx` in Microsoft Excel.
2. Start with `Cover` for the workbook guide and conventions.
3. Review `Summary` for key financial and valuation outputs.
4. Change the scenario selector in `Assumptions!C5` to Base (1), Bull (2) or Bear (3).
5. Review the linked financial statements, schedules, ratios and DCF outputs.
6. Open `Checks` and confirm the model status after changing assumptions.
7. Read the accompanying PDF for the investment thesis, valuation discussion, sensitivities, risks and conclusion.

## Skills demonstrated

- Integrated three-statement financial modelling
- Historical financial statement analysis and reconciliation
- Revenue, cost, working-capital and fixed-asset forecasting
- FCFF discounted cash flow valuation
- WACC and terminal-value analysis
- Reverse DCF and sensitivity analysis
- Comparable-company and relative valuation
- Scenario analysis and model integrity testing
- Equity research writing and investment thesis development

## Disclaimer

This is an independent educational portfolio project and is not investment advice, a recommendation to buy or sell securities, or a research publication issued by Britannia Industries. The valuation, target price and rating are the author's analytical outputs based on assumptions and information available for the report date. They may be incorrect or become outdated. Verify all source data and calculations independently before making any financial decision. The project is not affiliated with or endorsed by Britannia Industries Limited.

---

**Project files:** Excel financial model and supporting equity research report.
