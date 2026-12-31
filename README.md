# Prostate Cancer Progression Prediction
## Summary
This project asks whether fraction of genome altered (FGA) improves prediction of prostate cancer (PCa) progression beyond Gleason score. I compared two logistic regression models, with and without FGA, using cross-validation on 322 TCGA patients with a known 2 year outcome. Adding FGA gave no clear benefit (AUC 0.703 with it, 0.709 without), and a cox modeel on all 489 patients agreed. Only 54 patients progressed within 2 years, so a small effect can't be ruled out. and the models have not been tested on patients from another dataset. 

## Question

Among patients who had their prostate removed, does FGA improve prediction of progression beyond Gleason score?

A PCa prediction model for a learning project using FGA to see if it adds predictive value to patient progressions outside of Gleason scoring. Each patient is recorded as either progressed (recurrence, death, metastasis) or censored (hadn't progressed at last follow-up).

## Data
The clinical file had 494 patients (5 dropped with missing FGA, leaving 489) and came from cBioPortal study prad_tcga_pan_can_atlas_2018. Gleason scores came from cBioPortal study prad_tcga, using primary samples only, matched by patient ID. Both files were downloaded on the 21st of December 2026. Reference: Liu et al. (2018), "An Integrated TCGA Pan-Cancer Clinical Data Resource to Drive High-Quality Survival Outcome Analytics", Cell, 173(2). Patients who had not progressed (censored) were followed for a median of 28 months. Among those who progressed, the median time to progression was 20 months.

I used progression within 2 years rather than 3 years, because many patients were not followed for long enough. At 3 years, the outcome was unknown for 250/489 patients, compared with 167/489 at 2 years. The trade-off is that a 2-year outcome misses later progression, so there is less to learn from: 54 patients had progressed by 2 years, compared with 70 by 3 years. 

## Method

**Outcome**
Patients who progressed within 2 years were coded 1, and those followed past 2 years without progressing by then were coded 0. Patients censored before 2 years were left out, leaving 322 patients (54 Progressed).

**Models**
I compared two logistic regression models: Gleason only (A) and Gleason + FGA (B). To avoid leakage, I used no information recorded later, such as new tumours.

**Testing**
I used 5-fold cross-validation repeated 20 times on unseen patients, with the same splits for both models. Scaling was learned from the training patients only. As a check, random numbers scored 0.48 and the answer itself scored 1.0.

**Scoring**
AUC (Area Under Curve) is how often the model gives a patient who progressed a higher risk than one who didn't (0.5 is guessing, 1.0 is perfect). I also checked calibration, whether predicted risks matched what happened.
 
**decision rule**
Before seeing results, I decided FGA adds value if it raises average AUC by at least 0.02 and the ranges across splits stays above zero. A gain of 0.02 means about 2 more pairs in every 100 ranked correctly. This value was my own choice of a considerable difference, an arbitrary number and not a standard. Otherwise the result was labeled unclear or no clear benefit if the rule wasnt met.

**Cox model**
I used all 489 patients to check whether FGA was linked to progression over time, after accounting for Gleason.

## Findings

**Early findings** 
Progression was about 9 percentage points higher in high FGA (above 10%) in both grade groups.

| Gleason | Low FGA (10% or less) | High FGA (above 10%) |
|---|---|---|
| 6-7 | 7% (n=243) | 16% (n=45) |
| 8-10 | 29% (n=91) | 37% (n=110) |

Testing to see if higher FGA led to worse prognosis by itself, or only because high FGA tumours tend to be higher grade. Among lower grade patients (Gleason 6-7)(288), 16% of those with high FGA (n=45) progressed, compared with 7% of those with low FGA (n=243). This suggest that High FGA was linked to worse progression in both Gleason grades. Within high-grade (Gleason 8-10) 29% progressed (n=91(<10% FGA)) and 37% progressed (n=110)(>10% FGA).

**model comparison**  
 
Gleason alone had an average AUC of 0.709 on unseen patients, compared with 0.703 for Gleason + FGA. The average difference was -0.006 (middle 95% of splits, -0.071 to 0.059), which did not meet my rule. I found no clear benefit from adding FGA, although with only 54 progressions, a small effect can't be ruled out.
A gap of about 9 percentage points between high and low FGA was found, suggesting the possibility of adding predictive value, so why did it not? FGA rises with Gleason, so some of its information was probably already there. The early table also counted progression at any time in all 489 patients. Among the 322 patients used in the models, the 2 year gap disappeared for Gleason 6-7 (8% low FGA, 6% high FGA) and shrank for Gleason 8-10 (27% and 32%)

| Model | Average AUC |
|---|---|
| Gleason only | 0.709 |
| Gleason + FGA | 0.703 |

**Calibration** 
Gleason-only predictions were close to the observed 2-year progression rates. The largest gap was for Gleason score 8 (18% predicted, 25% actual, 40 patients). Gleason 10 had only 4 patients, so that result is unreliable. 

**Cox model** 
For cox model, using all patients (n=489, 91 progressions), each extra Gleason point increase was linked to ~2.2 times rate progression (hazard ratio = 2.25, 95% CI 1.78 to 2.84, p < 0.001). FGA showed no clear link once Gleason was accounted for (hazard ratio 1.03 per 10 percentage points, 95% CI 0.85 to 1.24). This agrees with the AUC comparison


## Limitations

- Limitations include follow up time, in censored (not progressed yet, not "never progressed") the median follow up period was 28 months, however, PCa can take many years to progress. 
- Gleason score 6 and 7 are grouped together, though a 7 has both higher FGA and more progression. Found that 167 patients were censored before 2 years, their outcome was classed as unknown and  were left out. This probably makes 2 year progression rate (17%) look higher than it really is. 
- The range across splits is not a formal confidence interval, because the splits reuse the same patients.
- All patients were from one dataset (TCGA), model has not been tested on a separate group. Other risk factors like PSA or tumour stage were not considered.

## How to run
1. Download the clinical data for these two studies from cBioPortal and put both files in a folder called data:
  - [prad_tcga_pan_can_atlas_2018](https://www.cbioportal.org/study/summary?id=prad_tcga_pan_can_atlas_2018), renamed to tcga_clinical.tsv.
  - [prad_tcga](https://www.cbioportal.org/study/summary?id=prad_tcga), renamed to tcga_legacy.tsv.
2. Install Python 3.12, pandas and matplotlib. Open 01\_explore.ipynb from the project folder and run every cell. Install Scikit-learn for ML toolbox and lifelines for Cox model.

Claude code was used as a tutor: explaining concepts, suggesting code and for review. 

## Status
Complete: data cleaning, model comparison, calibration and Cox model.

## Future Directions
Test on a separate group of patients, look at specific genes and gene expression, and build an agent to suggest experiments. Agent summary can be found in Agent.md

