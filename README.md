# 🚰 WaterPay

### Online Water Bill Payment Portal for a Municipal Corporation

**A proposed digital platform for simpler water-bill payments, clearer payment records, and better municipal service monitoring.**

WaterPay is an academic software engineering project that proposes an online water-bill payment portal for a municipal corporation. Citizens would be able to view their quarterly water bills and pay online, while ward officers would have tools to monitor collections and identify unmatched payment records.

<p align="center">
  <strong>Software Engineering & Project Management</strong><br>
  Case Study No. 140 · B.Tech CSE · Semester III
</p>

> **Project status:** The project documents define the requirements, architecture, schedule, testing approach, monitoring plan, and risk register. They do not establish that the portal has been implemented or launched. The 54 test cases are planned; test execution, actual milestone completion, and formal stakeholder sign-off are not yet recorded.

---

## 🌐 01. Project Overview

The case study describes a municipal corporation serving **2.4 lakh (2,40,000) water connections** on a quarterly billing cycle. Bills are currently delivered on paper and payments are made at ward offices. The existing billing system is approximately 15 years old and is maintained by an external vendor.

The case study also reports accumulated arrears of **₹38 crore**. WaterPay proposes an online service that uses billing data exported from the existing system and connects to an external payment gateway.

### 🎯 Project Goal

To make water-bill services more accessible to citizens and improve the corporation's visibility into payment collection and reconciliation.

### 🏢 Intended Users

- **Citizens:** View water bills, make online payments, and access receipts.
- **Ward officers:** Monitor operational and collection information and review unmatched payment records.

---

## 📌 02. Business Context & Key Figures

| Parameter | Case study value |
|---|---:|
| Water connections | 2,40,000 |
| Billing cycle | Quarterly |
| Existing billing system | 15-year-old vendor-maintained system |
| Current billing and payment mode | Paper bills and ward-office payments |
| Accumulated arrears | ₹38 crore |
| First-year arrears recovery target | 10% |
| Target recovery amount | **₹3.8 crore** |
| Delivery constraint | Within 14 weeks |

The first-year recovery target is calculated as:

\[
10\% \times ₹38\text{ crore} = ₹3.8\text{ crore}
\]

The ₹3.8 crore figure is a municipal business target, not a software feature or a guaranteed outcome of the project.

---

## ✨ 03. Key Features

| Feature | Description |
|---|---|
| 🧾 **Online Bill Viewing** | Display the bill amount, due date, and arrears recorded in the imported billing data. |
| 💳 **Online Payment** | Initiate a payment and submit it to an external payment gateway. |
| 🧾 **Payment Receipts** | Generate and display receipts after successful payments. |
| 📱 **SMS E-Bills** | Send e-bills to citizens through SMS, subject to approved contact-data and notification arrangements. |
| 📊 **Ward Officer Dashboard** | Provide ward officers with operational and collection information. |
| 🔄 **Payment Reconciliation** | Identify unmatched payment records to support reconciliation. |

---

## 🗂️ 04. Project Scope

### ✅ In Scope

- Import quarterly billing data from the existing vendor-maintained system.
- Display bill amount, due date, and recorded arrears.
- Support online payment initiation and gateway submission.
- Record payment outcomes and update bill payment status.
- Generate and display receipts for successful payments.
- Send e-bills through SMS.
- Provide a ward officer dashboard.
- Identify unmatched payment records.

### 🚫 Out of Scope

- Replacing or decommissioning the existing legacy billing system.
- Treating the arrears recovery target as a software requirement.
- Introducing business rules or policies that are not specified in the case study or approved through stakeholder decisions.

---

## 🔄 05. System Workflow

The planned WaterPay workflow can be understood in four stages:

| Stage | Process | Description |
|---|---|---|
| 01 | **Billing Data Import** | Receive billing data exported from the existing vendor-maintained system. |
| 02 | **Bill Viewing** | Retrieve imported bill records and display the amount, due date, and recorded arrears. |
| 03 | **Payment Processing** | Submit payment requests to the external gateway and record the returned outcome. |
| 04 | **Receipt & Reconciliation** | Generate receipts for successful payments and identify unmatched payment records. |

### 💳 View-and-Pay Flow

1. The vendor provides a billing data export.
2. WaterPay imports the records into its own bill store.
3. A citizen requests to view a bill.
4. `BillService` retrieves the bill details.
5. The citizen initiates a payment.
6. `PaymentService` submits the request through the `PaymentGateway` interface.
7. WaterPay records the gateway outcome and updates the bill status.
8. `ReceiptService` generates a receipt after a successful payment.

The detailed interaction is documented in the UML sequence diagram. Timeout handling, retry limits, and other unspecified payment policies remain subject to stakeholder clarification.

---

## 🏗️ 06. Architecture & UML Design

The UML design divides WaterPay into focused modules to support **high cohesion and loose coupling**. The following is the documented design baseline, not a claim that these modules have already been implemented.

### 🧩 Main Modules

| Module | Responsibility |
|---|---|
| `VendorExportAdapter` | Imports billing records through the `BillingDataSource` interface. |
| `BillService` | Retrieves bills for citizen display. |
| `PaymentService` | Initiates payments, submits requests, and records payment outcomes. |
| `ReceiptService` | Generates and displays receipts. |
| `EBillNotifier` | Sends e-bills through SMS. |
| `DashboardService` | Provides the ward officer dashboard. |
| `ReconciliationService` | Identifies unmatched payment records. |

### 🔗 Architecture Principles

- **Loose coupling:** Bill display reads from WaterPay's bill store rather than querying the legacy billing system directly.
- **Adapter-based integration:** Vendor-specific export handling is isolated in `VendorExportAdapter`.
- **Gateway abstraction:** Payment processing depends on the external `PaymentGateway` interface.
- **High cohesion:** Each service has a focused responsibility.
- **Entity ownership:** `Bill`, `Payment`, `Receipt`, and `WaterConnection` hold their respective data.

### 📐 UML Deliverables

The UML package includes:

1. Use case diagram
2. Class diagram
3. Sequence diagram for “view and pay a water bill”
4. Activity diagram
5. Bill lifecycle state diagram
6. Cohesion and coupling justification

### 🔁 Bill Lifecycle

The documented bill states are:

`Unpaid` → `PaymentPending` → `Paid`

An unsuccessful gateway outcome moves the bill to `PaymentFailed`, leaving it unpaid. A subsequent payment attempt can return it to `PaymentPending`. Retry limits and timeout policies remain open for stakeholder confirmation.

---

## 📋 07. Requirements Engineering

The Software Requirements Specification (SRS) establishes the requirements baseline.

| Requirement group | Coverage |
|---|---|
| Functional Requirements | 12 — FR-01 to FR-12 |
| Non-Functional Requirements | 8 — NFR-01 to NFR-08 |
| System Constraints | 7 — C-01 to C-07 |
| Stakeholder Open Items | 9 — OI-01 to OI-09 |

The SRS covers vendor data import, bill display, payment processing, receipts, SMS e-bills, ward dashboards, and reconciliation.

It also includes:

- MoSCoW requirement prioritisation.
- A Requirement Traceability Matrix (RTM).
- Measurable metrics for all eight non-functional requirements.

**Open requirement note:** Numeric pass/fail thresholds for seven NFRs remain pending stakeholder confirmation under OI-09. The quarterly capacity figure of 2,40,000 connections is explicitly stated for NFR-04.

---

## 🗓️ 08. Project Planning & Schedule

The baseline project plan contains seven activities and eight zero-duration milestones.

### 📅 Activity Schedule

| ID | Activity | Duration | Dependency |
|---|---|---:|---|
| T1 | Requirements | 2 weeks | — |
| T2 | Vendor data export | 4 weeks | T1 |
| T3 | Portal build | 6 weeks | T1 |
| T4 | Payment gateway onboarding | 5 weeks | T1 |
| T5 | Integration | 2 weeks | T2, T3, T4 |
| T6 | Testing | 2 weeks | T5 |
| T7 | Launch | 1 week | T6 |

### 🛤️ Critical Path & Schedule Buffer

**Critical path:** `T1 → T3 → T5 → T6 → T7`

| Schedule measure | Baseline |
|---|---:|
| Critical-path duration | 13 weeks |
| Project deadline | 14 weeks |
| Remaining schedule buffer | 1 week |
| Vendor data export float (T2) | 2 weeks |
| Gateway onboarding float (T4) | 1 week |

The project plan also includes a Work Breakdown Structure (WBS), dependency/network analysis, critical-path calculations, a Gantt chart, milestone definitions, and role-based resource allocation.

---

## 🧪 09. Testing & Quality Assurance

The Software Testing Plan defines **54 planned test cases**.

| Test group | Test case IDs | Planned cases |
|---|---|---:|
| Functional | TC-01 to TC-35 | 35 |
| Non-Functional | TC-N01 to TC-N12 | 12 |
| Integration | TC-101 to TC-107 | 7 |
| **Total** | | **54** |

### 🔍 Testing Techniques

- **Boundary Value Analysis:** Check values around due-date and amount boundaries.
- **Equivalence Partitioning:** Test representative bill, arrears, contact-data, and gateway-outcome classes.
- **Decision Tables:** Structure arrears and penalty-rule scenarios once the relevant business rules are confirmed.
- **Integration Testing:** Verify the end-to-end bill viewing and payment workflow.
- **Regression Testing:** Check that changes do not break previously verified behaviour.
- **Acceptance Testing:** Support stakeholder review before go-live approval.

### 📏 Quality Measurements

The testing plan defines methods for measuring:

- Defect Removal Efficiency (DRE).
- Defect density.
- Defect counts and severity.
- Test execution progress.

> **Testing status:** All 54 cases are planned. Actual test execution, results, defects, DRE, and defect density are not yet recorded.

---

## ⚠️ 10. Risk Management

The project risk register evaluates risks using:

**Risk Exposure = Probability × Impact**

Key identified risks include:

- Delay in receiving the vendor data export.
- Incorrect bill amounts displayed online.
- Low citizen adoption of online services.
- Payment reconciliation errors.

The risk register includes probability-impact scoring, response strategies, owners, and RMMM planning for priority risks. Actual risk closure status is not recorded because project execution has not yet occurred.

---

## 📊 11. Monitoring & Control

The Monitoring & Control Report defines a weekly approach for comparing planned and actual project progress.

The monitoring baseline covers:

- Milestone completion from M1 to M8.
- Planned versus actual schedule progress.
- Schedule variance and corrective actions.
- Test execution and defect status.
- Open risks, issues, and decisions.
- Approvals required at project stage transitions.

Actual milestone completion is marked **Not Yet Recorded** in the project report. The status template is intended to be updated as execution evidence becomes available.

---

## 📁 12. Project Documentation

The `waterpay/` project folder contains the following documentation deliverables:

| Document | Purpose |
|---|---|
| `WaterPay_SRS.pdf` | Scope, functional and non-functional requirements, constraints, open items, MoSCoW priorities, and traceability. |
| `WaterPay_UML_Package.pdf` | UML diagrams and architecture design rationale. |
| `WaterPay_Software_Project_Plan.pdf` | WBS, dependencies, critical path, Gantt chart, milestones, and resource allocation. |
| `WaterPay_Software_Testing_Plan.pdf` | Testing strategy, planned test cases, test design techniques, and quality metrics. |
| `WaterPay_Software_Project_Monitoring_&_Control_Report.pdf` | Weekly monitoring approach, schedule tracking, milestone baseline, and status reporting. |
| `WaterPay_Risk_Register_&_Closure_Note.pdf` | Risk register, RMMM responses, closure assessment, and outstanding operational activities. |

These documents form the detailed academic and engineering baseline for the WaterPay case study.

---

## 🚀 13. Current Status & Next Steps

The documentation deliverables have been prepared. The project reports do not claim that a working portal has been implemented or deployed.

### 📝 Outstanding Work

1. Resolve or assign owners to stakeholder open items OI-01 to OI-09.
2. Obtain and validate a production-representative vendor data export.
3. Complete payment gateway onboarding and confirm reconciliation inputs.
4. Implement the planned portal modules.
5. Verify the integrated bill viewing and payment workflow.
6. Execute the 54 planned test cases and record quality evidence.
7. Obtain formal go-live approval.
8. Launch the portal and complete operational handover.

The project baseline targets launch by the end of Week 13, within the 14-week deadline. Actual completion remains subject to execution and approval.

---

## 🎓 14. Project Information

| Detail | Description |
|---|---|
| Project Name | WaterPay |
| Case Study Number | 140 |
| Subject | Software Engineering & Project Management |
| Domain | Municipal Services / E-Governance |
| Project Type | Online Water Bill Payment Portal |
| Primary Users | Citizens and Ward Officers |
| Academic Programme | B.Tech CSE, Semester III |
| Institution | ITM Skills University, School of Future Tech |

## 👩‍💻 Author

**Sanika Kangane**  
B.Tech — Computer Science and Engineering  
ITM Skills University

---

<p align="center">

## 🚰 WaterPay

*Making municipal water-bill services more accessible, transparent, and manageable.*

**Software Engineering & Project Management · Case Study No. 140**

</p>
