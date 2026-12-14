# Solar project finance model: 50 MWp plant near Lahore, Pakistan

An Excel project finance model for a utility-scale solar plant in Punjab. It estimates the plant's output, cost of electricity (LCOE), project and equity returns and CO2 savings, sizes the debt from the cash flows, and compares a bank loan with a green bond.

**File:** `Solar project finance model - Lahore 50 MWp.xlsx`. Every result is a live formula: change any blue input on the *Inputs* sheet and the whole model updates.

## Question
Can a 50 MWp solar plant near Lahore earn its cost of capital at the tariffs recently approved for solar projects in Pakistan, and can green-bond financing improve the returns?

## Model structure
| Sheet | What it does |
|---|---|
| Summary | Key results, bank loan vs green bond, CO2 avoided, model checks, chart |
| Inputs | All assumptions with sources (blue = editable) |
| Cash flow | 25-year operating cash flows, project NPV and IRR, LCOE, CO2 avoided |
| Debt | Debt sized by a 1.30x DSCR (sculpted repayment), capped at 80% gearing; equity IRR for both financing options |
| Sensitivity | Project NPV by tariff and capex; LCOE by solar yield and capex |

## Key inputs and sources
| Input | Value | Source |
|---|---|---|
| Capex | USD 600/kW | IRENA *Renewable Power Generation Costs in 2025*: global solar PV installed cost USD 667/kW; India below average |
| Solar yield | 1,459.4 kWh/kWp/year | Global Solar Atlas (World Bank / Solargis), PVOUT for Lahore |
| O&M, insurance, degradation | USD 12,500/MW/yr; 0.5% of capex; 0.45%/yr | NEPRA tariff determination, 15 MWp Gharo Newgen solar project |
| Tariff | 4.20 US cents/kWh, flat | NEPRA-approved levelised tariff for that 15 MWp solar project (4.1988 cents) |
| Discount rate / equity hurdle | 10% / 15% (USD) | Assumptions |
| Bank loan / green bond | 8.0%, 15 yrs / 7.25%, 18 yrs | Assumptions |
| Grid emission factor | 0.594 tCO2/MWh | IFI Harmonized Grid Emission Factors v2.0, Pakistan |

## Results
| Measure | Result |
|---|---|
| Total capex | USD 30.0 million |
| Energy, year 1 | 72,240 MWh (capacity factor 16.5%) |
| LCOE | 6.03 US cents/kWh |
| Tariff | 4.20 US cents/kWh |
| Project NPV at 10% | USD -11.6 million |
| Project IRR | 4.1% |
| CO2 avoided | 42,911 t in year 1; 1.02 million t over 25 years |

| Financing | Bank loan | Green bond |
|---|---|---|
| Debt | USD 13.8 million | USD 15.6 million |
| Gearing | 46% | 52% |
| Equity | USD 16.2 million | USD 14.4 million |
| Equity IRR | 2.3% | 1.9% |
| Equity NPV at 15% hurdle | USD -12.3 million | USD -10.9 million |
| Minimum DSCR | 1.30x | 1.30x |

![Cash flow vs debt service](cash_flow_vs_debt_service.png)

## Key findings
1. **At the approved tariff, the plant does not earn its cost of capital.** The LCOE is 6.03 cents/kWh against a tariff of 4.20 cents, so the project NPV is about USD -11.6 million and the project IRR (4.1%) is far below the 10% discount rate. The 4.2-cent tariff was set for a site in Sindh producing about 2,000 kWh/kWp; Lahore produces 1,459 kWh/kWp (Global Solar Atlas), about 27% less, so each unit costs more.
2. **What would make it work.** The sensitivity tables show the plant needs a tariff of about 6.0 cents at USD 600/kW. At USD 500/kW it breaks even at about 5.2 cents. A sunnier site (about 1,600 kWh/kWp) with USD 500/kW capex would bring the LCOE down to about 4.7 cents, close to the approved tariff.
3. **Lenders limit the debt.** Because cash flows are thin, the 1.30x DSCR test allows only USD 13.8 million of bank debt (46% gearing), well below the 80% that tariff rules assume. Sponsors would have to put in more equity.
4. **A green bond helps, but cannot fix the tariff.** Its lower coupon and longer tenor raise debt capacity by USD 1.9 million, cut the equity needed and improve equity NPV by USD 1.5 million. But equity IRR falls slightly (2.3% to 1.9%), because the project return (4.1%) is below the cost of debt: extra borrowing lowers returns when the project earns less than it pays.
5. **Climate value.** The plant avoids about 43,000 tCO2 a year, or about USD 30 of capex per tonne avoided over its life. That is the case for concessional or blended climate finance in Punjab: the public benefit is large, but the private return at current tariffs is too low.

## Limitations
The model uses annual periods, assumes construction is complete at year 0 (no interest during construction), ignores working capital and currency risk (USD tariff and debt), and uses a flat tariff rather than NEPRA's front-loaded tariff structure. All financing terms are assumptions for comparison.

## Author
Ayesha Noor, BBA (Banking & Finance), University of the Punjab
