# QA Portfolio — Gift Registry (Adrian & Miranda)

Manual QA testing performed on a **live client production website** — a wedding gift registry built with Next.js, Firebase, and Stripe.

**Live Application:** https://gift-adrianandmiranda.vercel.app/

This repository documents a complete manual QA cycle including test case design, test execution, defect identification and reporting, fix verification, and regression testing.

## 📋 Test Coverage

| Test Area | Coverage |
|---|---|
| Functional Testing | Gift selection, guest details, payment flow |
| Form Validation | Positive, negative, and boundary cases |
| API Testing | Stripe Payment Intent API using Thunder Client |
| UI Testing | Layout, forms, buttons, validation messages |
| Responsive Testing | Mobile, tablet, and desktop |
| Cross-Browser Testing | Chrome, Safari, Edge |
| Regression Testing | Verification after defect fixes |
| Payment Testing | Stripe test card and payment scenarios |

## 📁 Test Documentation

| Document | Description |
|---|---|
| [Test Cases](./test-cases/gift_registry_test_cases.csv) | 23 structured test cases covering functional, validation, payment, responsive, and navigation scenarios |
| [Bug Report](./bug-reports/bug_report.md) | 3 defects documented with severity, priority, environment, reproduction steps, expected/actual results, and fixes |
| [Regression Test Log](./regression/regression_test_log.csv) | Regression testing performed after fixes to verify related functionality remained stable |
| [API Test Report](./api-testing/stripe_payment_api_test_report.md) | API testing of the Stripe Payment Intent endpoint using Thunder Client |

## 📊 QA Summary

- **23** test cases designed
- **21** test cases passed
- **2** test cases not yet executed
- **3** real defects identified and documented
- **3** defects fixed and successfully retested
- **3** regression cycles completed
- Manual functional, UI, responsive, and cross-browser testing performed
- API testing performed using Thunder Client
- Stripe payment flow tested using Stripe test cards

## 🐛 Defects Found

### BUG-001 — No Maximum Amount Validation

The custom gift amount field accepted unrealistic values such as **$9,999,999,999** and allowed users to proceed toward checkout.

**Severity:** High  
**Priority:** High

**Fix:** Added an upper-bound validation for custom gift amounts.

---

### BUG-002 — Guest Data Lost When Returning From Payment

Clicking Cancel on the payment step closed the entire modal instead of returning to the guest details step, causing previously entered information to be lost.

**Severity:** Medium  
**Priority:** High

**Fix:** Added a dedicated back handler that returns to the guest details step while preserving the entered form data.

---

### BUG-003 — Mobile Input Auto-Zoom

Input fields with font sizes below 16px triggered iOS Safari's automatic zoom behavior when focused.

**Severity:** Low  
**Priority:** Medium

**Fix:** Increased input font sizes to 16px or above to prevent unwanted mobile browser zooming.

## 🔄 Regression Testing

Regression testing was performed after each defect fix to ensure that the changes did not introduce new issues or break existing functionality.

Regression coverage included:

- Gift amount selection
- Custom amount validation
- Guest details form
- Payment flow
- Back/cancel navigation
- Responsive layouts
- Mobile input behavior
- Existing UI functionality

## 🛠️ Testing Tools

- **Thunder Client** — API testing
- **Postman** — API testing
- **Chrome DevTools** — responsive and browser testing
- **Jira** — coursework / defect tracking experience
- **Selenium WebDriver** — coursework automation experience
- **Git & GitHub** — test documentation and version control

## 💻 Application Technology

- Next.js
- React
- Firebase Firestore
- Stripe
- Vercel

## 🎯 QA Skills Demonstrated

- Test Case Design
- Functional Testing
- Negative Testing
- Boundary Value Testing
- UI Testing
- Responsive Testing
- Cross-Browser Testing
- API Testing
- Defect Reporting
- Retesting
- Regression Testing
- Payment Flow Testing
- Basic Test Automation Knowledge

## 🔗 Live Project

**Website:** https://gift-adrianandmiranda.vercel.app/# QA-Portfolio-Gift-Registry
# QA-Portfolio-Gift-Registry
