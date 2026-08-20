# Bug Report — Gift Registry (Adrian & Miranda)

**Project:** Gift Registry – Adrian & Miranda
**Application URL:** https://gift-adrianandmiranda.vercel.app/

---

## BUG-001 — No maximum amount validation on custom gift amount field

| Field | Detail |
|---|---|
| Reported By | Dileesha Nawarathna |
| Environment | Chrome, Desktop, Windows/Mac |
| Related Test Case | TC008 |
| Severity | Medium |
| Priority | P2 — Should fix before launch |
| Status | Open |

**Steps to Reproduce:**
1. Go to the custom amount option
2. Enter `9999999`
3. Click Continue

**Expected Result:** No overflow/crash; the system should check for and enforce a reasonable maximum limit.

**Actual Result:** The system proceeds to checkout with an unrealistic amount, with no upper-bound validation in place.

---

## BUG-002 — Cancel on Payment step loses entered form data

| Field | Detail |
|---|---|
| Reported By | Dileesha Nawarathna |
| Environment | Chrome, Desktop, Windows/Mac |
| Related Test Case | TC012 |
| Severity | Medium-High |
| Priority | P1 — Should fix before launch |
| Status | Open |

**Steps to Reproduce:**
1. Reach Step 2 (Card Details)
2. Click Back/Cancel

**Expected Result:** Should return to Step 1 without losing entered data.

**Actual Result:** Form data is cleared. The user is returned to Step 1 with all previously entered information lost.

---

## BUG-003 — Mobile input auto-zoom on focus (font-size below 16px)

| Field | Detail |
|---|---|
| Reported By | Dileesha Nawarathna |
| Environment | Mobile viewport (375px), Chrome/Safari mobile |
| Related Test Case | TC022 |
| Severity | Low-Medium |
| Priority | P2 — Should fix before launch |
| Status | Open |

**Steps to Reproduce:**
1. Open the site on a mobile device (or mobile viewport in browser dev tools)
2. Test the custom amount and details form on mobile

**Expected Result:** Fields should be usable, and the keyboard should not break the layout. Input fields should render at 16px+ font-size so focusing does not trigger auto-zoom.

**Actual Result:** Input fields had font-size below 16px, triggering iOS Safari's default auto-zoom-on-focus behavior — a well-known mobile web issue that made the form awkward to use on mobile.
