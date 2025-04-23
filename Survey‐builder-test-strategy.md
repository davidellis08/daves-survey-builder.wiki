Welcome to the daves-survey-builder wiki!

# 🧪 Quality Assurance Plan – Survey System

## 📋 Overview

This QA plan outlines the approach for testing the survey system, which allows users to create, distribute, and analyze surveys. The system supports section-based surveys, multi-page layouts, anonymous submissions, analytics, and review-before-submission functionality.

---

## 🧭 Objectives

- Ensure all critical functionalities work as expected across devices and browsers.
- Validate user flows for survey creation, completion, and analytics.
- Guarantee system stability via regression testing.
- Verify API endpoints for correctness and robustness.
- Provide clear documentation and traceability from scenarios to execution.

---

## 📦 Scope

### ✅ In Scope
- Survey creation with sections, pages, and question types
- Anonymous response collection and review
- Multi-page survey navigation
- Survey response analytics
- Admin access and management

### ❌ Out of Scope
- User authentication (assumed handled separately)
- Localization/translation
- Mobile app (if applicable) — unless specifically requested

---

## 🔧 Tools

| Purpose                   | Tool/Platform    |
|---------------------------|------------------|
| Manual test execution     | Google Sheets     |
| Test case design (BDD)    | Gherkin (Given/When/Then) |
| API testing & automation  | Postman (and Newman for CLI) |
| Test management           | Google Drive + Confluence |
| Documentation             | Confluence        |
| Defect tracking           | Jira / GitHub Issues (as used by dev team) |

---

## 🛠️ Test Types

### 1. Functional Testing
- Based on user stories, features, and acceptance criteria
- Both manual and automated (API level)

### 2. Regression Testing
- Google Sheets-based regression pack updated with each sprint

### 3. API Testing
- Using Postman to validate all provided endpoints
- Positive, negative, and edge-case validation

### 4. Usability & UX Feedback
- Manual checks for multi-page navigation, review UX, and survey clarity

---

## 🧾 Test Artifacts

- **Gherkin Scenarios**: Stored in Confluence & Google Sheets
- **Manual Test Cases**: Execution tracked in Google Sheets
- **Automated API Tests**: Postman collection (stored in Git repo or shared drive)
- **Bug Reports**: Logged in Jira with link to scenario/test case
- **Test Evidence**: Screenshots and results stored in shared Google Drive folder

---

## 🔁 Test Cycles

### 🔹 Test Cycle 1 – Feature Validation
- Manual validation of each core feature as it is delivered
- Bug reports filed immediately

### 🔹 Test Cycle 2 – Regression Pack Run
- Run full Google Sheets regression pack before UAT/demo

### 🔹 Test Cycle 3 – API Validation
- Run Postman collection against staging before production deployment

---

## 📊 Entry and Exit Criteria

### ✅ Entry Criteria
- Features deployed to staging
- APIs accessible with stable test data
- Functional requirements defined

### ✅ Exit Criteria
- All critical tests passed
- No critical/high severity bugs open
- Regression pack completed
- Automated tests passed (Postman)

---

## 👥 Roles & Responsibilities

| Role          | Responsibility                           |
|---------------|-------------------------------------------|
| QA Lead       | Test planning, process setup, reporting   |
| Manual Tester | Execute manual test cases, log defects    |
| Automation QA | Build and run Postman tests               |
| Developer     | Fix bugs and support with test data       |
| Product Owner | Provide business logic and acceptance criteria |

---

## 📌 Risks & Mitigations

| Risk                              | Mitigation                                    |
|-----------------------------------|-----------------------------------------------|
| Late delivery of features         | Daily syncs, flag blockers early              |
| Incomplete acceptance criteria    | Review stories together before sprint start   |
| Anonymous submission not traceable | Test with dummy data, confirm encryption/logs |

---

## 📅 Timeline Overview (Example)

| Week | Activity                               |
|------|----------------------------------------|
| 1    | Test planning, Gherkin writing         |
| 2-3  | Manual execution, API automation setup |
| 4    | Regression run, bug fixes              |
| 5    | Final sign-off, deployment readiness   |

---

## ✅ Summary

This plan ensures robust coverage of both functional flows and backend APIs. Using free and accessible tools like Gherkin, Google Sheets, and Postman keeps the process lightweight, repeatable, and collaborative.


