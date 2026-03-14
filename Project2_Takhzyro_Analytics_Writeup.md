# Takhzyro (Lanadelumab) Active Patients and HAE Attack-Free Rate SPC Analytics

## Project Overview

I developed a real-world evidence (RWE) surveillance system to monitor Takhzyro (lanadelumab) patient census growth and prophylaxis efficacy across Canadian hereditary angioedema (HAE) treatment centres. This strategic analytics initiative supported Takeda Canada's rare disease franchise in demonstrating clinical value, market penetration, and treatment optimization outcomes essential for pCPA submissions and provincial formulary decisions.

## Methodology

I implemented a dual SPC framework designed to capture both market adoption and therapeutic efficacy signals in a niche rare disease setting:

**XmR Control Chart (Active Patients):** I tracked monthly active Takhzyro patient census across all Canadian HAE centres over a 24-month period, establishing control limits around X-bar = 84.2 active patients per month. This enabled real-time monitoring of patient enrollment trends and centre utilization patterns.

**p-Chart (Quarterly Attack-Free Rate):** I constructed a proportion control chart measuring the percentage of Takhzyro-treated patients achieving attack-free status in quarterly intervals (p-bar = 72.4%, n = 200). This metric directly translated prophylactic efficacy into business-relevant outcomes for payers and clinicians.

## Key Findings & Out-of-Control Events

The XmR chart revealed three significant process shifts:
- **Month 5 (Above UCL):** HAE registry expansion and positive HELP OLE long-term data supporting broader reimbursement access accelerated patient enrollment beyond baseline expectations
- **Month 14 (Below LCL):** COVID-19 clinic disruption in rare disease centres created temporary patient identification and monitoring gaps
- **Month 22 (Above UCL):** pCPA pan-Canadian listing approval coupled with provincial formulary inclusion drove sustained patient acquisition growth

The p-chart demonstrated clinically meaningful persistence patterns:
- **Month 6 (Below LCL):** COVID-driven anxiety amplified HAE attack triggers, reducing attack-free rate despite consistent dosing
- **Month 15 (Above UCL):** Takhzyro dose optimization protocols and HAEI Canada patient programme implementation enhanced prophylactic control
- **Month 23 (Below LCL):** Seasonal cold weather attack clustering temporarily reduced population-level attack-free rates

## Tools & Technical Implementation

I built the complete analytics infrastructure using Python with specialized libraries for SPC computation and rare disease registry data management. Integration with HAE treatment centre EHRs and Canadian rare disease registries ensured data accuracy and clinical validity. Visualization dashboards enabled real-time monitoring by medical affairs and market access teams.

## Business Impact

This project delivered three tangible strategic outcomes:
1. **pCPA Resubmission Support:** Quarterly attack-free rate trends provided compelling evidence for CADTH review and successful pan-Canadian formulary listing
2. **MSL Rare Disease Engagement:** Out-of-control event analysis informed MSL specialist messaging on efficacy optimization and patient support services
3. **HAEI Canada Partnership Strategy:** Patient census growth aligned partnership expansion with actual treatment centre capacity and patient population needs

This work demonstrates my capability to apply advanced analytics methodologies in complex, data-constrained rare disease environments while delivering outcomes that directly influence reimbursement and clinical adoption decisions.
