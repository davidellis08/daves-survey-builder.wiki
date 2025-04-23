Welcome to the daves-survey-builder wiki!

# QA Plan - Survey Builder

## Overview

This QA plan outlines the approach for testing the survey system, which allows users to create, distribute, and analyze surveys. The system supports the following key features to test:

* Section-based survey organization
* Multi-page survey layout
* Anonymous response collection
* Response analytics
* Review submission functionality

---

## Objectives

* Create a manual regression test pack
* Write automated test cases for critical user flows

---

## Scope

### In Scope
Manual regression testing of:
- Survey creation with sections, page, and question types
- Multi-page survey with sections, pages and question types
- Anonymous response collection and review
- Survey response analytics
- Survey submission functionality
Automation testing of critical user flows

### Out of Scope
- User authentication
- Security
- Performance
- Accessibility
- Browser compatibility

---

## Tools

Regression test case creation - Gherkin
Regression test case execution tracking - Google sheets
Automated API testing - Postman
Documentation - Github wiki
Defect tracking - JIRA (out of scope)

---

## 🛠️ Test Types

### 1. Functional/Regression Testing
- Google Sheets-based regression pack updated with each sprint

### 2. API Testing
- Using Postman to validate all provided endpoints
- Positive, negative, and edge-case validation

### 3. Usability 
- Manual common sense checks for survey navigation and UI consistency

---

## 🧾 Test Artifacts

- **Gherkin Scenarios**: Stored in Github & Google Sheets
- **Manual Test Cases**: Execution tracked in Google Sheets
- **Automated API Tests**: Postman collection  < github link?>
- **Bug Reports**: tbc
---

## Entry and Exit Criteria

### Entry Criteria
- Features deployed to test environment

### ✅ Exit Criteria
- All critical tests passed
- No critical bugs open
- Regression pack completed
- Automated tests passed

---

## 👥 Roles & Responsibilities

| Role          | Responsibility                   |
|---------------|----------------------------------|
| Test Engineer | Create manual and automated tests|
| Developer     | Fix issues                       |
| Product Owner | Provide business scenarios |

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


