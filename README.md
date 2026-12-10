# Multi-Drug Antibiotic Resistance (MDR) & Clinical Risk Factor Analysis

## Business & Clinical Objective
Antimicrobial resistance (AMR) poses a major challenge to hospital formulary management and empiric antibiotic prescribing. Using a clinical microbiology dataset of **10,000+ patient isolates**, this project evaluates:
1. Which bacterial pathogens drive the highest Multi-Drug Resistance (MDR, defined as resistance to >= 3 antibiotics) burden.
2. Which specific antibiotic classes show the highest clinical failure rates.
3. Whether patient comorbidities (prior hospitalization, diabetes, hypertension) or age significantly predict MDR status.

## Tools & Methodology
* **Python (`pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`):** Removed PII fields, parsed composite `age/gender` strings, standardized 8+ laboratory species nomenclature typos (consolidating *E. coli* and *K. pneumoniae* variants), and engineered MDR indicators.
* **SQL (`sqlite3`):** Queried cleaned patient records using aggregations (`GROUP BY`, `HAVING`) to benchmark pathogen-level MDR prevalence and average resistant drug counts.
* **Statistical Testing:** Applied Chi-Square tests of independence and Mann-Whitney U tests ($\alpha = 0.05$) to evaluate demographic and comorbidity risk factors.

## Key Analytical Findings
* **Pathogen-Driven MDR Burden:** *Escherichia coli* (6,083 isolates) and *Klebsiella pneumoniae* (702 isolates) exhibit the highest MDR prevalence (**90.8%** and **82.9%**), averaging **5.77** and **4.41** resistant antibiotics per isolate, respectively—compared to **37.5%** for *Serratia marcescens*.
* **Comorbidities Do Not Stratify MDR Risk (Statistically Null Result):** Chi-square testing revealed no significant association between MDR prevalence and prior hospitalization (80.8% vs. 80.9%, $p = 0.93$), diabetes (80.7% vs. 80.9%, $p = 0.84$), hypertension (81.0% vs. 80.8%, $p = 0.87$), or patient median age (45 vs. 45 years, $p = 0.62$).
* **Actionable Recommendation:** Because baseline MDR prevalence (~80.8%) is uniformly distributed across comorbidity subgroups, empiric prescribing protocols should prioritize **pathogen-specific local antibiogram surveillance** rather than comorbidity-based patient stratification.

## Visualizations
![MDR by Bacterial Species](chart1_mdr_by_bacteria.png)
![Top Resisted Antibiotics](chart2_top_resisted_antibiotics.png)
![Clinical Risk Factors](chart3_risk_factors_mdr%20(1).png)
