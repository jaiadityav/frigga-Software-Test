# QA Bug Report - Code0 VS Code Extension

## 1. Overview

This report covers issues found while testing **Code0** (`frigga.code0` 2.3.2). psf/requests is only the test environment, so problems that belong to it are listed as environment issues and never as Code0 defects.

| Category | Count |
|---|---:|
| Confirmed defects | 1 |
| Potential defects | 3 |
| Environment issues | 2 |
| Feature requests | 2 |
| Observations | 2 |
| **Total** | **10** |
| Unexecuted tests (tracked in the workbook, not here as bugs) | 11 |

Test totals this report agrees with: 23 PASS, 2 FAIL, 1 BLOCKED, 11 NOT EXECUTED (total 37).

## 2. Issue register

| ID | Category | Title | Severity | Status | Linked tests |
|---|---|---|---|---|---|
| DEF-001 | Confirmed defect | find-references misses real source call sites | High | Open | TC-021; TC-022 |
| POT-001 | Potential defect | Functions view 'Name all 3 features' returns an empty answer | Medium | Open - needs investigation | TC-017 |
| POT-002 | Potential defect | Plan hints repeat identical warnings after the plan was revised | Low | Open - needs investigation | TC-035 |
| POT-003 | Potential defect | Plan file rewritten after approval without a visible re-approval | Medium | Open - needs investigation | TC-037 |
| ENV-001 | Environment issue | Requests test fixture tests/certs/valid/ca is not a directory (former BUG-QA-001) | Medium | Open (environment) | - |
| ENV-002 | Environment issue | OpenRouter free-tier quota used up and a later 'fetch failed' | Medium | Open (environment) | TC-017; TC-031; TC-033 |
| FR-001 | Feature request | Organisation-wide search returns a vacuous '0 matches' when no repository was searched | Low | Requested | TC-018; TC-019 |
| FR-002 | Feature request | Optional automatic check of task-completion evidence | Low | Requested | TC-035 |
| OBS-01 | Observation (not a defect) | Language counts differ from git | Low | Open - clarify | TC-010 |
| OBS-02 | Observation (not a defect) | find-symbol 'Session' also returned the function session() | Low | Open - clarify | TC-014 |

## Reproduction of DEF-001

1. Open the psf/requests repository in VS Code with Code0 active.
2. Run find-references for `prepare_request` (and again for `prepare_url`).
3. Compare with the repository: `grep -rn "prepare_request" src tests docs` and `grep -rn "prepare_url" src tests`.

Expected: results include `src/requests/sessions.py:635`, the calls in `tests/test_requests.py`, `docs/user/advanced.rst`, and for `prepare_url` the lines in `src/requests/models.py`.
Observed in the log: five results, all in `QA_Deliverables/*.md` (`prepare_request`), and zero results (`prepare_url`).
The tool's own note says the results are "name-based (lexical)" and "from this machine's checkout (includes uncommitted changes)", so source files were expected to be included.


## Confirmed defects

### DEF-001 - find-references misses real source call sites

| Field | Value |
|---|---|
| Category | Confirmed defect |
| Severity / Priority | High / High |
| Status | Open |
| Linked tests | TC-021; TC-022 |

- **Evidence:** Raw tool output (work log) for prepare_request; narrated output for prepare_url; independent grep of the checkout.
- **Expected:** References include call sites in src, tests and docs (for example sessions.py:635, models.py:441).
- **Actual:** prepare_request: 5 results, all in QA_Deliverables/*.md. prepare_url: 0 results.
- **Note:** Reproduced on two symbols. Root cause unknown. One possible cause is that only changed files were scanned; this is a guess and is not confirmed.
- **Next step:** Re-run find-references for prepare_request and prepare_url on a clean checkout; expect source, test and docs hits.

## Potential defects (need further investigation)

### POT-001 - Functions view 'Name all 3 features' returns an empty answer

| Field | Value |
|---|---|
| Category | Potential defect |
| Severity / Priority | Medium / Medium |
| Status | Open - needs investigation |
| Linked tests | TC-017 |

- **Evidence:** Figure 3.
- **Expected:** Three feature names.
- **Actual:** Red message 'OpenRouter returned an empty answer'.
- **Note:** May be caused by the exhausted free quota (ENV-002) rather than Code0. If so the message should say so.
- **Next step:** Re-test with a second provider or after the quota resets.

### POT-002 - Plan hints repeat identical warnings after the plan was revised

| Field | Value |
|---|---|
| Category | Potential defect |
| Severity / Priority | Low / Low |
| Status | Open - needs investigation |
| Linked tests | TC-035 |

- **Evidence:** Work log: the same three warnings (no Context section, no Verification section, 51-character summary) appeared on the third submission, after the plan file had been rewritten with Context and Verification sections.
- **Expected:** Hints reflect the current plan.
- **Actual:** Identical hints. The '51 characters' equals the length of the plan title line '# QA Assessment Rewrite for Code0 VS Code Extension'.
- **Note:** Possibly the hint reads a different field than the file, or a stale copy. Not confirmed.
- **Next step:** Submit a plan that has Context and Verification sections and a long summary; check whether hints disappear.

### POT-003 - Plan file rewritten after approval without a visible re-approval

| Field | Value |
|---|---|
| Category | Potential defect |
| Severity / Priority | Medium / Medium |
| Status | Open - needs investigation |
| Linked tests | TC-037 |

- **Evidence:** Work log: after the approval notice the plan file was rewritten (39 to 31 lines); no new approval request is shown.
- **Expected:** A changed plan needs re-approval, or the approved version is kept intact.
- **Actual:** No re-approval visible in the log.
- **Note:** Code0 may keep a snapshot of the approved plan; the log does not say.
- **Next step:** Approve a plan, edit the file, and check what the Tasks panel runs.

## Environment issues (not Code0 defects)

### ENV-001 - Requests test fixture tests/certs/valid/ca is not a directory (former BUG-QA-001)

| Field | Value |
|---|---|
| Category | Environment issue |
| Severity / Priority | Medium / Low |
| Status | Open (environment) |
| Linked tests | - |

- **Evidence:** tests/certs/valid/ca is a 13-byte file containing '../expired/ca'. git records it as a symlink (mode 120000) and core.symlinks is false in this Windows checkout.
- **Expected:** valid/ca/ca.crt resolves.
- **Actual:** Requests' own test that needs it fails (reported as 630 passed, 1 failed, 3 skipped, 1 xfailed in earlier reports).
- **Note:** Symlink not materialised on Windows. Affects Requests' own test suite only. Not a Code0 defect.
- **Next step:** Enable symlinks (Developer Mode and core.symlinks=true) and re-checkout, or copy expired/ca to valid/ca.

### ENV-002 - OpenRouter free-tier quota used up and a later 'fetch failed'

| Field | Value |
|---|---|
| Category | Environment issue |
| Severity / Priority | Medium / Low |
| Status | Open (environment) |
| Linked tests | TC-017; TC-031; TC-033 |

- **Evidence:** Work log: '52 of 50 free-model requests used today' and 'Could not reach OpenRouter: fetch failed'.
- **Expected:** Model calls succeed.
- **Actual:** Quota notice, then connection failure.
- **Note:** External service limit. Not a Code0 defect.
- **Next step:** Add credits, use another provider, or wait for the daily reset; re-run TC-017.

## Feature requests

### FR-001 - Organisation-wide search returns a vacuous '0 matches' when no repository was searched

| Field | Value |
|---|---|
| Category | Feature request |
| Severity / Priority | Low / Medium |
| Status | Requested |
| Linked tests | TC-018; TC-019 |

- **Evidence:** Search output lists all three repositories as notSearched and asks the user to name one.
- **Expected:** Search the open local repository by default.
- **Actual:** 0 matches with a scope note.
- **Note:** Code0 is honest about scope, but the count can mislead if the note is missed.
- **Next step:** Default to the open repository, or show a banner when nothing was searched.

### FR-002 - Optional automatic check of task-completion evidence

| Field | Value |
|---|---|
| Category | Feature request |
| Severity / Priority | Low / Low |
| Status | Requested |
| Linked tests | TC-035 |

- **Evidence:** A task was completed with evidence saying the workbook was rewritten while a read-back showed the old content (work log). The plan had declared no verification commands.
- **Expected:** Task completion can be tied to a check.
- **Actual:** Completion accepted on free-text evidence.
- **Note:** The inaccurate evidence came from the AI model. Code0 worked as designed.
- **Next step:** Offer an optional verification command per task, and warn when none is set.

## Observations (not defects)

### OBS-01 - Language counts differ from git

| Field | Value |
|---|---|
| Category | Observation (not a defect) |
| Severity / Priority | Low / Low |
| Status | Open - clarify |
| Linked tests | TC-010 |

- **Evidence:** Overview: Python 37, Markdown 13, YAML 12. git: 39 .py, 18 .md, 12 YAML.
- **Expected:** -
- **Actual:** -
- **Note:** The 5 missing .md files equal the 5 .md files under .github, so a dot-folder exclusion is plausible. Not confirmed. The 2 missing .py files are not explained.
- **Next step:** Ask the vendor what the index includes.

### OBS-02 - find-symbol 'Session' also returned the function session()

| Field | Value |
|---|---|
| Category | Observation (not a defect) |
| Severity / Priority | Low / Low |
| Status | Open - clarify |
| Linked tests | TC-014 |

- **Evidence:** Raw output lists sessions.py:395 (class) and :908 (function).
- **Expected:** -
- **Actual:** -
- **Note:** Matching is case-insensitive. Results are labelled by kind, so this may be intended.
- **Next step:** Confirm intended behaviour.


## 3. Unexecuted tests

These are not defects. They are tests that were not run, so nothing can be said about Code0 on them:

TC-003, TC-004, TC-005, TC-008, TC-020, TC-025, TC-026, TC-028, TC-034, TC-036, TC-037

See the Execution Report for the reason for each one.

## 4. Retired IDs from earlier drafts

| Old ID | New ID | Disposition |
|---|---|---|
| BUG-QA-001 | ENV-001 | Requests fixture failure; environment issue, now with verified root cause. |
| BUG-C0-001 | FR-001 | Scope narrowing is disclosed by Code0; reclassified as a feature request. |
| BUG-C0-002 | DEF-001 | Re-assessed. The real problem is missing source hits, not prose conflation. |
| UI-001 | - | Dropped; the 'GUI cannot be automated' point is a limitation of the test method, listed under limitations. |
| FR-001 (old) | - | Dropped; replaced by FR-001/FR-002 above. |
| ENV-002 (old, Vor) | - | Dropped; no raw evidence for the Vor limitation exists in the uploaded material. |
| ENV-003 (old) | - | Dropped; unexecuted GUI flows are tracked as NOT EXECUTED tests. |

## 5. Limitations of this report

- Only DEF-001 has enough evidence to be called confirmed. Even so, its root cause is unknown.
- The raw output for the `prepare_url` search is not in the upload (TC-022).
- Potential defects may disappear after one re-test with a different provider or a fresh plan.
- No bug has been created from a test that was not executed.
