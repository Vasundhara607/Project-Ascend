# Project-Ascend
Project Ascend — Loan Underwriting Process Redesign

A business process analysis and redesign of the loan underwriting workflow at 8010LendingCo, a direct mortgage lender case study. The work covers current-state process modeling, pain point analysis, a metrics framework, and the business case for a multi-agent automation solution with human-in-the-loop controls.


The business

8010LendingCo is a direct mortgage lender focused on primary residence, conforming, and jumbo loans. Revenue comes from premiums on conforming loan sales and interest on jumbo loans, with the business tracked against pull-through rate, time to decision, gain-on-sale margin (GOSM), loan default rate, and net interest margin.

**Process scope**

Process: Loan underwriting. 
Customer: Home buyers. 
Starts: Receipt of the loan application. 
Ends: Notification of approval or declination

**Problem to be solved**

Applicants are buying a sense of security — but the current process delivers uncertainty. Communication is exception-driven: applicants hear from the lender when something is wrong, when they're rejected, or when they're approved, and hear nothing in between. Meanwhile, a single coordinator role carries the entire workflow.


**Current state**

BPMN model across four internal roles (Loan Processing Coordinator, Auditor, Underwriter, Manager) and two external parties (Applicant, Appraiser). Full-resolution vector: as-is-process.svg

**Findings**

1. The LPC is a single-threaded hub.
Routing, tracking, and applicant reminders all funnel through one role, which bottlenecks the entire process.

2. Communication with the applicant is exception-driven.
The applicant is contacted only on error, rejection, or approval — leaving long silent stretches during which they have no visibility into status.

3. The Manager rubber-stamps every rejection.
A managerial approval sits on the decline path that adds no decision value, extending cycle time on the applications that are already going nowhere.


**Future state**
Automate the coordinator's routing, tracking, and reminder tasks. The Auditor becomes the human in the loop partnering with the AI system, rather than the LPC being a manual relay.
Add applicant touchpoints. Status notifications at each milestone plus timed reminders replace the silence, targeting Application Decision Notification time and Customer Effort Score.
Move final rejection authority to the Underwriter, post-appraisal. Removes the non-value-added managerial handoff from the decline path.


Solution design

A multi-agent system combining machine learning models with rules-based engines, following the CRISP-DM lifecycle.

Machine learning (requires training data)

Agent Function: Learns from document classification. Identifies document type (W-2, pay stub, bank statement). Labeled examples across formats and quality levels. OCR + data extraction: Reads documents and pulls specific fields (salary, employer, balances). Documents with human-marked field locations. Cross-reference + anomaly detection. Compares applicant statements against document contents, flags mismatches. Past applications paired with their documents

Rules-based (no training needed)

EngineFunctionDocument completenessChecks required documents per loan type against a defined checklistWorkflow orchestrationRoutes applications, tracks deadlines, sends reminders and notifications

Interface contract

Inputs


PDF/JPEG documents from the FinTech provider
Application fields (name, income, etc.)
Appraisal results from the appraiser
Resubmitted documents from the applicant
Auditor instructions


Outputs


Loan record with ID and timestamps
Data cross-reference results
Appraisal dispatch requests
Status notifications (10+)
Automated reminders (days 3, 5, 7)

Design was anchored in responsible AI principles: transparency, fairness, explainability, non-discrimination, robustness, privacy, reliability, data protection, and accountability.


Methods and tools

Methods: BPMN 2.0 process modeling (swim lanes, gateways, timer events, message flows) · as-is / to-be analysis · process scoping and boundary definition · pain point and root-cause analysis · KPI definition · business requirements documentation · CRISP-DM · AI governance and risk assessment

**Scope and limitations**

Worth stating plainly, since it shapes how the artifacts here should be read:


This is an analysis and design project, not an implementation. No system was built, trained, or deployed.
No measured outcomes exist. The metrics framework defines what to track; it was never baselined against real operational data, and there are no before/after results. Improvement claims in this repo are design rationale, not evidence.
8010LendingCo is a case study company, not a real client. Process details come from the case, not from field observation.
The 85% confidence threshold is a design decision, not an empirically tuned value.
