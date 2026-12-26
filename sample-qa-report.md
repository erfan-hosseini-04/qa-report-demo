# Sample QA Report — Fictional Lead Dashboard

> **Demo project — not client work.** “LeadDesk” is a fictional product. The session, findings, screenshots, logs, and results below are examples of report structure, not evidence from a real client engagement.

## 1. Executive summary

| Field | Example value |
|---|---|
| Product | LeadDesk web dashboard (fictional) |
| Build/version | `demo-1.4.0` |
| Test dates | Example session |
| Tester | Seyed Erfan Hosseini Renani |
| Scope | Login, lead list, lead creation, search/filter, CSV export, mobile layout |
| Overall result | Core flow usable; 1 high-severity export issue and 2 medium issues need fixes before release |
| Recommendation | Fix QA-001, retest the filtered export, then run the regression checklist |

### Findings by severity

| Severity | Count | Meaning |
|---|---:|---|
| Critical | 0 | Blocks release, data loss, security/privacy failure |
| High | 1 | Major feature broken or incorrect data exposed/exported |
| Medium | 2 | Important flow impaired with a workaround |
| Low | 1 | Minor usability, copy, or visual issue |

## 2. Environment

| Item | Example value |
|---|---|
| Environment | Staging with fictional test data |
| Browser | Chrome, current stable |
| Operating system | Windows 11 |
| Viewports | 1366×768 desktop; 390×844 mobile |
| Account role | Workspace admin test account |
| Network | Normal broadband; one pass with throttled network |
| Test data | 25 fictional leads, including duplicate names and special characters |

No production account, real customer data, password, API key, or wallet credential was used in this fictional example.

## 3. Scope and coverage

### In scope

- Sign-in validation and session expiry message
- Lead list loading, empty state, search, and status filter
- Create/edit lead form validation
- CSV export content and permissions
- Responsive navigation and table behavior
- Keyboard focus order on the main form
- Error messages for failed network requests

### Out of scope

- Penetration testing or security audit
- Load/performance testing at production scale
- Payment processing
- Native mobile apps
- Third-party CRM behavior beyond the provided test integration

## 4. Test checklist

| ID | Area | Check | Result | Notes |
|---|---|---|---|---|
| TC-01 | Auth | Valid test login reaches dashboard | Pass | Redirect and user menu correct |
| TC-02 | Auth | Invalid password shows a clear error | Pass | No account enumeration in message |
| TC-03 | Leads | Empty workspace shows helpful empty state | Pass | CTA visible |
| TC-04 | Leads | Search matches name and email | Pass | Case-insensitive |
| TC-05 | Leads | Status filter updates list and count | Fail | Count does not update; see QA-002 |
| TC-06 | Form | Required fields block empty submission | Pass | Inline errors shown |
| TC-07 | Form | Invalid email is rejected | Pass | Focus moves to email field |
| TC-08 | Form | Duplicate lead warning appears | Blocked | Test rule not defined |
| TC-09 | Export | CSV contains only visible/filtered leads | Fail | Exports all leads; see QA-001 |
| TC-10 | Export | CSV handles commas/quotes safely | Pass | Quoted fields preserved |
| TC-11 | Mobile | Navigation is usable at 390px | Pass | Menu opens and closes |
| TC-12 | Mobile | Lead table actions remain reachable | Fail | Action menu clipped; see QA-003 |
| TC-13 | Accessibility | Main form can be completed by keyboard | Pass | Visible focus states |
| TC-14 | Errors | Offline submit shows retry message | Pass | Entered data retained |
| TC-15 | Regression | Edited lead appears after refresh | Pass | Updated timestamp shown |
| TC-16 | Form | Success message is readable after saving | Fail | Disappears too fast; see QA-004 |
| TC-17 | Auth | Expired session shows a clear message | Not tested | Session timeout could not be shortened |
| TC-18 | Export | Non-admin role cannot export | Not tested | Only an admin account was provided |

Totals: 11 pass, 4 fail, 1 blocked, 2 not tested.

Result values: **Pass**, **Fail**, **Blocked**, **Not tested**.

## 5. Bug reports

### QA-001 — CSV export ignores the active status filter

| Field | Value |
|---|---|
| Severity | High |
| Priority | P1 — fix before release |
| Area | Leads / CSV export |
| Environment | Staging `demo-1.4.0`, Chrome, 1366×768, admin test account |
| Frequency | Always (3/3 attempts) |
| Retest status | Not retested |

**Summary**  
When the lead list is filtered to “New”, Export CSV downloads every lead in the workspace instead of only the filtered records.

**Preconditions**

- Test workspace contains leads with at least two statuses.
- User is signed in as a workspace admin.

**Reproduction steps**

1. Open **Leads**.
2. Set **Status** to **New**.
3. Confirm the table shows only new leads.
4. Click **Export CSV**.
5. Open the downloaded file and inspect the Status column.

**Expected result**  
The CSV contains only leads matching the active “New” filter, and the export confirmation states how many records will be downloaded.

**Actual result**  
The CSV contains leads with every status, including records hidden by the active filter.

**Impact**  
Users may share or process the wrong dataset. If filters are used to limit sensitive records, this could expose more data than intended.

**Evidence notes** (illustrative file names; no files exist for this fictional product)

- Screenshot example: `evidence/qa-001-filtered-table.png` — table filtered to New.
- File example: `evidence/qa-001-export.csv` — fictional rows showing mixed statuses.
- Browser console: no visible error during export.
- Network note: export request did not include the status parameter in this fictional example.

**Suggested acceptance criteria**

- Export respects search, status, date, and owner filters.
- Export dialog shows the exact record count before download.
- A regression test covers filtered and unfiltered exports.

---

### QA-002 — Result count does not update after filtering

| Field | Value |
|---|---|
| Severity | Medium |
| Priority | P2 — fix in current release if possible |
| Area | Leads / search and filters |
| Environment | Staging `demo-1.4.0`, Chrome, desktop and mobile |
| Frequency | Always |
| Retest status | Not retested |

**Summary**  
The result count keeps showing the total after a search or status filter.

**Preconditions**  
Admin test account; workspace with 25 fictional leads.

**Reproduction steps**

1. Open **Leads** with 25 fictional records.
2. Search for a term matching 3 records.
3. Observe the result count above the table.
4. Clear the search, apply a status filter and observe the count again.

**Expected result**  
The count updates to the number of matching records after every search/filter change.

**Actual result**  
The table updates, but the count continues to show “25 leads”.

**Impact**  
Users cannot trust the summary count when checking campaign or follow-up volume.

**Evidence notes**

- Screenshot example: `evidence/qa-002-count-mismatch.png`.
- Issue occurs with search and status filters.
- Refreshing the page resets the filter and count.
- Workaround: count the visible rows.

**Suggested acceptance criteria**

- The count equals the number of matching records after search, filter and clearing.

---

### QA-003 — Mobile row action menu is clipped

| Field | Value |
|---|---|
| Severity | Medium |
| Priority | P2 — fix in current release if possible |
| Area | Responsive layout |
| Environment | Staging `demo-1.4.0`, Chrome device toolbar, 390×844 |
| Frequency | Always |
| Retest status | Not retested |

**Summary**  
On a narrow screen the row action menu extends past the right edge.

**Preconditions**  
Admin test account; at least one lead.

**Reproduction steps**

1. Open **Leads** at a 390px viewport width.
2. Scroll to the final visible lead row.
3. Tap the row action menu.

**Expected result**  
The full menu appears inside the viewport and all actions are tappable.

**Actual result**  
The right edge of the menu is clipped, making the Delete action partially unreachable.

**Impact**  
Mobile users may be unable to complete row actions without rotating the device or switching to desktop.

**Evidence notes**

- Screenshot example: `evidence/qa-003-mobile-menu.png`.
- Desktop viewport is unaffected.
- Suggested check: menu positioning near viewport edges and safe-area padding.
- Workaround: rotate the device or use a desktop.

**Suggested acceptance criteria**

- Every menu action is visible and tappable at 360px and 390px widths.

---

### QA-004 — Success toast disappears before it can be read

| Field | Value |
|---|---|
| Severity | Low |
| Priority | P3 — schedule after higher-priority fixes |
| Area | Lead creation feedback |
| Environment | Staging `demo-1.4.0`, Chrome |
| Frequency | Sometimes (2/5 attempts) |
| Retest status | Not retested |

**Summary**  
The message confirming a saved lead can vanish before it is read.

**Preconditions**  
Admin test account on the Leads page.

**Reproduction steps**

1. Click **Add lead** and fill in the required fields with fictional data.
2. Click **Save**.
3. Watch the success message while the list refreshes.

**Expected result**  
The success message remains visible long enough to read and is announced to assistive technology.

**Actual result**  
The toast disappears after about one second when the list refreshes.

**Impact**  
Users may submit the form again because they are unsure whether the lead was saved.

**Evidence notes**

- Screen recording example: `evidence/qa-004-toast.mp4`.
- Lead is saved correctly; this is feedback timing, not data loss.

**Suggested acceptance criteria**

- The message stays for at least 5 seconds or until dismissed, and is announced by a screen reader.

## 6. Observations and questions

These items are not confirmed defects:

1. Should duplicate email addresses be blocked, warned about, or allowed?
2. Should CSV export be limited by role, and should exports be recorded in an audit log?
3. The empty-state illustration has no text alternative; confirm whether it is decorative.
4. Search does not match phone numbers. Confirm whether this is intentional.

## 7. Regression checklist after fixes

- [ ] Filtered CSV export contains only matching records
- [ ] Unfiltered CSV export still contains the full permitted dataset
- [ ] Export count matches downloaded row count
- [ ] Search/filter result count updates immediately
- [ ] Mobile row menu is fully visible at 360px and 390px widths
- [ ] Success feedback remains readable after lead creation
- [ ] Login, create/edit lead, search, and refresh flows still pass
- [ ] No new console errors on dashboard, leads, or export pages

## 8. Reusable bug report template

```markdown
### QA-XXX — Short, specific title

| Field | Value |
|---|---|
| Severity | Critical / High / Medium / Low |
| Priority | P1 / P2 / P3 |
| Area | Feature or page |
| Environment | Build, browser/device, viewport, account role |
| Frequency | Always / Sometimes / Once, with attempts |
| Retest status | Not retested / Pass / Fail |

**Summary**  
One or two sentences describing the problem.

**Preconditions**  
Account, data, settings, or state required before starting.

**Reproduction steps**
1. First action
2. Second action
3. Final action

**Expected result**  
What should happen.

**Actual result**  
What happens instead.

**Impact**  
Who is affected and why it matters.

**Evidence notes**
- Screenshot/video/file name
- Console or network observation
- Test data used
- Workaround, if any

**Suggested acceptance criteria**
- Observable condition that proves the fix works
```

## 9. Severity and priority guide

| Severity | Definition | Example |
|---|---|---|
| Critical | Release blocker, data loss, privacy/security failure, or core flow unavailable | Users can access another workspace’s records |
| High | Major feature broken or materially incorrect output | Filtered export contains hidden records |
| Medium | Important task impaired, but a workaround exists | Mobile action menu is clipped |
| Low | Minor usability, visual, or copy issue | Success toast disappears too quickly |

Priority is a scheduling decision and may differ from severity. For example, a low-severity typo on a pricing page may be P1 during a launch, while a high-severity issue in an unused admin tool may be scheduled later.

## 10. Evidence handling notes

- Use fictional or anonymized test data in screenshots and exports.
- Crop evidence to the relevant UI and remove tokens, emails, and personal data.
- Name files with the bug ID, such as `qa-001-filtered-table.png`.
- Record build, browser/device, viewport, account role, and frequency.
- Keep original evidence unchanged; annotate a copy if arrows or highlights are needed.
