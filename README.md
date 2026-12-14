# Computer-Shop-Manual-testing
Manual Software Testing portfolio featuring 123 structured Test Cases (Excel) and 10 Jira Bug Reports for a Computer Shop Management &amp; POS System.

# Computer Shop Management & POS System - Manual Testing Portfolio

## 📌 Project Overview
This repository presents a complete end-to-end manual software testing portfolio for a **Computer Shop Management & Point of Sale (POS) System**. It includes **123 structured Test Cases** across 6 core functional modules and **10 detailed Bug Reports** exported from Jira, validating business logic, data integrity, input validation, and inventory/sales workflows.

## 🎯 Modules & Test Coverage (123 Test Cases)
* **Authentication (`Login` — 22 TCs):** Valid/invalid login scenarios, keyboard submission (`Enter`), "Remember shop code" persistence, password masking/copy protection, session handling, and unauthorized access prevention.
* **Account Security (`Change Password` — 14 TCs):** Password policy enforcement (minimum 6 alphanumeric characters), current vs. new password validation, confirmation matching, and re-login verification.
* **Catalog Management (`Categories` — 16 TCs):** Adding and updating categories, duplicate name validation, and Active/Inactive status visibility in product forms.
* **Product Management (`Valid Products` — 26 TCs & `Invalid Products` — 23 TCs):** Auto-generated item codes, product types (*Main device, Installable component, Standalone product*), decimal price/cost precision, stock status badges, price change history logs, and negative/boundary validations.
* **Sales & Billing (`Sales Invoice` — 22 TCs):** Cash vs. registered customer invoices, multi-item totals, automatic stock deduction, below-cost selling warnings, and multi-method payment tracking (*Cash, InstaPay, Card/Visa, Bank Transfer*, partial & split payments).

## 🐞 Reported Defects Summary (Jira — 10 Bugs)
All defects were logged and tracked in Jira under project key **`CSB`** (`CSB-1` to `CSB-10`):

| Issue Key | Summary | Priority | Status |
| :--- | :--- | :---: | :---: |
| **CSB-1** | Forgot Password Button Is Missing on the Login Page | High | To Do |
| **CSB-2** | Delete Button Is Missing from the Categories Page | Medium | To Do |
| **CSB-3** | Barcode Field Accepts Alphabetic Characters Instead of Numeric Values Only | High | To Do |
| **CSB-4** | System Allows Duplicate Barcodes for Multiple Products | High | To Do |
| **CSB-5** | Field Accepts Inconsistent Arabic and English Numerals | Low | To Do |
| **CSB-6** | The opening quantity field accepts a decimal number | Medium | To Do |
| **CSB-7** | Numeric Fields Do Not Allow Users to Remove the Default Zero Using Backspace | Low | To Do |
| **CSB-8** | Description Field Displays Text in a Single Line Instead of Multiple Lines | Medium | To Do |
| **CSB-9** | The opening purchase cost and default selling price fields Round Decimal Values in Numeric Fields | Medium | To Do |
| **CSB-10** | Placeholder Text Is Not Fully Visible in the customer name Field | Low | To Do |

## 🛠️ Tools & Testing Techniques
* **Test Design & Execution:** Microsoft Excel (`Computer_Shop_Test_Cases.xlsx`)
* **Defect Tracking:** Jira (`Computer_Shop_Bugs.csv` & PDF Export)
* **Test Design Techniques:** Equivalence Partitioning (EP), Boundary Value Analysis (BVA), State Transition Testing, and Negative/UI Testing

## 📂 Repository Structure
* `Test_Cases/` — Contains `Computer_Shop_Test_Cases.xlsx` organized into 6 module sheets with Prerequisites, Steps, Expected Results, Actual Results, Priority, and Execution Status.
* `Bug_Reports/` — Contains exported Jira defect reports (`Computer_Shop_Bugs.csv` and detailed PDF report).
* `Evidence/` — Screenshots and screen recordings mapped to each Bug ID (`CSB-1` to `CSB-10`).

## 📊 Execution & Defect Metrics
* **Total Test Cases Designed:** 123
* **Total Defects Reported:** 10 (3 High, 4 Medium, 3 Low)
