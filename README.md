# EspoCRM – Manual Testing QA Project

Manual QA portfolio project for **[EspoCRM](https://www.espocrm.com/)**, an open-source CRM, tested on the public demo (`demo.us.espocrm.com`).
The detailed work focuses on the **Accounts** module. The other CRM modules are covered at scenario level.

**Tester:** Reham Hesham · [LinkedIn](https://www.linkedin.com/in/reham--hesham/)
**Original testing:** October 2025 · **Documentation revision:** v2.0
**Environment:** Google Chrome · Windows 11

---

## Deliverables

| # | Document | What it contains |
|---|----------|------------------|
| 1 | [Test Plan](01_Test_Plan.docx) | Objective, scope, environment, approach, entry/exit criteria, risks, status definitions |
| 2 | [Test Scenarios](02_Test_Scenarios.xlsx) | 195 scenarios across 11 modules, with traceability to test cases |
| 3 | [Test Cases](03_Test_Cases.xlsx) | 33 detailed Account test cases: preconditions, steps, test data, expected results, priority, status |
| 4 | [Bug Report](04_Bug_Report.xlsx) | 3 reported defects and 3 candidate observations, linked to test cases |
| 5 | [Test Summary Report](05_Test_Summary_Report.docx) | Results, coverage, defect assessment and recommendations |

> GitHub can't preview `.docx` and `.xlsx` files in the browser. Click a file, then **Download raw file** to open it.

---

## Scope

**In scope (detailed test cases):** Accounts: create, edit, delete, search, field validation (name, email, website, phone), boundary values, duplicate detection, relationships with contacts, localization, responsive layout and activity history.

**In scope (scenario level):**

| Module | Scenarios |
|--------|-----------|
| Email | 35 |
| Leads | 31 |
| Opportunities | 30 |
| Accounts | 29 |
| Contacts | 26 |
| Meetings | 12 |
| Tasks | 12 |
| Calls | 11 |
| Calendar | 7 |
| Home, Support | 2 (scope to be defined) |
| **Total** | **195** |

**Out of scope:** performance, security/penetration, automated testing and production sign-off.

---

## Testing techniques

- Functional testing of CRUD flows
- Negative testing and input validation
- Boundary value analysis (field lengths)
- UI / layout and responsive checks
- Localization checks
- Regression planning and traceability (scenario → test case → defect)

---

## Results summary – Accounts module

**Test run (October 2025):** 26 test cases executed: **22 passed, 3 failed**, 1 pending.

**Review (v2.0):** I re-checked every result against its scenario and expected behaviour, and added 7 cases to close coverage gaps.

| Status after review | Test cases |
|---------------------|-----------:|
| Pass | 15 |
| Fail | 1 |
| Re-test required (result conflicts with scenario or requirement) | 9 |
| Designed, pending execution | 8 |
| **Total** | **33** |

---

## Defects found

| ID | Title | Severity |
|----|-------|----------|
| BUG-ACC-001 | Search returns no matches for account names containing special characters (`@`, `#`) | Medium |
| BUG-ACC-002 | Linked contacts remain visible after their account is deleted | High |
| BUG-ACC-003 | Account Details form fields are misaligned | Low |

Also logged as **observations** that still need reproducing: invalid phone format handling, field length limits (name and description), and call activity logging.

---

## Repository structure

```
├── 01_Test_Plan.docx
├── 02_Test_Scenarios.xlsx
├── 03_Test_Cases.xlsx
├── 04_Bug_Report.xlsx
├── 05_Test_Summary_Report.docx
└── README.md
```

---

## Next steps

- Re-test the 9 flagged cases against confirmed requirements
- Execute the 8 new cases (CRUD, search, boundary)
- Reproduce the 3 observations and attach screenshots as evidence
- Retest reported defects after fixes and run regression
