# Entyvio (Vedolizumab) New Starts and 12-Month Persistence SPC Analytics

## Project Overview

I led a comprehensive statistical process control (SPC) analytics initiative to monitor real-world uptake and long-term persistence of Entyvio (vedolizumab) across Canadian IBD treatment centres. This project directly supported Takeda Canada's medical affairs team in understanding market dynamics, patient retention patterns, and competitive positioning within the inflammatory bowel disease (Crohn's disease and ulcerative colitis) space.

## Methodology

I employed dual SPC charting approaches to capture both initiation and durability signals:

**XmR Control Chart (New Starts):** I constructed an individuals and moving range chart tracking monthly new patient starts across all Canadian IBD centres over a 24-month surveillance period. The control limits were established around X-bar = 184.2 new starts per month, enabling early detection of process shifts.

**p-Chart (12-Month Persistence):** I developed a proportion control chart monitoring the percentage of Entyvio-initiated patients who remained on therapy at 12 months (p-bar = 74.4%, n = 400), capturing treatment adherence and durability signals.

## Key Findings & Out-of-Control Events

The XmR chart revealed three critical business inflection points:
- **Month 5 (Below LCL):** COVID-19 driven GI endoscopy moratorium and IBD clinic suspension created a detection bottleneck, reducing new patient identification
- **Month 14 (Above UCL):** Entyvio subcutaneous formulation approval coupled with VISIBLE-1 Crohn's label expansion drove market acceleration
- **Month 22 (Below LCL):** pCPA biosimilar vedolizumab negotiation uncertainty dampened prescriber confidence and patient initiation

The p-chart similarly identified persistence inflection points:
- **Month 6 (Below LCL):** COVID-related steroid bridging protocols and loss to follow-up compromised 12-month persistence rates
- **Month 15 (Above UCL):** TakedaCares patient support programme and IBD nurse navigator integration improved retention
- **Month 23 (Below LCL):** Biosimilar market entry anxiety prompted patient switches and early discontinuations

## Tools & Technical Implementation

I developed the entire analytics pipeline in Python, leveraging pandas for data management, numpy for statistical computation, and matplotlib for control chart visualization. Data sources included Canadian drug plan claims, IBD centre registries, and pharmacy dispensing records to ensure real-world accuracy.

## Business Impact

This project directly informed three critical strategic initiatives:
1. **MSL Territory Planning:** Out-of-control events guided medical science liaison deployment and messaging prioritization
2. **IBD Centre Tiering Strategy:** Persistence metrics enabled risk-based engagement models and support intensity allocation
3. **Biosimilar Defence Planning:** Early warning signals from Month 22 allowed proactive MSL messaging before competitive generic erosion

This work exemplifies my ability to translate statistical control methodologies into actionable medical affairs intelligence, balancing analytical rigor with commercial pragmatism.
