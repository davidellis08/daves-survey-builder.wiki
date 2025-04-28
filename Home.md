## QA Plan
## Overview

This QA plan outlines the approach for regression testing the survey builder system, which allows users to create, distribute, and analyse surveys. The system supports the following key features:

* Section-based survey organisation
* Multi-page survey layout
* Anonymous response collection
* Response analytics
* Review submission functionality

## Objectives

* Find and document bugs with detailed reproduction steps
* Create a manual regression test pack

## Scope

### In Scope
* Find and document bugs with detailed reproduction steps
* Manual regression testing of:
- Survey creation with sections, pages, and question types
- Anonymous response collection
- Survey response analytics
- Survey submission functionality

### Out of Scope
- Functional testing - assumed all positive/negative testing is complete and passed
- Security
- Performance
- Accessibility
- Browser compatibility
- Automation task

## Tools

* Regression test case creation - Gherkin
* Regression test case execution tracking - Google sheets
* Defect tracking - Github issues
* Documentation - Github wiki

## Test Types

### 1. Regression Testing
- Gherkin scenarios
- Google Sheets-based regression pack


## Test Artifacts

- **Gherkin Scenarios**: .feature files
- **Test Execution**: Execution tracked in Google Sheets
- **Issue reports**: Github issues

## Entry and Exit Criteria

### Entry Criteria
- Features deployed to test environment
- Functional testing complete
- All critical tests passed
- No critical bugs open

### Exit Criteria
- All critical tests passed
- No critical bugs open
- Regression pack completed

## Roles & Responsibilities

| Role          | Responsibility                   |
|---------------|----------------------------------|
| Test Engineer | Create manual regression and raise issues|
| Developer     | Fix issues                       |
| Product Owner | Provide business scenarios |

## Risks & Mitigations

| Risk                                | Mitigation                                      |
|-------------------------------------|-------------------------------------------------|
| Unmet stakeholder requirements as little documentation     | Give demo to stakeholders  | 
| Untested scenarios                  | Distribute regression to stakeholders             |
---




