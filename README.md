# 🧪 EspoCRM – Manual Testing QA Project

![Manual Testing](https://img.shields.io/badge/Testing-Manual-blue)
![Scenarios](https://img.shields.io/badge/Test%20Scenarios-195-informational)
![Test Cases](https://img.shields.io/badge/Test%20Cases-33-informational)
![Defects](https://img.shields.io/badge/Defects%20Reported-3-red)
![Modules](https://img.shields.io/badge/CRM%20Modules-11-success)
![Browser](https://img.shields.io/badge/Chrome-Windows%2011-lightgrey)

End-to-end manual QA of **[EspoCRM](https://www.espocrm.com/)**, an open-source CRM, on its public demo.
The project covers the full test life cycle: **test plan → scenarios → test cases → execution → bug reports → summary report**, with traceability from every scenario to its test cases and defects.

**Tester:** Reham Hesham · [LinkedIn](https://www.linkedin.com/in/reham--hesham/)

---

## ✨ Highlights

- **195 test scenarios** across 11 CRM modules, from Accounts and Leads to Email and Calendar
- **33 detailed test cases** for the Accounts module, each with preconditions, steps, test data, expected results and priority
- **3 defects reported**, including a **High-severity** data-integrity issue: linked contacts stay visible after their account is deleted
- **Results review:** every result was re-checked against its scenario and expected behaviour. 9 conflicting results were caught and flagged for re-test instead of being counted as passes.
- **Traceability:** scenario ID → test case ID → defect ID across all deliverables

---

## 📂 Deliverables

| # | Document | What it contains | Read online |
|---|----------|------------------|-------------|
| 1 | [Test Plan](01_Test_Plan.docx) | Objective, scope, environment, approach, entry/exit criteria, risks, status definitions | |
| 2 | [Test Scenarios](02_Test_Scenarios.xlsx) | 195 scenarios across 11 modules, linked to test cases | [PDF](pdf/02_Test_Scenarios.pdf) |
| 3 | [Test Cases](03_Test_Cases.xlsx) | 33 Account test cases with steps, data, expected results, priority and status | [PDF](pdf/03_Test_Cases.pdf) |
| 4 | [Bug Report](04_Bug_Report.xlsx) | 3 defects and 3 observations with severity, steps and linked test cases | [PDF](pdf/04_Bug_Report.pdf) |
| 5 | [Test Summary Report](05_Test_Summary_Report.docx) | Results, coverage, defect assessment and release recommendation | |

---

## 🎯 Scope

**Detailed test cases – Accounts:** create, edit, delete, search, field validation (name, email, website, phone), boundary values, duplicate detection, relationship with contacts, localization, responsive layout and activity history.

**Scenario-level coverage – 195 scenarios:**

```mermaid
pie showData
    title Test scenarios by module
    "Email" : 35
    "Leads" : 31
    "Opportunities" : 30
    "Accounts" : 29
    "Contacts" : 26
    "Meetings" : 12
    "Tasks" : 12
    "Calls" : 11
    "Calendar" : 7
    "Home & Support" : 2
```

**Out of scope:** performance, security/penetration and automated testing.

---

## 🛠️ Testing techniques

| Technique | Example from this project |
|-----------|---------------------------|
| Functional testing | Create, edit, delete and search accounts |
| Negative testing | Blank mandatory Name, invalid email `reham123`, invalid URL `google`, phone `abc` |
| Boundary value analysis | Maximum length of Name and Description fields |
| Equivalence partitioning | Valid vs invalid email, URL and phone formats |
| UI / responsive testing | Account Details layout on desktop, tablet and mobile; form alignment |
| Integration testing | Account ↔ Contact relationship after deletion |
| Localization testing | Labels and error messages after switching the interface to Arabic |
| Special-character handling | `& % ' " < >` in text fields; `@` and `#` in search |

---

## 📊 Results – Accounts module

**Test run (October 2025):** 26 test cases executed: **22 passed, 3 failed**, 1 pending.

**Review (v2.0):** every result was re-checked against its scenario and expected behaviour, and 7 cases were added to close coverage gaps (CRUD, search, boundary values).

```mermaid
pie showData
    title Account test cases after review (33)
    "Pass" : 15
    "Fail" : 1
    "Re-test required" : 9
    "Pending execution" : 8
```

| Status after review | Test cases |
|---------------------|-----------:|
| ✅ Pass | 15 |
| ❌ Fail | 1 |
| 🔁 Re-test required (result conflicts with scenario or requirement) | 9 |
| ⏳ Designed, pending execution | 8 |
| **Total** | **33** |

---

## 🐞 Defects found

| ID | Title | Severity | Linked case |
|----|-------|----------|-------------|
| BUG-ACC-002 | Linked contacts remain visible after their account is deleted | 🔴 High | TC-ACC-030 |
| BUG-ACC-001 | Search returns no matches for account names containing `@` or `#` | 🟠 Medium | TC-ACC-029 |
| BUG-ACC-003 | Account Details form fields are misaligned | 🟡 Low | TC-ACC-031 |

**Observations logged for reproduction:** invalid phone format handling (TC-ACC-007), field length limits for Name and Description (TC-ACC-020, 032, 033), and call activity logging (TC-ACC-026).

---

## 🔍 What the review caught

Re-checking the results against the requirements found real inconsistencies, for example:

- A **valid** email address was expected to be **rejected**
- Mandatory Name and Website validation passed at test-case level but failed at scenario level
- A server-failure scenario was marked Pass while its test case had not been run

Each one was flagged for re-test rather than counted as a pass, so the reported pass rate reflects only confirmed results.

---

## 🧭 Environment

| Item | Value |
|------|-------|
| Application | EspoCRM public demo (`demo.us.espocrm.com`) |
| Browser | Google Chrome |
| OS | Windows 11 |
| Test data | Disposable synthetic records |

---

## 📁 Repository structure

```
├── 01_Test_Plan.docx
├── 02_Test_Scenarios.xlsx
├── 03_Test_Cases.xlsx
├── 04_Bug_Report.xlsx
├── 05_Test_Summary_Report.docx
├── pdf/                 # PDF copies to read on GitHub
└── README.md
```

---

## ⏭️ Next test cycle

- [ ] Re-test the 9 flagged cases against confirmed requirements
- [ ] Execute the 8 new cases (CRUD, search, boundary)
- [ ] Reproduce the 3 observations and attach screenshots
- [ ] Re-test the defects after fixes and run regression

---

## 🔗 More QA projects

- [Bug Reporting – Jisr Mobile App](https://github.com/RehamHesham224/Bug-Reporting-Jisr-Mobile-App): exploratory testing of an HR mobile app on iOS, with 10 documented bugs
- [Bug Reporting – Udemy Website](https://github.com/RehamHesham224/Udemy-Website-Bug-Report): Arabic (RTL) localization and network bugs in the Udemy video player
- [SauceDemo Selenium Automation](https://github.com/RehamHesham224/saucedemo-selenium-automation): UI test automation with Selenium
