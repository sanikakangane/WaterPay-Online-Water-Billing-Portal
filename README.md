# 🚰 WaterPay

### Online Water Bill Payment Portal

WaterPay is a proposed online water bill payment portal for a municipal corporation. The system is intended to make water bill payments more convenient for citizens and provide ward officers with better visibility into collections and payment records.

The project is prepared as a **Software Engineering & Project Management** case study. The proposed solution works alongside the municipality's existing billing system by using exported billing data and an external payment gateway.

> **Project status:** This repository contains the project documentation and proposed system design. The application has not yet been confirmed as implemented or launched. Test cases are planned and have not yet been executed.

---

## ✨ 1. Project Overview

The municipality currently relies on a legacy billing system maintained by an external vendor. WaterPay proposes a separate online portal through which citizens can view their water bills and make payments.

The portal is also intended to support ward-level monitoring and help identify payment records that do not match the billing records.

### 🎯 Project Objectives

- Make water bill information easier for citizens to access.
- Provide an online channel for water bill payments.
- Display bill amounts, due dates, and outstanding arrears clearly.
- Generate receipts for successful payments.
- Support SMS-based e-bill notifications.
- Give ward officers access to collection information.
- Help identify unmatched payment records for reconciliation.

---

## 📊 2. Business Context

The case study identifies the following business context:

| Item | Case Study Information |
|---|---:|
| Water connections | 2,40,000 |
| Billing cycle | Quarterly |
| Outstanding arrears | ₹38 crore |
| Age of legacy billing system | Approximately 15 years |
| First-year arrears recovery target | 10% |
| Target value | ₹3.8 crore |
| Planned delivery period | 14 weeks |

The arrears recovery figure is a **business target**, not a guaranteed outcome or a software feature. Actual recovery would depend on citizen adoption, payment activity, and municipal processes.

---

## 💡 3. Key Features

### 👤 Citizen Features

- **View water bills:** Access available bill information using the relevant water connection details.
- **Check outstanding amounts:** View the bill amount, due date, and arrears displayed by the system.
- **Pay bills online:** Initiate payment through an external payment gateway.
- **View payment status:** See the recorded outcome of a payment attempt.
- **Access receipts:** View a receipt after a successful payment.
- **Receive e-bills:** Receive water bill notifications through SMS.

### 🏢 Ward Officer Features

- **Collection dashboard:** Review available ward-level collection information.
- **Payment monitoring:** Review payment records and their statuses.
- **Reconciliation support:** Identify records where payment information does not match the corresponding billing information.

---

## 🔄 4. Proposed System Workflow

The following steps describe the planned bill payment process:

1. The existing billing vendor exports the municipal billing data.
2. WaterPay imports the exported records through the vendor data adapter.
3. A citizen accesses the portal and views the available water bill details.
4. The citizen chooses to make an online payment.
5. WaterPay sends the payment request to the external payment gateway.
6. The gateway returns the payment outcome.
7. WaterPay records the outcome and updates the bill status.
8. When payment is successful, the system makes the receipt available.
9. Ward officers use the dashboard and reconciliation functions to review collection information and unmatched records.

**Important:** Payment timeout handling, retry rules, and certain reconciliation rules remain subject to confirmation in the project requirements.

---

## 🏗️ 5. System Architecture

The proposed system separates responsibilities into modules. This makes the design easier to understand and keeps external integrations separate from the main application services.

| Module | Responsibility |
|---|---|
| `VendorExportAdapter` | Imports billing data supplied by the existing vendor. |
| `BillService` | Retrieves and provides bill information. |
| `PaymentService` | Coordinates payment requests and records gateway outcomes. |
| `ReceiptService` | Makes receipts available after successful payments. |
| `EBillNotifier` | Supports SMS-based e-bill notifications. |
| `DashboardService` | Provides information for the ward officer dashboard. |
| `ReconciliationService` | Helps identify unmatched payment records. |

### 🔌 Key Interfaces

- `BillingDataSource` — separates the application from the source of billing data.
- `PaymentGateway` — separates payment processing logic from the external gateway provider.

### 🧾 Main Data Entities

The design includes the following main entities:

- `WaterConnection`
- `Bill`
- `Payment`
- `Receipt`

### 🔖 Bill Payment States

The proposed bill lifecycle includes these states:

`Unpaid` → `PaymentPending` → `Paid`

A payment attempt may also result in:

`PaymentPending` → `PaymentFailed`

The detailed retry and timeout policies are listed as open requirements and must be confirmed before implementation.

---

## 📌 6. Project Scope

### ✅ Included in Scope

- Importing billing data from vendor exports.
- Displaying water bill details.
- Displaying due dates and outstanding arrears.
- Processing online payments through an external gateway.
- Recording payment outcomes and updating payment status.
- Providing receipts after successful payments.
- Sending SMS e-bill notifications.
- Providing a ward officer dashboard.
- Identifying unmatched payment records.

### 🚫 Outside the Current Scope

- Replacing the municipality's existing legacy billing system.
- Implementing business rules that have not been approved.
- Treating unresolved requirements as confirmed system behaviour.

---

## 📝 7. Requirements Engineering

The project requirements are organised into the following groups:

| Requirement Group | Count |
|---|---:|
| Functional Requirements (FR) | 12 |
| Non-Functional Requirements (NFR) | 8 |
| Constraints (C) | 7 |
| Open Items (OI) | 9 |

The Software Requirements Specification uses **MoSCoW prioritisation** and a **Requirements Traceability Matrix (RTM)** to organise and track requirements.

Some requirement details still need stakeholder confirmation. In particular, measurable pass/fail thresholds for several non-functional requirements remain open. The quarterly capacity context of 2,40,000 water connections is identified in the requirements documentation.

---

## 📅 8. Project Schedule

The proposed project delivery window is **14 weeks**.

| Task | Activity | Duration |
|---|---|---:|
| T1 | Requirements | 2 weeks |
| T2 | Vendor export | 4 weeks |
| T3 | Portal development | 6 weeks |
| T4 | Payment gateway onboarding | 5 weeks |
| T5 | Integration | 2 weeks |
| T6 | Testing | 2 weeks |
| T7 | Launch | 1 week |

### Critical Path

The planned critical path is:

`T1 → T3 → T5 → T6 → T7`

The baseline critical path is 13 weeks, leaving a planned one-week buffer within the 14-week delivery window. The vendor export and payment gateway onboarding activities have schedule float as documented in the project plan.

**Schedule note:** These are baseline estimates. Actual milestone completion dates have not yet been recorded.

---

## 🧪 9. Testing & Quality Assurance

The Software Testing Plan defines **54 planned test cases**.

| Test Category | Planned Test Cases |
|---|---:|
| Functional | 35 |
| Non-functional | 12 |
| Integration | 7 |
| **Total** | **54** |

### Testing Techniques

The planned approach includes:

- Boundary Value Analysis
- Equivalence Partitioning
- Decision Table Testing
- Integration Testing
- Regression Testing
- Acceptance Testing

The plan also identifies quality measures such as defect tracking and Defect Removal Efficiency (DRE).

> **Testing status:** The test cases are planned, not executed. Test results, defect density, and DRE values have not yet been recorded. Some test thresholds and business rules require confirmation.

---

## ⚠️ 10. Risk Management

The project risk documentation identifies risks that may affect delivery and system quality.

| Risk | Potential Effect | Planned Response |
|---|---|---|
| Delay in vendor data export | May delay integration and the overall schedule. | Track vendor dependencies and follow up on export readiness. |
| Incorrect bill amount display | May reduce citizen trust and lead to payment disputes. | Validate imported billing data and test bill calculations and displays against approved records. |
| Low citizen adoption | May limit the use and expected benefits of the portal. | Plan citizen communication and clear usage guidance. |
| Payment reconciliation errors | May create differences between payment and billing records. | Include reconciliation checks and monitor unmatched records. |

The risk register uses probability and impact to assess risk exposure and documents mitigation, monitoring, and response actions.

---

## 📈 11. Monitoring & Control

The project monitoring and control report defines a weekly review approach. The planned review includes:

- Planned work compared with actual progress.
- Milestone status for M1–M8.
- Schedule variance.
- Test execution and defect status.
- Current risks, issues, and decisions.
- Required reviews and approvals.

Actual milestone completion, project performance values, and stakeholder sign-offs are **not yet recorded**.

---

## 📂 12. Repository Structure

The project documentation is organised in the `waterpay/` folder.

```text
WaterPay/
│
├── README.md
│
└── waterpay/
    ├── WaterPay_SRS.pdf
    ├── WaterPay_UML_Package.pdf
    ├── WaterPay_Software_Project_Plan.pdf
    ├── WaterPay_Software_Testing_Plan.pdf
    ├── WaterPay_Software_Project_Monitoring_&_Control_Report.pdf
    └── WaterPay_Risk_Register_&_Closure_Note.pdf
```

### 📚 Document Guide

| Document | Purpose |
|---|---|
| `WaterPay_SRS.pdf` | Defines the system requirements, priorities, constraints, and open items. |
| `WaterPay_UML_Package.pdf` | Presents the proposed system structure and UML diagrams. |
| `WaterPay_Software_Project_Plan.pdf` | Describes the project activities, schedule, dependencies, and milestones. |
| `WaterPay_Software_Testing_Plan.pdf` | Defines the testing approach and planned test cases. |
| `WaterPay_Software_Project_Monitoring_&_Control_Report.pdf` | Describes the planned project monitoring and control process. |
| `WaterPay_Risk_Register_&_Closure_Note.pdf` | Records project risks, response plans, and closure-related notes. |

---

## 🚀 13. Current Status & Next Steps

The current deliverable is a **project documentation and design baseline**. The proposed portal is not represented as a completed or deployed application.

### Completed Documentation Work

- Project requirements documentation.
- Proposed architecture and UML design.
- Project schedule and milestone planning.
- Software testing strategy and planned test cases.
- Risk register and response planning.
- Project monitoring and control approach.

### Next Steps

1. Confirm the open requirements with the relevant stakeholders.
2. Finalise payment gateway, vendor export, and reconciliation details.
3. Implement the portal and its planned modules.
4. Integrate the vendor billing data and external payment gateway.
5. Execute the planned test cases and record results.
6. Review project readiness and obtain the required approvals before launch.

---

## 🎓 14. Project Details

| Detail | Information |
|---|---|
| **Project Name** | WaterPay |
| **Case Study Number** | 140 |
| **Subject** | Software Engineering & Project Management |
| **Programme** | B.Tech Computer Science and Engineering |
| **Semester** | III |
| **Institution** | ITM Skills University |
| **Project Domain** | Municipal Services / E-Governance |
| **Project Type** | Online Water Bill Payment Portal |
| **Planned Duration** | 14 Weeks |

### 👩‍💻 Author

**Sanika Kangane**  
B.Tech Computer Science and Engineering  
ITM Skills University

---

<p align="center">
  <strong>🚰 WaterPay</strong><br><br>
  <em>Simplifying municipal water bill payments.</em>
</p>
