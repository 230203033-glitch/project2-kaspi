# Kaspi Delivery Costs and Seller Profitability
**Data Analytics — Project 2 / Task 2**  
Abdibay ZhanTileu | [01-N]  
January–June 2026 | Educational simulation

## Business problem
Kaspi updated merchant delivery tariffs from January 1, 2026, citing rising logistics and operating expenses. The candidate cost bottleneck is the delivery fee deduction at order fulfillment. The analysis asks how direction and chargeable weight relate to modeled order contribution, not how much actual sellers lost or how margins changed from 2025.

## Process
Listing → Order → Picking and packing → Delivery / handover → **Delivery fee deduction** → Order contribution.

Potential drivers: intercity premium, chargeable weight band, low order value relative to fee, and narrow pre-delivery contribution. The first two are tested. The drivers can interact.

## Dataset
- 1,515 raw rows, 1,490 clean rows, 16 clean columns; one synthetic completed order per row.
- Official 2026 delivery tariffs + 16% VAT; all other transaction data are simulated with seed 307. Commission is assumed, not an actual Kaspi commission schedule. The model treats VAT-inclusive delivery as a nonrecoverable cash cost. `profit` means order contribution after acquisition, commission, packing and delivery costs, not accounting net profit.
- Scope: KZT 10,000–180,000, chargeable weight 0–60 kg, standard delivery, no tyres or Express. No real personal information.
- Cleaning: 15 exact duplicates removed; 5 missing costs and 5 invalid weights excluded; 5 missing categories labeled Unknown; normalize direction and convert grams to kg. No clean missing values. Exact boundary convention and assumptions in notebook.

## Hypotheses and results
| Test | H0 | H1 | Model result | Decision |
|---|---|---|---|---|
| Welch two-sided t-test | Equal mean margins (local vs intercity) | Means differ | 7.47% vs 3.96%, p=1.56725e-06 | Reject H0 |
| Pearson chi-square | Equal negative-contribution rates (light vs heavy) | Rates differ | 22.95% vs 40.32%, p=9.19936e-13 | Reject H0 |

Alpha = 0.05 per test. The p-values describe the simulation, not real seller outcomes. The differences are partly built into the official fee rules. No claim of causal identification or actual seller loss rates is justified.

## Recommendation
Validate the candidate constraint using actual anonymized merchant records. Test an order contribution dashboard, verify weight bands and pilot changes in fulfillment or pricing with a comparison group. Track conversion and contribution before scaling.

## Files
- `data_raw.csv`: generated source records with intentionally introduced data-quality issues.
- `data_clean.csv`: cleaned and calculated data.
- `analysis.ipynb`: executable generation, cleaning, testing and charts, with saved outputs.
- `data_note.pdf`: one-page source, dictionary and limitations note.
- `data_dictionary.csv`: full machine-readable dictionary of clean columns.
- `memo.pdf`: one-page decision memo.
- `results.json`: computed outputs and cleaning audit.
- `requirements.txt`: Python dependencies.

## Reproduce
Open `analysis.ipynb` in Jupyter or Google Colab and run all cells from top to bottom. It generates both CSVs and results.json in the working folder with seed 307. The notebook contains the prespecified hypotheses before the code and all test outputs. No private dataset needed. Review the code and explain each assumption before submission.

## Public evidence
All links accessed 13 December 2026. No external transaction file was downloaded.
- [Kaspi contract: exact tariff schedule](https://guide.kaspi.kz/partner/ru/shop/documents/Informatsiya-o-stoimosti-uslug-k-dogovoru-s-Kaspi-Magazinom-Kaspi-Dostavka-2026)
- [Kaspi Guide: reason for tariff changes](https://guide.kaspi.kz/partner/ru/shop/delivery/shipping/q4440)
- [Finratings: delivery tariff increase](https://finratings.kz/news/9941-kaspi-dostavka-stanet-dorozhe-kogo-zatronut-novye-tarify-s-2026-goda/)
- [Government VAT guidance](https://www.gov.kz/situations/817/1719?lang=en)
- [Kaspi FY2025 annual report (SEC)](https://www.sec.gov/Archives/edgar/data/1985487/000198548726000008/kspi-20251231.htm)

The first and fourth sources supply the numerical inputs. The second and third document the tariff change and cost pressure; the fifth establishes marketplace delivery context. No source establishes the actual loss proportions reported by the simulation.
