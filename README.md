# Predictive Maintenance for Smart Manufacturing

Business Intelligence course project (CCDS 313) on using IIoT sensor data, machine learning, and Power BI to predict equipment failure and schedule maintenance before breakdowns happen.

**Author:** Asim Alharshni

## Contents

| Path | Description |
|---|---|
| [`assignment1-presentation/`](assignment1-presentation) | Assignment 1: presentation on predictive maintenance as a trending BI application. Covers the downtime problem, the Sense → Predict → Act approach, the Siemens Senseye case study, the reference architecture, the tech stack and the business impact. |
| [`assignment2-report/`](assignment2-report) | Assignment 2: report on BI model development. |

## Assignment 2 at a glance

**Dataset:** NASA C-MAPSS Turbofan Engine Degradation (FD001).

**Tools:** Power BI Desktop, Power Query, DAX, Python (scikit-learn).

| Tier | Model | Question answered |
|---|---|---|
| Descriptive | Fleet Health dashboard | What is happening to the assets? |
| Predictive | Random Forest predicting Remaining Useful Life (RUL) | Which engines will fail soon? |
| Prescriptive | Cost-minimizing maintenance scheduler | When should each engine be serviced? |

**Preprocessing:**
- dropped zero-variance sensors
- applied min-max normalization
- clipped RUL at 125 cycles
- added 30-cycle rolling mean and standard deviation features
- split train and test by engine
