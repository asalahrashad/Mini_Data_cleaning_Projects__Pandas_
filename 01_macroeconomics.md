# Domain 01: Macroeconomics (`DOM-01`)

**Group:** Group A — Economic Core  
**Authoritative Ownership:** National Accounts (GDP/GNI, Production & Expenditure Approaches), Consumer/Producer Prices & Inflation, Labor Market & Demographics, Potential Output & Business Cycle Indicators.  
**Target Jurisdiction:** Egypt (Primary) with Global/Regional Peer Reference Benchmarks.

---

## Stage 1 — Domain Definition

### A. Domain Purpose
- **What this domain represents:** The aggregate real-economy engine of the nation—how total output, value added, income, aggregate demand, price levels, employment, capital accumulation, and demographic trends evolve over time.
- **Why the platform needs it:** Macroeconomics provides the essential denominator (`Nominal GDP`) for fiscal, debt, and external vulnerability ratios, the real growth anchor for revenue and corporate demand projections, and the inflation/labor-slack signals that govern monetary policy and social stability.
- **What decisions it supports:** Growth-vs-stabilization trade-offs, monetary tightening/easing calibration, fiscal consolidation pacing, wage/social safety net indexing, and medium-term potential growth reform prioritization.
- **What economic questions it helps answer:** What is driving current real GDP growth (consumption vs. net exports vs. investment, or Suez Canal/extractive drags vs. tourism/ICT expansion)? Are price pressures broad-based (core/demand-pull) or concentrated in food/administered energy shocks? How tight or slack is the labor market?

### B. Subdomains
| Subdomain ID | Subdomain Name | Scope & Information Belonging to It | Why Necessary | Key Concepts |
|---|---|---|---|---|
| `SUB-01.1` | **National Accounts & Aggregate Demand** | Production-side GDP by ISIC sector (factor cost/basic prices), expenditure-side GDP ($C, G, I, X, M$), GNI, disposable income, regional/governorate GDP | Separates supply-side sectoral resilience from demand-side imbalances (consumption vs. investment/net exports) | Nominal vs. Real, Constant Base Year (`2021/22`), Chain vs. Fixed Base, Net Exports, Statistical Discrepancy |
| `SUB-01.2` | **Prices & Inflation Dynamics** | Headline CPI (Urban, Rural, National), COICOP sub-indices (food, housing/utilities, transport), CBE Core CPI, Wholesale/Producer Price Index (PPI), GDP Deflator | Distinguishes relative price shocks (subsidy/FX pass-through, food supply) from persistent underlying inflation | Base Period (`2018/19=100`), Basket Weights (`2017/18 HIECS`), Exclusion Core vs. Headline, MoM vs. YoY vs. Annual Average |
| `SUB-01.3` | **Labor Market & Wages** | Labor force participation rate, employment by sector/formality/gender/youth, unemployment rate, nominal & real wages, labor productivity | Tracks social absorption of Egypt's demographic growth and labor-cost inflation pressures | Working-Age Population (15+), Informal Employment, Underemployment, Unit Labor Cost |
| `SUB-01.4` | **Demographics & Household Welfare** | Resident total population, age structure, urbanization, household income/expenditure distribution (HIECS), poverty headcount | Anchors per-capita output, food demand, dependency ratios, and subsidy targeting thresholds | De facto vs. De jure population, Dependency Ratio, Gini/Quintile consumption |
| `SUB-01.5` | **Potential Output, Capital Stock & Business Cycle** | Gross Fixed Capital Formation (public vs. private), Capacity Utilization proxies, PMI (non-oil private sector), Output Gap estimates, TFP | Separates cyclical demand slowdowns from structural supply constraints | Stock vs. Flow (Capital Stock vs. GFCF), Potential GDP, Output Gap, Leading vs. Coincident Indicators |

### C. Essential Economic Concepts
- **Stock vs. Flow:** Population and Productive Capital Stock are *stocks* measured at a point in time; GDP, GFCF, Household Consumption, and Net Exports are *flows* accumulated over a quarter or year.
- **Nominal vs. Real:** Nominal GDP uses current-period EGP prices (inflated by price spikes/devaluation, which mechanically shrinks Nominal-GDP ratios like Debt/GDP during high inflation); Real GDP removes price changes using MPED's constant `2021/2022` base year.
- **Gross vs. Net:** *Gross* Domestic Product / *Gross* Fixed Capital Formation includes capital depreciation (consumption of fixed capital); *Net* concepts deduct depreciation; *GDP* measures geographic production inside Egypt, while *GNI* adds net primary income from abroad (critical when external interest outflows and profit repatriations rise).
- **Actual vs. Preliminary vs. Estimate vs. Forecast:** Quarterly MPED GDP begins as *Preliminary*, undergoes *Revision* upon annual final accounts and IMF/national re-benchmarking, whereas Output Gap and TFP are inherently *Estimates* (unobservable model constructs), and WEO/MPED forward projections are *Forecasts*.
- **Level vs. Rate:** CPI *index level* (e.g., `245.2`) vs. MoM/YoY inflation *rate* (`%`); GDP *level* vs. YoY real growth *rate* (`%`). Confusing YoY disinflation (falling rate) with falling price levels (deflation) is a critical analytical trap.
- **Fiscal Year vs. Calendar Year:** Official Egyptian National Accounts (MPED) and HIECS run on **Fiscal Year (July 1 – June 30)** (`FY YYYY/YYYY+1`), whereas international databases (IMF WEO, World Bank WDI) primarily tabulate **Calendar Year (`CY`)** series. Summing Q3+Q4 of FY $t$ with Q1+Q2 of FY $t+1$ yields CY $t+1$.
- **Direct vs. Indirect Effects:** An electricity tariff or FX adjustment causes a *direct* first-round jump in CPI transport/housing indices and *indirect* second-round pass-through into core food/services via freight and margin repricing.

### D. Analytical Use Cases
1. **Inflation Attribution & Pass-Through Decomposition:** Combine CAPMAS COICOP CPI sub-indices (`IND-01-006`) with CBE Core Inflation (`IND-01-007`), FX shocks (`DOM-05`), and fuel/food administered price changes (`DOM-06`, `DOM-08`, `DOM-13`) to quantify imported vs. domestic vs. administered inflation drivers.
2. **Real Growth Quality Assessment:** Decompose quarterly MPED GDP growth (`IND-01-002`, `IND-01-003`) into private consumption, private vs. public investment, net exports, and high-FX sectors (Suez Canal, tourism, extractives, manufacturing) to evaluate growth sustainability.
3. **Nominal Deflator vs. Fiscal Ratio Distortion Check:** Compare Real GDP growth (`IND-01-002`) against the GDP Deflator (`IND-01-009`) to determine how much of a decline in Debt-to-GDP (`DOM-04`) or Fiscal Deficit-to-GDP (`DOM-02`) stems from genuine consolidation vs. inflation erosion.
4. **Labor Absorption & Productivity Diagnostic:** Cross-check GDP sectoral value added against CAPMAS Labor Force Survey employment (`IND-01-011`) to identify whether growth is occurring in job-rich sectors (manufacturing, agriculture, construction) or capital-intensive/rentier sectors (extractives, Suez Canal).

### E. Domain Boundaries
- **Belongs to `DOM-01`:** Aggregate National Accounts (GDP, GNI, expenditure/production components, deflators), CPI/PPI/Core prices, Labor force/wages/productivity, Population/HIECS demographics, aggregate GFCF, non-oil PMI, potential output estimates.
- **Belongs elsewhere (Referenced, NOT Duplicated):**
  - Government budget revenues, expenditures, and public investment project lists -> `DOM-02` (Public Finance).
  - Policy interest rates, M2/broad money, private credit -> `DOM-03` (Monetary & Banking).
  - Detailed HS merchandise trade and partner structure -> `DOM-09` (Trade) and BOP accounting -> `DOM-05` (External Sector).
  - Sub-sectoral industrial plant output -> `DOM-07`; agricultural crop tonnage -> `DOM-08`; energy physical balances -> `DOM-06`.
- **Conceptual Overlaps:** Public Investment (`DOM-01` captures aggregate GFCF public/private split in SNA; `DOM-02` owns budget execution of Chapter 6 capital expenditure); Core Inflation (`DOM-01` owns the price series; `DOM-03`/`DOM-13` consume it for monetary policy evaluation).

**Stage 1 Acceptance Checklist:** Scope bounded [x] | Subdomains non-overlapping [x] | Egypt FY/base-year distinctions explicit [x] | Multi-domain use cases defined [x].

---

## Stage 2 — Indicator & Data Requirements

### Group 1: National Accounts & Aggregate Demand (`SUB-01.1`)
| ID | Indicator / Dataset | Definition | Economic Meaning | Why Required | Analytical Usage | Indicator Type | Formula | Unit | Frequency | Reference Period | Dimensions | Data Nature | Dependencies | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `IND-01-001` | **Nominal GDP (Production & Expenditure)** | Total market value of final goods & services produced domestically at current prices | Size of nominal economy & primary macroeconomic denominator | Essential denominator for Debt/GDP, Deficit/GDP, CA/GDP | Scale ratios, nominal income tracking, fiscal base | Flow | $\sum VA_i + \text{Taxes} - \text{Subsidies} = C+I+G+(X-M)$ | EGP Million (and USD eq. derived) | Quarterly, Annual | Quarter / FY (`Jul–Jun`) / CY | Country, Sector (ISIC), Expenditure Component, Valuation | Preliminary, Revised, Actual | Core anchor for `DOM-02`, `DOM-04`, `DOM-05`, `DOM-10` | **P0** |
| `IND-01-002` | **Real GDP & Real GDP Growth Rate** | GDP valued at constant base-year prices (`2021/2022`) and period-over-period % change | Pure volume expansion net of inflation | Measures true economic expansion & recession detection | Business cycle analysis, growth decomposition, elasticity | Flow / Rate | $g_t = (Y^{\text{real}}_t / Y^{\text{real}}_{t-k} - 1)\times 100$ | EGP Million (const. `2021/22`), `%` YoY | Quarterly, Annual | Quarter / FY / CY | Country, Sector, Expenditure Component, BaseYear | Preliminary, Revised, Actual | Feeds `DOM-02` revenue elasticity, `DOM-04` DSA ($r - g$) | **P0** |
| `IND-01-003` | **Expenditure Components of GDP** | Disaggregated $C_{\text{priv}}, G_{\text{gov}}, I_{\text{GFCF}}, \Delta \text{Inv}, X, M$ (nominal & real) | Identifies demand drivers and domestic absorption vs. net external balance | Needed to verify consumption-led vs. investment/export-led growth | Contribution to GDP growth, savings-investment gap | Flow | $\text{Contrib}_j = \frac{\Delta X_j}{Y_{t-1}}$ | EGP Million, `%` GDP, `%` Growth | Quarterly, Annual | Quarter / FY | Component, Institutional Split (Public/Private for GFCF) | Preliminary, Actual | Links to `DOM-02` ($G$), `DOM-05` ($X,M$) | **P0** |
| `IND-01-004` | **Gross National Income (GNI) & Net Primary Income** | GDP plus net primary income receipts (wages, interest, dividends) from abroad | Actual income accruing to Egyptian residents after external debt/FDI outflows | Critical when external interest & profit repatriation diverge from GDP | National savings calculation, external drain assessment | Flow | $\text{GNI} = \text{GDP} + \text{NPI}$ | EGP Million / USD Million | Annual (Quarterly if available) | FY / CY | Country, Valuation | Actual, Revised | Consumes NPI from `DOM-05` | **P1** |
| `IND-01-005` | **Regional / Governorate GDP** | Annual value added disaggregated across Egypt's 27 governorates | Geographic concentration of production and regional disparities | Supports regional policy and infrastructure allocation | Regional inequality, governorate investment targeting | Flow | $\sum_{\text{gov}} VA = \text{GDP}_{\text{basic}}$ | EGP Million, `%` Share | Annual | FY | Governorate (`DIM-GEO`), Sector | Actual, Estimate | None | **P2** |

### Group 2: Prices & Inflation Dynamics (`SUB-01.2`)
| ID | Indicator / Dataset | Definition | Economic Meaning | Why Required | Analytical Usage | Indicator Type | Formula | Unit | Frequency | Reference Period | Dimensions | Data Nature | Dependencies | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `IND-01-006` | **Consumer Price Index (CPI) & Sub-Indices (Urban, Rural, National)** | Weighted Laspeyres index of retail household basket (`2018/19=100`, `2017/18` HIECS weights) | Cost of living and headline purchasing-power erosion | Primary inflation benchmark for monetary policy, real wages, deflating nominal indicators | MoM/YoY inflation, COICOP contribution breakdown (Food, Energy, Housing, Services) | Index / Rate | $\sum w_{i,0} (P_{i,t}/P_{i,0}) \times 100$ | Index (`2018/19=100`), `%` MoM, `%` YoY | Monthly | Calendar Month | Coverage (Urban/Rural/Total), COICOP Division/Group, Region | Actual | Consumed by `DOM-03`, `DOM-08`, `DOM-13` | **P0** |
| `IND-01-007` | **CBE Core Inflation Index & Rate** | Headline urban CPI excluding volatile food (fruits/vegetables) & regulated items | Persistent demand-pull and generalized underlying inflation | Separates sticky monetary inflation from temporary supply/administered shocks | Monetary policy reaction function, headline-core spread | Index / Rate | Exclusion basket re-weighted from Urban CPI | Index, `%` MoM, `%` YoY | Monthly | Calendar Month | Urban Egypt | Actual / Statistical Calc | Derived from `IND-01-006` | **P0** |
| `IND-01-008` | **Producer Price Index (PPI)** | Factory-gate / primary producer selling prices across agriculture, mining, manufacturing | Upstream pipeline cost pressures before reaching consumers | Leading indicator of CPI pass-through and industrial margin squeeze | Margin analysis, PPI-to-CPI lag estimation | Index / Rate | Weighted producer price relative | Index, `%` MoM, `%` YoY | Monthly | Calendar Month | ISIC Activity / Commodity Group | Actual | Feeds `DOM-07`, `DOM-08` | **P1** |
| `IND-01-009` | **Implicit GDP Deflator** | Ratio of Nominal GDP to Real GDP multiplied by 100 | Economy-wide price index across all domestic production (incl. investment & exports) | Needed for consistent macro deflation and checking CPI divergence | Real debt burden decomposition, terms-of-trade effects | Index / Rate | $(\text{GDP}_{\text{nom}} / \text{GDP}_{\text{real}}) \times 100$ | Index, `%` YoY | Quarterly, Annual | Quarter / FY | Sector, Expenditure | Stat Calc / Derived | Derived from `IND-01-001`, `IND-01-002` | **P0** |
| `IND-01-010` | **CPI Basket Weight Structure Dataset** | Official COICOP expenditure weights derived from HIECS | Relative household budget share of food, energy, housing, healthcare | Required to compute exact item contributions to headline inflation & analyze distributional impacts | Contribution-to-inflation identity, poverty inflation weighting | Classification / Share | $\sum w_i = 100\%$ | `%` Share | Multi-year (Survey Vintage) | Survey Year (`2017/18` etc.) | COICOP Code, Urban/Rural | Actual | Supports `IND-01-006`, `DOM-08` | **P1** |

### Group 3: Labor Market, Demographics & Cycle (`SUB-01.3`, `SUB-01.4`, `SUB-01.5`)
| ID | Indicator / Dataset | Definition | Economic Meaning | Why Required | Analytical Usage | Indicator Type | Formula | Unit | Frequency | Reference Period | Dimensions | Data Nature | Dependencies | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `IND-01-011` | **Labor Force Survey Core Indicators** | Labor Force, Employed, Unemployed, LFPR, Unemployment Rate (15–64 / 15+) | Labor market slack, demographic absorption, and structural participation gaps | Monitors social resilience and wage-push capacity | Youth/female unemployment trends, Okun-type checks, sector job shifts | Count / Rate | $UR = \text{Unemp} / \text{LaborForce} \times 100$ | Thousands, `%` | Quarterly, Annual | Calendar Quarter / Year | Gender, Age Cohort, Urban/Rural, Education, ISIC Sector | Actual, Revised | Feeds `DOM-07`, `DOM-08` | **P0** |
| `IND-01-012` | **Average Nominal & Real Wages** | Mean/median wages by public vs. private sector and economic activity | Household purchasing power and unit labor cost pressure | Determines real income compression during inflation & cost competitiveness | Real wage growth ($w - \pi$), consumption capacity | Flow / Rate | $W_{\text{real}} = W_{\text{nom}} / \text{CPI}$ | EGP/week or month, `%` | Annual (or survey) | Year / Survey Period | Sector (Public/Private), ISIC, Gender | Actual, Estimate | Links to `IND-01-006`, `DOM-02` wage bill | **P1** |
| `IND-01-013` | **Resident Population & Demographic Structure** | Total Egyptian resident population, births, deaths, age cohorts | Structural demand scale and denominator for per-capita prosperity | Required for GDP per capita, food demand scaling, dependency ratio | Per-capita GDP, labor force inflow forecasts | Stock | Cohort component balance | Persons (Thousands) | Semi-Annual / Annual | Mid-year / Jan 1 | Age Group, Gender, Governorate | Actual (Census), Estimate | Feeds `DOM-08` food demand, `DOM-02` per-capita spending | **P0** |
| `IND-01-014` | **Household Income, Expenditure & Poverty Survey (HIECS) Aggregates** | National/regional poverty headcount, extreme poverty, income quintiles, Gini | Distributional welfare impact of macro shocks and inflation | Essential for evaluating subsidy reform and inflation social impact | Poverty sensitivity to food inflation, social transfer adequacy | Ratio / Share | Headcount below national poverty line | `%`, Gini (0–1) | Multi-year (Biennial/Triennial) | Survey FY | Urban/Rural, Region, Quintile | Actual (Survey) | Links to `DOM-02` subsidies, `DOM-08` food | **P1** |
| `IND-01-015` | **Non-Oil Private Sector PMI** | S&P Global Egypt Purchasing Managers' Index (50 = no change threshold) | High-frequency timely pulse of private output, new orders, input costs, employment | Bridges the quarterly lag in MPED GDP releases | Nowcasting private non-oil activity and cost pass-through | Index | Diffusion index ($>50$ expansion) | Index (0–100) | Monthly | Calendar Month | Sub-index (Output, Orders, Employment, Input/Output Prices) | Actual (Survey) | Complements `DOM-07` IPI | **P1** |
| `IND-01-016` | **Potential Output & Output Gap Estimates** | Unobservable trend GDP and percentage deviation $(Y - Y^*)/Y^*$ | Spare productive capacity vs. overheating pressure | Diagnoses demand-pull inflation risk and cyclically adjusted fiscal balance | Cyclically adjusted fiscal deficit (`DOM-02`), Taylor-rule benchmarks (`DOM-03`) | Estimate / Rate | $\text{Gap} = ((Y - Y^*)/Y^*)\times 100$ | EGP Const., `%` of Potential | Annual (Modelled) | FY / CY | Methodology (HP Filter, Production Function, IMF) | Estimate / Model Result | Derived from `IND-01-002`, `IND-01-011`, Capital Stock | **P2** |
| `IND-01-017` | **Gross Fixed Capital Formation & Capital Stock** | Public vs. Private GFCF flows and perpetual-inventory capital stock estimate | Productive capacity expansion and private crowding-in vs. crowding-out | Crucial to diagnose investment efficiency and crowding-out by public debt | Private/Public investment ratio, ICOR | Flow / Stock | $K_t = (1-\delta)K_{t-1} + I_t$ | EGP Million, `%` GDP | Annual / Quarterly (GFCF) | FY | Public vs. Private, Sector | Actual (GFCF), Estimate (Stock) | Links to `DOM-02` CapEx, `DOM-10` FDI | **P1** |

### End-of-Stage Summary
- **P0 Indicators:** `IND-01-001` (Nominal GDP), `IND-01-002` (Real GDP & Growth), `IND-01-003` (GDP Expenditure Components), `IND-01-006` (Headline CPI & COICOP Sub-indices), `IND-01-007` (CBE Core Inflation), `IND-01-009` (Implicit GDP Deflator), `IND-01-011` (Labor Force Survey Core), `IND-01-013` (Population).
- **P1 Indicators:** `IND-01-004` (GNI), `IND-01-008` (PPI), `IND-01-010` (CPI Weights), `IND-01-012` (Wages), `IND-01-014` (HIECS Poverty/Distribution), `IND-01-015` (Egypt PMI), `IND-01-017` (Public/Private GFCF & Capital Stock).
- **P2 Indicators:** `IND-01-005` (Governorate GDP), `IND-01-016` (Potential Output & Output Gap).
- **Required Common Dimensions:** `DIM-TIME` (FY/CY/Quarter/Month), `DIM-GEO` (Egypt + Urban/Rural + 27 Governorates), `DIM-CCY` (EGP/USD), `DIM-IND` (ISIC Rev.4 / MPED sectors), `DIM-UNIT` (EGP Million, Index+Base, `%`), `DIM-INST` (Public/Private), `DIM-SRC`.
- **Methodological Considerations:** MPED rebased constant GDP to **FY 2021/2022**; CAPMAS rebased CPI to **2018/2019=100** (10th series, Sept 2019) using **2017/2018 HIECS** weights; CBE Core Inflation uses an exclusion methodology on Urban CPI. Linking pre-2019 CPI or pre-2021/22 GDP requires explicit splicing metadata, never silent concatenation.
- **Data Gaps & Uncertainties:** Availability and exact timeliness of CAPMAS wage series (`IND-01-012`), HIECS post-2019/2020 poverty release frequency (`IND-01-014`), and official vs. commercial licensing for S&P Global PMI (`IND-01-015`) require verification.

---

## Stage 3 — Detailed Source Mapping

### A. Egyptian Sources
- **Ministry of Planning, Economic Development and International Cooperation (`SRC-EG-MPED`):** Primary national compiler of Annual & Quarterly GDP (Production & Expenditure, current & constant `2021/22` prices), Public Investments, and Regional/Governorate GDP. Also acts as Egypt's National Coordinator for IMF SDDS.
- **CAPMAS (`SRC-EG-CAPMAS`):** Primary compiler of Monthly Headline CPI (Urban, Rural, Total), Monthly PPI, Quarterly Labor Force Survey (LFS), Population estimates & Census, HIECS microdata/aggregates, and Egypt Data Portal.
- **Central Bank of Egypt (`SRC-EG-CBE`):** Primary compiler/publisher of Monthly Core Inflation (`IND-01-007`) and secondary mirror/SDDS disseminator of MPED GDP and CAPMAS CPI in the Monthly Statistical Bulletin & Economic Review.
- **Cabinet IDSC (`SRC-EG-IDSC`):** Supplementary aggregator portal tracking headline macro indicators (GDP, inflation, unemployment).

### B. International Sources
- **IMF (`SRC-INT-IMF` / `SRC-INT-IMF-DSBB`):** `WEO` (Forecasts & CY cross-country harmonized GDP/CPI), `IFS` (SDMX series), Egypt Article IV / EFF Staff Reports (macro projections, potential output/output gap analyses), `DSBB/SDDS` metadata & timeliness rules.
- **World Bank (`SRC-INT-WB`):** `WDI` (annual macro, GNI, poverty, population via API v2, CC BY 4.0) & *Egypt Economic Monitor* (forecasts/analysis).
- **ILO (`SRC-INT-ILO`):** `ILOSTAT` (SDMX API cross-check & standardized ISIC labor indicators for Egypt).
- **UNSD (`SRC-INT-UNSD`):** National Accounts Main Aggregates Database (CY international comparability).
- **S&P Global (`SRC-INT-SPGLOBAL` — Commercial/Press Releases):** Egypt Non-Oil PMI (monthly headline press summaries vs. commercial detailed dataset).

### C. Source Classification
1. **Primary Sources:** `SRC-EG-MPED` (GDP), `SRC-EG-CAPMAS` (CPI, PPI, LFS, Population, HIECS), `SRC-EG-CBE` (Core CPI).
2. **Validation / Cross-check Sources:** `SRC-INT-IMF` (IFS/DSBB), `SRC-INT-WB` (WDI), `SRC-INT-ILO` (ILOSTAT), `SRC-INT-UNSD`.
3. **Supplementary Sources:** `SRC-EG-IDSC`, `SRC-INT-SPGLOBAL` (PMI).
4. **Forecast & Research Sources:** `SRC-INT-IMF` (WEO, Staff Reports), `SRC-INT-WB` (Macro Poverty Outlook / Egypt Economic Monitor), `SRC-EG-MPED` / `SRC-EG-MOF` (Budget Macro Assumptions).

### D. Source-Level Information
| Source ID | Institution | Relevant Datasets | Geo Coverage | Verified Historical Coverage | Pub Frequency | Access Method & Formats | API / SDMX | Documentation & Classifications | Licensing & Limitations |
|---|---|---|---|---|---|---|---|---|---|
| `SRC-EG-MPED` | Ministry of Planning, Economic Dev. & Int'l Coop. | Annual & Quarterly GDP (Prod/Exp), Regional GDP, Public Investments | Egypt + Governorates | Portal cites multi-decade series back to 1980s/1990s (exact start per sub-table: *Not Verified — Requires Investigation*) | Quarterly, Annual | Interactive Web Portal (`mped.gov.eg`), browser tables/charts, downloadable PDF notes / Excel (*exact bulk XLSX endpoint Not Verified — Requires Investigation*) | No public REST/SDMX API verified | `2021/22` base year; SNA/ISIC-aligned; SDDS NSDP participant | Public gov portal; license terms *Not Verified — Requires Investigation*; FY basis |
| `SRC-EG-CAPMAS` | CAPMAS | CPI, PPI, Quarterly LFS, Population, HIECS, Yearbooks | Egypt + Urban/Rural + 27 Governorates | *Exact series start dates Not Verified — Requires Investigation* | Monthly (CPI/PPI), Quarterly (LFS), Annual, Multi-year (HIECS) | Web catalog (`capmas.gov.eg`), **PDF**, **XLSX**, **CSV**, Microdata NADA/IHSN (`.sav`, `.dta`, R) | No public data REST API; NADA catalog metadata JSON endpoint noted | CPI 10th series `2018/19=100` (`2017/18` HIECS weights); COICOP/ISIC | Microdata requires researcher registration/approval; general portal licensing *Not Verified* |
| `SRC-EG-CBE` | Central Bank of Egypt | Core Inflation, SDDS Real Sector mirrors | Egypt (Urban for Core CPI) | *Exact start dates Not Verified — Requires Investigation* | Monthly | SDDS portal & Time Series tables (`cbe.org.eg`); **XLSX**, **PDF**, HTML | No native public REST/SDMX API on CBE portal | Exclusion-method Core CPI documented; IMF SDDS compliant | Open web access; terms *Not Verified*; scraping/parsing fragile |
| `SRC-INT-IMF` | IMF (Data Portal & WEO) | IFS, WEO, Egypt Staff Reports, DSBB | Global + Egypt | *Exact Egypt series start dates in IFS/WEO Not Verified — Requires Investigation* | Monthly/Quarterly (IFS), Semi-Annual (WEO) | `api.imf.org/external/sdmx/3.0`, `sdmxcentral.imf.org`, `dsbb.imf.org` | **Yes — SDMX 2.1 & 3.0** (`SDMX-JSON`, `SDMX-ML`) | IMF DSBB metadata; SNA 2008 / BPM6 / COICOP | Free public use with attribution under IMF Data Terms |
| `SRC-INT-WB` | World Bank | WDI, Macro Poverty Outlook | Global + Egypt | *Exact per-indicator start dates (typically 1960s+) Not Verified — Requires Investigation* | Annual (WDI), Semi-annual (MPO) | `api.worldbank.org/v2` (`JSON`, `XML`, `downloadformat=csv`) | **Yes — REST API v2** (no key required) | WDI metadata notes; ISO/SNA aligned | **CC BY 4.0** (free commercial & non-commercial w/ attribution) |
| `SRC-INT-ILO` | International Labour Organization | ILOSTAT Egypt Labor indicators | Global + Egypt | *Exact start date Not Verified — Requires Investigation* | Quarterly / Annual | ILOSTAT portal & **SDMX API** | **Yes — SDMX API** | ISIC, ISCO, ICLS standards | Open public use with ILO attribution |
| `SRC-INT-SPGLOBAL` | S&P Global | Egypt Non-Oil PMI | Egypt | *Not Verified — Requires Investigation* | Monthly | Press release HTML/PDF (headline) vs. Paid license (sub-indices) | Paid commercial feed (*Not Verified*) | Diffusion index (50 threshold) | **Proprietary/Commercial** for full history & sub-components |

### E. Evidence, Verification Status & Citations (Verified `2026-12-05`)
- **Verified Facts:** MPED hosts Annual & Quarterly GDP (production & expenditure, current & `2021/2022` constant prices) and regional GDP on `mped.gov.eg`; CAPMAS CPI 10th series launched Sept 2019 with `2018/2019=100` base and `2017/2018` HIECS weights; CBE computes Core CPI via exclusion method; Egypt joined IMF SDDS in Jan 2005; IMF provides SDMX 2.1/3.0 API; World Bank provides API v2 under CC BY 4.0; ILOSTAT provides SDMX API.
- **Unverified (`Not Verified — Requires Investigation`):** Exact earliest historical start year per sub-table on CAPMAS/MPED/CBE portals; programmatic bulk download endpoints for MPED; formal copyright/redistribution terms of CAPMAS & CBE; S&P Global PMI commercial license terms; exact update lag of PPI (`IND-01-008`) and wage surveys (`IND-01-012`).
- **Verification Matrix:** Source Identified: **Yes** | Dataset Identified: **Yes** | Access Method Documented: **Yes (API/Portal types confirmed)** | Actual Availability Verified: **Partial (Live endpoint extraction not executed)**.

---

## Stage 4 — Historical Coverage & Temporal Requirements

| Indicator / Group | Required Historical Coverage | Verified Available Coverage | Unverified Coverage / Gaps | Required Frequency | Expected Update Frequency | Reference Period | Publication / Revision / Vintage Rules | Fiscal vs. Calendar Year | Known Breaks & Backcasting |
|---|---|---|---|---|---|---|---|---|---|
| **National Accounts (`IND-01-001`–`004`)** | Annual: **30+ yrs** (from FY 1990/91); Quarterly: **20+ yrs** (from FY 2001/02) | MPED notes multi-decade span (1980s/1990s–present); exact quarterly start *Unverified* | Exact continuous quarterly overlap across base-year changes | Quarterly, Annual | Quarterly (~90d lag under SDDS norms) | Quarter / FY / CY | Store `PublicationDate` (prelim), `RevisionDate` (final), and `VintageDate` snapshots | **FY (Jul–Jun)** in MPED; **CY** in IMF WEO/UNSD | Base-year rebasing (e.g., `2011/12` -> `2016/17` -> `2021/22`); store overlapping rebase years & link via `RatioSplice` calculation, never overwrite raw base series |
| **CPI, Core CPI & PPI (`IND-01-006`–`010`)** | Monthly: **25+ yrs** (from 2000) | *Not Verified — Requires Investigation* | Pre-2019 historical spliced sub-indices at detailed COICOP level | Monthly | Monthly (~10th of following month for CPI) | Calendar Month | Store original release + rare methodological restatements; `VintageDate` per month | Calendar Month (Weights use FY `2017/18`) | **Sept 2019 break** (10th CPI series `2018/19=100`); earlier series used different bases (`2010=100`, `2006/07=100`). Backcast via ratio splicing in `CalculationDefinition` |
| **Labor Force Survey (`IND-01-011`)** | Quarterly: **15+ yrs**; Annual: **25+ yrs** | *Not Verified — Requires Investigation* | ILO ICLS 19th definition transitions / COVID-2020 survey adjustments | Quarterly, Annual | Quarterly | Calendar Quarter / Year | Track `RevisionDate` if census population weights re-benchmark LFS | Calendar Year / Quarter | Population census re-weighting breaks (2006, 2017 censuses) |
| **Population & HIECS (`IND-01-013`–`014`)** | Population: **40+ yrs**; HIECS: All survey waves (2000+) | *Not Verified — Requires Investigation* | Gaps between irregular HIECS survey years (e.g. post-2019/20) | Annual / Semi-annual (Pop), Multi-year (HIECS) | Semi-annual / Biennial | Mid-year / Survey FY | Census benchmark revisions preserved via `VintageDate` | CY (Pop), FY (HIECS) | Census revision jumps require retrospective demographic smoothing metadata |
| **PMI & Potential Output (`IND-01-015`–`017`)** | PMI: **10+ yrs**; Capital/Gap: **25+ yrs** | *Not Verified — Requires Investigation* | Commercial paywall gaps on historical PMI sub-indices | Monthly (PMI), Annual (Gap) | Monthly / Semi-annual | Month / FY | `ForecastIssueDate` & `ForecastTargetPeriod` required for IMF/MPED projections & model gaps | CY (PMI), FY/CY (Gap) | Model output gap shifts across every WEO vintage -> full vintage archiving required |

**Revision & Vintage Management:** National Accounts in Egypt experience revisions when preliminary quarterly figures are reconciled with annual final data and periodic base-year updates (`2021/22`). The platform must never discard preliminary releases (`PRELIMINARY`); instead, each release creates a new `DataReleaseVintage` linking `ObservationID` rows so analysts can replay exact macro conditions known prior to a policy meeting (e.g., what real GDP and CPI looked like before the March 2024 MPC decision).

---

## Stage 5 — Detailed Logical Data Model

### A. Shared Foundation Entities Used
`EconomicDomain`, `Subdomain`, `IndicatorRegistry`, `EconomicSeries`, `EconomicObservation`, `TimePeriod`, `GeographicEntity`, `SourceRegistry`, `PublicationRegistry`, `MethodologyRegistry`, `ClassificationSystem`, `ClassificationNode`, `ClassificationMapping`, `UnitRegistry`, `CurrencyRegistry`, `DataStatusRegistry`, `DataReleaseVintage`, `CalculationDefinition`, `DerivedIndicatorResult`, `ForecastRecord`, `EvidenceRecord`, `DataQualityAssessment`.

### B. Domain-Specific Entities
1. `NationalAccountAggregate`: Represents structured SNA breakdowns linking Production (ISIC activity + Tax/Subsidy bridge) and Expenditure ($C, G, I, X, M$) identities, preserving base year and price valuation (`CURRENT`, `CONSTANT`, `CHAINED`).
2. `PriceBasketWeight`: Captures CPI/PPI survey weights tied to a specific `BasePeriod`, `SurveyVintage` (`2017/18 HIECS`), `CoverageScope` (Urban/Rural/National), and `COICOPNodeID` so historical inflation attribution uses the exact active basket of that date.

### C. Required Entity Documentation
| Entity Name | Purpose | Key Attributes | Primary Key | Foreign Keys | Relationships | Data Ownership | Temporal Requirements | Important Constraints |
|---|---|---|---|---|---|---|---|---|
| `NationalAccountAggregate` | Stores detailed Production/Expenditure GDP & GNI accounting cells with SNA reconciliation metadata | `AccountApproach`, `PriceValuation`, `BaseYear`, `InstitutionalSplit`, `StatisticalDiscrepancy`, `Value` | `NAAggregateID` | `SeriesID`, `TimePeriodID`, `VintageID`, `ClassificationNodeID`, `UnitID`, `CurrencyID` | M:1 to `EconomicSeries`; M:1 to `TimePeriod`; M:1 to `DataReleaseVintage`; M:1 to `ClassificationNode` (ISIC/SNA) | Domain-specific (`DOM-01`) | `ReferencePeriod`, `PublicationDate`, `RevisionDate`, `VintageDate`, `IngestionTimestamp` | `Unique(SeriesID, TimePeriodID, VintageID, ClassificationNodeID, InstitutionalSplit)`; cannot mix FY and CY in same `SeriesID` |
| `PriceBasketWeight` | Stores COICOP/PPI expenditure weights per survey base period for exact inflation decomposition | `WeightPercentage`, `CoverageScope`, `BasePeriodLabel`, `SurveySourceName`, `EffectiveFromDate`, `EffectiveToDate` | `BasketWeightID` | `ClassificationNodeID` (COICOP), `PublicationID`, `SourceID` | M:1 to `ClassificationNode`; M:1 to `PublicationRegistry`; 1:N referenced by `CalculationDefinition` | Domain-specific (`DOM-01`) | `EffectiveFromDate`, `EffectiveToDate`, `PublicationDate` | `SUM(WeightPercentage)` for root COICOP level within `(CoverageScope, BasePeriodLabel)` MUST equal `100.00% ± 0.05%` |

### D. Data Representation Rules
1. **Indicator vs. Series vs. Observation:** `IND-01-001` (Nominal GDP) is one *Indicator*; MPED FY Nominal GDP (EGP) vs. IMF WEO CY Nominal GDP (EGP) vs. MPED Constant `2021/22` GDP are distinct `EconomicSeries`; `FY2023/24` value in Vintage `2024-10-15` is an `EconomicObservation`.
2. **Source vs. Publication vs. Methodology:** CAPMAS (`Source`) -> *Monthly CPI Bulletin Oct 2025* (`Publication`) -> *10th Series 2018/19=100 Laspeyres* (`Methodology`).
3. **Classification vs. Unit:** COICOP `01.1` (Food) is a `ClassificationNode`; `Index (2018/19=100)` vs. `% YoY` are distinct `UnitRegistry` entries in separate series.
4. **Actual vs. Estimate vs. Forecast:** MPED GDP (`ACTUAL`/`PRELIMINARY`/`REVISED`), Potential Output (`ESTIMATE`), IMF WEO 2027 GDP (`FORECAST` in `ForecastRecord`, never in `EconomicObservation`).
5. **Original vs. Revised:** Initial Q1 release (`PRELIMINARY`) and later restatement (`REVISED`) both persist with distinct `VintageID`.
6. **Reference Period vs. Publication Date:** `2025-11` CPI has `ReferencePeriod = 2025-11` and `PublicationDate = 2025-12-10` (both preserved).
7. **Stock vs. Flow:** Population (`STOCK`) vs. GDP (`FLOW`) enforced by `IndicatorType`, blocking invalid cross-period summation of stocks.
8. **Nominal vs. Real:** Separate `ValuationBasis` (`NOMINAL` vs. `REAL_CONSTANT_2021_22`); ratio calculations must match nominal/nominal or real/real unless explicitly defined (e.g., GDP Deflator).
9. **Currency & Unit Conversion:** Native EGP values preserved untouched; USD equivalents computed via `CalculationDefinition` recording exact CBE period-average FX rate series.
10. **Fiscal vs. Calendar Year:** MPED `FY` (`Jul–Jun`) tagged `CalendarType = EGY_FY`; IMF `CY` tagged `GREGORIAN_CY`. Cross-calendar derivations use quarterly alignment (`Q3_FY_t + Q4_FY_t + Q1_FY_t+1 + Q2_FY_t+1`) when quarterly actuals exist, or explicit pro-rata rules flagged `DERIVED_CALENDAR_ALIGNED`.
11. **Country & Regional Dimensions:** `Egypt` (National), `Urban`/`Rural` (CPI/LFS), `27 Governorates` (`IND-01-005`, `IND-01-013`).
12. **Multiple Sources Reporting Same Indicator:** MPED GDP vs. CBE bulletin mirror vs. IMF IFS vs. WDI all reside in separate `SeriesID`s linked to `IND-01-001`.
13. **Different Series Definitions:** Headline CPI (`IND-01-006`) vs. CBE Core CPI (`IND-01-007`) are distinct indicators due to exclusion methodology; GDP at Factor Cost vs. GDP at Market Prices are distinct series linked via Net Indirect Taxes.

### E. Forecast and Model Data Representation
WEO, World Bank MPO, and MPED MTBF GDP/CPI projections live in `ForecastRecord` keyed by `(IndicatorID, ForecastInstitutionOrModelID, ForecastIssueDate, ForecastTargetPeriod, ScenarioID)` and linked to `ForecastAccuracyEvaluation` once actual MPED/CAPMAS releases arrive.

### F. Cross-Domain References
`DOM-01` exports Nominal GDP (`IND-01-001`) as the denominator for `DOM-02` (Fiscal/GDP), `DOM-04` (Debt/GDP), `DOM-05` (CA/GDP), `DOM-03` (Credit/GDP), and `DOM-10` (FDI/GDP); exports CPI (`IND-01-006`) & Core CPI (`IND-01-007`) to `DOM-03`, `DOM-08`, and `DOM-13`. Consumes NPI and $X, M$ from `DOM-05`, G from `DOM-02`, IPI from `DOM-07`, and Crop Output from `DOM-08`.

### G. Logical Relationships
```mermaid
erDiagram
    IndicatorRegistry ||--o{ EconomicSeries : "defines concept"
    EconomicSeries ||--o{ EconomicObservation : "contains points"
    EconomicSeries ||--o{ NationalAccountAggregate : "specializes SNA"
    TimePeriod ||--o{ NationalAccountAggregate : "FY/CY/Qtr"
    DataReleaseVintage ||--o{ NationalAccountAggregate : "versions"
    ClassificationNode ||--o{ NationalAccountAggregate : "ISIC/SNA node"
    ClassificationNode ||--o{ PriceBasketWeight : "COICOP weights"
    EconomicSeries ||--o{ ForecastRecord : "tracks projections"
    EconomicObservation }o--|| EvidenceRecord : "backed by"
```
- `IndicatorRegistry` to `EconomicSeries` is `1:N` (multiple sources/bases per concept).
- `EconomicSeries` to `EconomicObservation` / `NationalAccountAggregate` is `1:N` across time & vintages.
- `PriceBasketWeight` to `CalculationDefinition` is `1:N` (reproducible contribution-to-inflation analytics).

---

## Stage 6 — Cross-Domain Relationships

| Source Domain | Target Domain | Relevant Indicators / Datasets | Economic Transmission Channel | Why It Matters | Analytical Questions Supported | Epistemic Classification |
|---|---|---|---|---|---|---|
| `DOM-01` (Macro) | `DOM-02` (Public Finance) | `IND-01-001` (Nom GDP), `IND-01-002` (Real GDP), `IND-01-006` (CPI) | Nominal demand & price growth expand VAT/corporate/income tax bases (automatic stabilizer & nominal elasticity) | Determines whether fiscal revenue targets are achievable | How sensitive are tax revenues to real growth slowdown vs. inflation? | `EMPIRICALLY_SUPPORTED_RELATIONSHIP` / `ACCOUNTING_IDENTITY` (for GDP ratio denominators) |
| `DOM-01` (Macro) | `DOM-03` (Monetary) | `IND-01-006` (CPI), `IND-01-007` (Core CPI), `IND-01-016` (Output Gap) | Monetary reaction function: rising core inflation and positive output gap prompt MPC tightening | Guides policy rate expectations and real rate anchor | Are real interest rates sufficiently positive relative to forward inflation? | `CAUSAL_EFFECT` (institutional reaction) / `ECONOMIC_HYPOTHESIS` |
| `DOM-01` (Macro) | `DOM-04` (Public Debt) | `IND-01-001` (Nom GDP), `IND-01-002` (Real GDP $g$), `IND-01-009` (Deflator) | Debt dynamics equation: higher real growth $g$ and GDP deflator reduce Debt/GDP ($r - g$ differential) | Distinguishes true debt reduction from inflation tax | Is Debt/GDP falling due to primary surpluses or high nominal inflation? | `ACCOUNTING_IDENTITY` (debt dynamics decomposition) |
| `DOM-05` (External) -> `DOM-01` | `DOM-01` (Macro) | FX Rate -> `IND-01-006` (CPI), `IND-01-008` (PPI) | Exchange rate pass-through (ERPT) raises imported input and consumer prices | Primary driver of Egypt's inflation surges after FX adjustments | What % of CPI acceleration reflects FX devaluation vs. money growth? | `EMPIRICALLY_SUPPORTED_RELATIONSHIP` |
| `DOM-06` (Energy) & `DOM-08` (Agri) | `DOM-01` (Macro) | Administered fuel/electricity & food commodity prices -> `IND-01-006` | Supply/cost-push shock directly enters CPI transport/food weights and spills into core prices | Explains divergence between headline and core inflation | How much does a 15% fuel adjustment add directly & indirectly to CPI? | `CAUSAL_EFFECT` (direct weight) / `EMPIRICALLY_SUPPORTED_RELATIONSHIP` (indirect) |

### Required Cross-Domain Outputs
1. **Domain Dependency Map:** `DOM-01` sits at the base of the Economic Core, feeding denominators and price deflators to `DOM-02`..`DOM-10`, while consuming external trade/FX (`DOM-05`), fiscal stimulus (`DOM-02`), credit conditions (`DOM-03`), energy shocks (`DOM-06`), and food/industrial output (`DOM-07`, `DOM-08`).
2. **Shared Indicators:** `IND-01-001`, `IND-01-002`, `IND-01-006`, `IND-01-007`, `IND-01-009`, `IND-01-013` are strictly owned by `DOM-01` and referenced by ID across all other domains.
3. **Major Transmission Channels:** ERPT -> PPI -> CPI -> Core CPI -> MPC Policy Rate -> Investment/Consumption; Fuel/Food Shock -> Headline CPI -> Real Wage Erosion -> Private Consumption Slowdown.
4. **Cross-Domain Use Cases:** Stagflation diagnostics (combining PMI/GDP, CPI/Core CPI, FX liquidity, and private credit), Fiscal-Monetary mix evaluation, and Debt-Sustainability $r-g$ decomposition.
5. **Data Ownership Rules:** Only `DOM-01` ingests and masters MPED GDP and CAPMAS CPI/LFS/Population. Other domains MUST link `IND-01-001` rather than storing private copies of GDP in their schemas.

---

## Stage 7 — Data Quality & Validation Requirements

### A. General Data Quality Dimensions
Completeness (no missing COICOP divisions or quarterly GDP components), Uniqueness (enforced on `(SeriesID, TimePeriodID, VintageID, ClassificationNodeID)`), Validity (non-negative GDP/CPI levels, LFPR in `[0,100]`), Consistency (Prod GDP = Exp GDP within documented statistical discrepancy), Accuracy (reconciliation against IMF SDDS NSDP), Temporal Validity (strict FY/CY boundaries), Referential Integrity, Methodology Consistency (no mixing `2011/12` and `2021/22` constant prices in one series), Reconciliation, Revision Tracking, Source Traceability, Lineage.

### B. Economic Validation Rules
- Production GDP at market prices MUST equal Expenditure GDP ($C + G + I + X - M$) plus any officially published statistical discrepancy (never force-zero a discrepancy).
- CPI sub-index weighted average (`PriceBasketWeight` $\times$ COICOP index) must reconcile with Headline CPI within rounding tolerance (`±0.2` index points).
- Quarterly real GDP growth must NOT be computed by dividing FY Q1 constant EGP by CY Q1 EGP without explicit period matching.

### C. Conflicting Data Protocol
When MPED, CBE bulletin, and IMF WEO report differing GDP numbers for the same year:
1. Preserve all three values under distinct `SeriesID`s.
2. Automatically inspect `CalendarType` (`FY` vs. `CY`), `BaseYear` (`2021/22` vs. older), `VintageDate`, and `DataNature` (`Preliminary` vs. `Revised` vs. `Forecast`).
3. Log a `DiscrepancyInvestigationRecord` explaining whether the difference is purely calendar/base-year mechanical or an unresolved source restatement.

### D. Quality Metadata Stored
Every observation/vintage stores `QualityStatusID` (`PASS`, `PASS_WITH_WARNING`, `DISCREPANCY_EXPLAINED`, `FAIL_QUARANTINED`), `ValidationRunID`, `ReconciliationNote`, `MethodologicalBreakFlag`, and `ConfidenceScore`.

### E. Domain-Specific Validation Rules
| Rule ID | Target Indicators | Validation Logic / Expression | Severity | Action on Failure |
|---|---|---|---|---|
| `VAL-01-001` | `IND-01-001`, `IND-01-002`, `IND-01-009` | $\left|\frac{\text{GDP}_{\text{nom}}}{\text{GDP}_{\text{real}}}\times 100 - \text{Deflator}\right| \le 0.5$ (within same `BaseYear` & `FY`) | **Error** | Block derived `r - g` calc; alert methodology check |
| `VAL-01-002` | `IND-01-001`, `IND-01-003` | $|\text{GDP}_{\text{prod}} - (C+G+\text{GFCF}+\Delta\text{Inv}+X-M) - \text{Disc}_{\text{pub}}| \le 0.1\%$ | **Warning** | Flag accounting gap in `DiscrepancyInvestigationRecord` |
| `VAL-01-003` | `IND-01-006` | $|\sum_i w_i \cdot \text{CPI}_i - \text{CPI}_{\text{total}}| \le 0.25$ index pts (active `PriceBasketWeight`) | **Warning** | Inspect weight vintage or COICOP rounding |
| `VAL-01-004` | `IND-01-006`, `IND-01-007` | Ensure CBE Core CPI `PublicationDate` aligns with CAPMAS Urban CPI month (`t`); flag if Core $> $ Headline by $>15$ pp without shock note | **Info / Check** | Trigger analyst review for regulated price drops |
| `VAL-01-005` | `IND-01-011` | $\text{Employed} + \text{Unemployed} = \text{LaborForce}$ and $\text{LFPR} = \frac{\text{LaborForce}}{\text{Pop}_{15+}}\times 100$ ($\pm 0.2\%$) | **Error** | Quarantine LFS batch pending source check |
| `VAL-01-006` | `IND-01-002` | Prevent concatenating observations across distinct `BaseYear` values (`2016/17` vs. `2021/22`) without explicit `RatioSplice` flag | **Critical** | Reject un-spliced multi-base time series |

---

## Stage 8 — Domain Acceptance & Finalization

### Structured Final Assessment
1. **Final Domain Scope:** Aggregate National Accounts, CPI/Core/PPI Prices, Labor Market, Demographics/HIECS, Private/Public GFCF, PMI, Potential Output.
2. **Approved Subdomains:** `SUB-01.1` through `SUB-01.5`.
3. **Indicator & Dataset Requirements:** 17 indicators/datasets prioritized (8 `P0`, 7 `P1`, 2 `P2`).
4. **Source Mapping:** Primary (`MPED`, `CAPMAS`, `CBE`), Validation/Forecast (`IMF`, `WB`, `ILO`, `UNSD`), Supplementary (`IDSC`, `S&P Global`).
5. **Historical Coverage Requirements:** 10–40 years specified by frequency; rebase breaks explicitly modeled.
6. **Logical Data Model:** Uses shared foundations + `NationalAccountAggregate` and `PriceBasketWeight`.
7. **Cross-Domain Dependencies:** Primary denominator and price anchor for `DOM-02`–`DOM-10`, `DOM-13`.
8. **Data Quality Requirements:** 6 domain-specific rules + methodology-preserving discrepancy workflow.
9. **Identified Data Gaps:** Exact start dates on MPED/CAPMAS portals, non-public bulk XLSX/API access on MPED/CAPMAS, post-2019/20 HIECS poverty microdata update status, commercial PMI licensing.
10. **Unverified Assumptions:** Availability of consistent quarterly historical series back to FY 2001/02 across all MPED rebases without gaps; machine-readable stability of CAPMAS Excel layouts.
11. **Implementation Considerations:** Requires bilingual Arabic/English PDF/XLSX parsers for CAPMAS/MPED/CBE alongside automated IMF SDMX and World Bank API v2 connectors.

### Domain Completion Checklist
| Gate | Status | Basis |
|---|---|---|
| Requirements Defined | **Completed** | All 5 subdomains and 17 indicators formally specified |
| Sources Identified | **Completed** | Authoritative Egyptian & international institutions mapped |
| Source Availability Verified | **Partial** | Portal formats & international APIs verified `2026-12-05`; CAPMAS/MPED bulk endpoints & terms partly unverified |
| Historical Coverage Verified | **Not Verified — Requires Investigation** | Multi-decade existence noted for MPED/WB/IMF, exact per-series start dates & gaps unverified |
| Data Model Designed | **Completed** | Shared + domain-specific logical entities and ERD defined |
| Quality Rules Defined | **Completed** | General & 6 domain-specific rules defined |
| Data Collected | **Not Started** | Blueprint phase only |
| Implementation Completed | **Not Started** | Blueprint phase only |
