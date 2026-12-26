# QA Report: LaunchDesk landing page (demo project)

> **Self-test of a demo page, not client work.** The defects and screenshots are real. The first run was automated in headless Chromium with AI assistance (Claude).

| Field | Value |
| --- | --- |
| Product | [landing-page-demo-en](https://github.com/erfan-hosseini-04/landing-page-demo-en) |
| Build tested | commit `d4ab110` (before), review fixes applied locally (retest) |
| Date | 26 December 2026 |
| Environment | Headless Chromium 159 on Linux; 320, 390 and 1366 px widths |
| Not tested | Real phones, Safari, Firefox, screen readers, a connected form endpoint, performance |

## Summary

Five defects found: 2 high, 3 medium. All five passed retest on the fixed copy. No horizontal scrolling at the tested widths, before or after.

| ID | Defect | Severity | Priority | Retest |
| --- | --- | --- | --- | --- |
| LP-001 | Demo label hidden on phones | High | P1 | Pass |
| LP-002 | Without JavaScript, personal details go into the URL | High | P1 | Pass |
| LP-003 | Validation errors are not linked to fields | Medium | P2 | Pass |
| LP-004 | 50-character Telegram username accepted | Medium | P2 | Pass |
| LP-005 | Low text contrast | Medium | P2 | Pass (calculated) |

## LP-001: Demo label hidden on phones

**Severity** High, **Priority** P1. A visitor can take a fictional brand for a real business.

**Preconditions** Viewport 520 px wide or less.

**Steps**
1. Open the page at 390 px width.
2. Look at the header.

**Expected** "Demo project — not client work" is visible.
**Actual** The label is hidden. It appears only in the footer.
**Frequency** Always.

| Before | After |
| --- | --- |
| ![Header without demo label](evidence/lp-001-before.png) | ![Header with demo label](evidence/lp-001-after.png) |

**Acceptance** The label is visible at every width.

## LP-002: Without JavaScript, personal details go into the URL

**Severity** High, **Priority** P1. Details can end up in browser history and server logs. It needs JavaScript to be off or to fail.

**Preconditions** JavaScript disabled.

**Steps**
1. Enter `Test Person` and `test@example.com`.
2. Click the submit button.
3. Read the address bar.

**Expected** Nothing is submitted.
**Actual** The address ends with `index.html?name=Test+Person&contact=test%40example.com&...`
**Frequency** Always.
**Acceptance** The address does not change.

## LP-003: Validation errors are not linked to fields

**Severity** Medium, **Priority** P2. Keyboard and screen reader users have to find the faulty field themselves.

**Preconditions** JavaScript enabled.

**Steps**
1. Leave **Name** empty.
2. Submit the form.

**Expected** Focus moves to Name, which is marked invalid with its own message.
**Actual** Focus stays on the button. One message appears under it and no field is marked.
**Frequency** Always.

| Before | After |
| --- | --- |
| ![Single message under button](evidence/lp-003-before.png) | ![Message at each field](evidence/lp-003-after.png) |

**Acceptance** Each invalid field is marked and focus moves to the first one.

## LP-004: 50-character Telegram username accepted

**Severity** Medium, **Priority** P2. Telegram usernames are at most 32 characters, so the lead could not be contacted.

**Preconditions** JavaScript enabled.

**Steps**
1. Enter `Alex` as name.
2. Enter `@` followed by 50 letters `a` as contact.
3. Choose a service and submit.

**Expected** The contact is rejected.
**Actual** The page reports success and clears the form.
**Frequency** Always.

| Entered | Before | After |
| --- | --- | --- |
| ![Long username typed](evidence/lp-004-before-filled.png) | ![Reported as valid](evidence/lp-004-before.png) | ![Rejected](evidence/lp-004-after.png) |

**Acceptance** Usernames longer than 32 characters are rejected.

## LP-005: Low text contrast

**Severity** Medium, **Priority** P2. WCAG AA asks for 4.5:1 for normal text.

**Steps** Compare the colours in the page's CSS with a contrast calculator.

**Expected** At least 4.5:1.
**Actual** White button text on the green end of its gradient is 3.02:1. Green step numbers are 2.82:1.
**Fix** Solid button colour, 5.37:1. Darker step numbers, 4.96:1.
**Note** The automated axe scan reported no violations, so these were checked by calculation.

## Regression checklist

Automated in `tests/test_page.py` of the landing page repository: LP-001 to LP-004, no horizontal scroll, and demo submission sending nothing. Check LP-005 by hand after any colour change.
