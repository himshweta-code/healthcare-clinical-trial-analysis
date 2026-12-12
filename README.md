# Multi-Drug Antibiotic Resistance (MDR) & Clinical Risk Factor Analysis

## Business & Clinical Question
**How can hospital pharmacy and antimicrobial stewardship teams reduce empiric antibiotic treatment failure and formulary waste using patient microbiology records?**

Using a clinical dataset of **10,000+ patient isolates**, this project evaluates:
1. **Pathogen Burden:** Which bacterial species drive the highest Multi-Drug Resistance (MDR, defined as resistance to $\ge 3$ antibiotics) volume and intensity?
2. **Formulary Failure Rates:** Which individual antibiotics exhibit the highest clinical resistance rates and should be deprioritized for empiric first-line use?
3. **Risk-Factor Stratification:** Do patient comorbidities (prior hospitalization, diabetes, hypertension) or age significantly predict MDR status, or is resistance uniformly distributed across patient segments?

---

## Tools & Methodology
* **Data Cleaning & Feature Engineering (`Python` — `pandas`, `numpy`):** Stripped PII fields, parsed composite `age/gender` strings into structured features, consolidated 8+ laboratory species typos (e.g., `"E.coi"`, `"Klbsiella pneumoniae"`) via a standardized mapping dictionary, and engineered binary MDR flags and total resistant-drug counts per isolate.
* **Relational Benchmarking (`SQL` — `sqlite3`):** Queried cleaned isolate records using `GROUP BY` and `HAVING` clauses to rank pathogens by sample size, MDR prevalence (%), and mean resistant drugs per isolate.
* **Statistical Hypothesis Testing (`scipy.stats`):** Executed Chi-Square tests of independence and Mann-Whitney U tests ($\alpha = 0.05$) to test whether demographic or comorbidity flags significantly separate MDR vs. non-MDR patient cohorts.

---

## Key Analytical Findings
* **Pathogen-Driven MDR Concentration:** *Escherichia coli* ($n = 6,083$) and *Klebsiella pneumoniae* ($n = 702$) drive the vast majority of MDR cases at **90.8%** and **82.9%** prevalence, averaging **5.77** and **4.41** resistant antibiotics per isolate—more than double the resistance rate of *Serratia marcescens* (**37.5%**).
* **High-Failure Formulary Agents:** *(Insert your top 2–3 highest-resisted antibiotics and % rates from Chart 2 here—e.g., Ampicillin / Ciprofloxacin at XX% resistance)* show widespread resistance across isolates, indicating high risk of empiric treatment failure.
* **Comorbidities Do Not Stratify MDR Risk (Validated Null Result):** Hypothesis testing confirmed no statistically significant difference in MDR prevalence by prior hospitalization (**80.8%** vs. **80.9%**, $p = 0.93$), diabetes (**80.7%** vs. **80.9%**, $p = 0.84$), hypertension (**81.0%** vs. **80.8%**, $p = 0.87$), or median patient age (**45** vs. **45 years**, $p = 0.62$).
* **Operational Recommendation:** Because baseline MDR prevalence (~**80.8%**) is uniformly distributed across comorbidity subgroups, hospital stewardship programs should shift from comorbidity-based patient screening to **pathogen-specific local antibiogram protocols** and restrict high-failure first-line agents on the hospital formulary.

---

## Visualizations
![MDR by Bacterial Species](chart1_mdr_by_bacteria.png)
![Top Resisted Antibiotics](chart2_top_resisted_antibiotics.png)
![Clinical Risk Factors](chart3_risk_factors_mdr%20(1).png)
