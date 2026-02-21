# OpenCart Frontend — Manual Testing Project

A manual QA project covering the customer-facing frontend of the OpenCart e-commerce platform at [demo.opencart.com](https://demo.opencart.com).

![Example Image](preview.png)

---

## Project Overview

This repository contains the complete manual testing documentation for the OpenCart frontend, including a test plan, 31 test scenarios, and 537 test cases covering every major user-facing feature of the application.

| Field | Details |
|---|---|
| **Application** | OpenCart Frontend |
| **URL** | https://demo.opencart.com |
| **Reference Doc** | FRS (BRS not provided) |
| **Prepared By** | Erfan |
| **Created** | October 10, 2024 |
| **Test Scenarios** | 31 |
| **Total Test Cases** | 537 |

---

## Repository Structure

```
opencart-manual-testing/
├── README.md
├── OpenCart-TestPlan.docx
└── OpenCart-TestCases.xlsx
```

---

## Test Scope

**In Scope**

- User account management — Register, Login, Logout, Forgot Password
- Product discovery — Search, Product Display Page, Product Compare, Special Offers
- Shopping and transactions — Add to Cart, Wish List, Shopping Cart, Checkout
- Post-purchase flows — Order History, Returns, Downloads, Reward Points
- Platform features — Home Page, Header/Footer, Currencies, Newsletter, Affiliate, Contact Us

**Out of Scope**

- Admin and back-office panel
- API, performance, and load testing
- Live payment gateway integration
- Mobile native app testing
- Security and penetration testing

---

## Test Scenarios

| ID | Module | Priority | Test Cases |
|---|---|:---:|:---:|
| TS_001 | Register | P0 | 27 |
| TS_002 | Login | P0 | 23 |
| TS_003 | Logout | P0 | 11 |
| TS_004 | Forgot Password | P2 | 25 |
| TS_005 | Search | P1 | 22 |
| TS_006 | Product Compare | P4 | 24 |
| TS_007 | Product Display Page | P1 | 37 |
| TS_008 | Add to Cart | P1 | 9 |
| TS_009 | Wish List | P4 | 21 |
| TS_010 | Shopping Cart | P1 | 33 |
| TS_011 | Home Page | P2 | 10 |
| TS_012 | Checkout | P1 | 20 |
| TS_013 | My Account | P2 | 9 |
| TS_014 | My Account Information | P3 | 13 |
| TS_015 | Change Password | P3 | 13 |
| TS_016 | Address Book | P3 | 21 |
| TS_017 | Order History | P3 | 12 |
| TS_018 | Order Information | P3 | 8 |
| TS_019 | Product Returns | P3 | 11 |
| TS_020 | Downloads | P3 | 13 |
| TS_021 | Reward Points | P3 | 10 |
| TS_022 | Returns | P3 | 17 |
| TS_023 | Transactions | P3 | 11 |
| TS_024 | Recurring Payments | P3 | 9 |
| TS_025 | Affiliate | P4 | 29 |
| TS_026 | Newsletter | P4 | 13 |
| TS_027 | Contact Us | P4 | 13 |
| TS_028 | Gift Certificate | P4 | 11 |
| TS_029 | Special Offers | P4 | 16 |
| TS_030 | Header / Menu / Footer | P4 | 22 |
| TS_031 | Currencies | P2 | 3 |
| | | **Total** | **537** |

---

## Priority Classification

| Priority | Meaning |
|---|---|
| **P0** | Critical flows — a blocking failure stops the release |
| **P1** | High-impact e-commerce features that must work for release |
| **P2** | Important usability features; minor failures can be deferred |
| **P3** | Account management sub-features; can be accepted as known issues post-release |
| **P4** | Supplementary features tested after higher priorities are complete |

---

## Test Case Structure

Each test case in the workbook is written with the following fields:

| Field | Description |
|---|---|
| **Test Case ID** | Unique identifier, e.g. `TC_RF_001` |
| **Test Scenario** | Parent scenario reference |
| **Test Case Title** | What is being validated |
| **Pre-requisites** | Conditions that must be met before execution |
| **Test Steps** | Step-by-step instructions |
| **Test Data** | Input values used during the test |
| **Expected Result** | What the application should do |
| **Actual Result** | What the application actually did (filled during execution) |
| **Priority** | P0 through P4 |
| **Result** | Pass / Fail / Blocked |
| **Comments** | Notes or observations |

---

## Test Environment

- **Application URL:** https://demo.opencart.com
- **Environment:** Demo / Staging
- **Browsers:** Chrome (latest), Firefox (latest), Microsoft Edge (latest)
- **Execution Type:** Manual

---

## Entry and Exit Criteria

**Entry Criteria**

- Test environment is accessible and stable
- Test cases have been reviewed and approved
- Required test data is prepared

**Exit Criteria**

- All P0 test cases passed with a 100% pass rate
- All P1 test cases executed with at least a 95% pass rate
- No open critical defects
- Test summary report reviewed and signed off

---

## Types of Testing

- **Functional Testing** — validating each feature against its requirements
- **Negative Testing** — checking behaviour with invalid inputs and boundary conditions
- **UI Testing** — verifying visual elements, messages, and navigation
- **End-to-End Testing** — walking through complete user journeys from registration to checkout
- **Regression Testing** — re-testing affected areas after bug fixes

---

## Defect Reporting

Any defects found during execution are logged with the following details:

- Defect ID and title
- Linked test case ID
- Severity and priority
- Steps to reproduce
- Expected vs. actual result
- Screenshots or supporting evidence
- Status — New, In Progress, Resolved, or Closed

---

## Author

**Erfan** — Manual QA Engineer
October 2024

