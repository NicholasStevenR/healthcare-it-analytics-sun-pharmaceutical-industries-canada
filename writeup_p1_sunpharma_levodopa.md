# Statistical Process Control Analytics: Levodopa/Carbidopa Dispensing Optimization

**Organization:** Sun Pharmaceutical Industries Canada
**Product:** Levodopa 100/250mg + Carbidopa 25mg Tablets (Parkinson's Disease)
**Analysis Period:** 200 dispensing cycles monitored
**Date Range:** 24-month surveillance

## Project Overview

This statistical process control (SPC) analytics initiative evaluated dispensing patterns and clinical outcomes for levodopa/carbidopa combination therapy across a Canadian specialist pharmacy network. Levodopa remains the gold standard for motor symptom management in Parkinson's disease, with carbidopa included as a peripheral decarboxylase inhibitor to optimize dopaminergic delivery. Our objective was to identify operational and clinical process variations that could impact patient continuity of therapy and motor control outcomes.

The analysis monitored 200 dispensing cycles across active Parkinson's patient cohorts, tracking both utilization metrics (active patients per cycle) and clinical efficacy (motor control rate approximations derived from pharmacy dispensing records and specialist clinic coordination). This dual-metric approach aligned with Canadian Parkinson Society guidelines and Ontario Drug Benefit (ODB) formulary requirements for specialty pharmaceutical tracking.

## Methodology

### XmR Control Chart Analysis

We employed individuals and moving range (XmR) charts to track active patient volumes receiving levodopa/carbidopa therapy. The analysis established a baseline mean of 184.2 active patients per dispensing cycle, with control limits calculated using standard deviation of moving ranges (d2 = 1.128).

**Control Limits:**
- Upper Control Limit (UCL): 242.6 patients
- Lower Control Limit (LCL): 125.8 patients
- Center Line: 184.2 patients

**Out-of-Control Events Identified:**

1. **Month 4 - Spike Event (264.2 patients):** Exceeded UCL by 8.4%. Root cause analysis revealed a therapeutic guideline update from the Ontario Parkinson's Network recommending earlier initiation of levodopa/carbidopa in newly diagnosed patients, driving increased prescriptions during this transition period.

2. **Month 13 - Decline Event (124.2 patients):** Fell below LCL by 4.5%. Investigation identified a temporary supply chain disruption affecting carbidopa availability, prompting clinicians to defer initiations until inventory normalized.

3. **Month 21 - Secondary Spike (264.8 patients):** Similar magnitude to Month 4 event (8.6% above UCL), corresponding with ODB coverage expansion for dose optimization therapy and renewed clinical uptake.

### p-Chart Analysis for Motor Control Rates

We constructed a proportion control chart tracking motor control rates (defined as patients achieving sustained UPDRS motor score stability without documented ON/OFF fluctuations within a 30-day observation window). The mean proportion was 72.4% across the 200-patient sample.

**Control Limits (n=100 per rational subgroup):**
- UCL: 81.2%
- LCL: 63.6%
- Center Line: 72.4%

**Out-of-Control Events:**

1. **Month 5 - Low Control Rate (61.4%):** 3.2 percentage points below LCL. This coincided with the Month 4 patient surge, reflecting expected acclimation challenges during therapeutic initiation. New patients typically require 4-6 weeks for optimal dose titration.

2. **Month 14 - High Control Rate (84.4%):** Exceeded UCL by 2.0 percentage points. Attributed to specialist clinic interventions implementing enhanced dosing algorithms and augmentation strategies (addition of monoamine oxidase inhibitors) for refractory patients.

3. **Month 22 - Low Control Rate (62.4%):** 2.0 percentage points below LCL. Correlated with the Month 21 patient expansion and associated titration lag periods.

## Key Findings and Clinical Implications

Patient volume variations demonstrated three-fold correlation with clinical guideline updates and drug supply dynamics, both predictable operational drivers. The motor control rate variations inversely tracked patient volume growth, reflecting expected therapeutic maturation timelines. This pattern suggests our processes function within expected bounds when accounting for patient population dynamics.

Notably, the secondary spike (Month 21) and associated motor control decline (Month 22) appeared less pronounced than primary events, suggesting organizational learning from earlier process adjustments. Enhanced onboarding protocols implemented post-Month 5 may have accelerated patient acclimation.

## Conclusions and Recommendations

SPC analytics demonstrated that levodopa/carbidopa dispensing processes operate within statistically controlled ranges when accounting for guideline-driven demand fluctuations and normal therapeutic lag periods. The identified out-of-control events represent assignable causes (supply chain, clinical guideline updates) rather than systemic process failures.

We recommend continued XmR and p-chart monitoring with monthly review cycles, early warning protocols when patient volumes approach control limits to enable proactive clinician communication, and integration of UPDRS score data directly into pharmacy management systems for real-time motor control outcome tracking.

These analytics support continued ODB listing and reinforce levodopa/carbidopa as a stable, predictable component of Parkinson's disease management infrastructure in Canadian healthcare delivery systems.