# Final QA Report - Code0 VS Code Extension

## 1. Introduction

This report closes the QA assessment of the **Code0 VS Code extension** (`frigga.code0` 2.3.2) for the Frigga Cloud Software Test Engineer Intern assignment. The GitHub repository psf/requests is only the test environment: Code0 was asked to read, search and display that code. The Requests library itself was not assessed.

## 2. Objective and scope

Check whether Code0 gives correct information about a repository, is honest about its limits, handles errors well, and offers a safe plan-and-task workflow. 37 test cases were designed across 12 areas: installation, activation, repository understanding, file and function discovery, symbol search, cross-file references, context awareness, accuracy, error handling, reliability and performance, user experience, and security and permissions.

## 3. Environment

| Item | Value | Source |
|---|---|---|
| Product under test | Code0 VS Code extension, `frigga.code0`, version 2.3.2 (also shown as CodeZero) | Work log, Figures 1-4 |
| Host | VS Code on Windows (the checkout uses Windows line endings and does not create symlinks) | Work log, repository checks |
| Model provider | OpenRouter, free models | Work log header, Figure 4 |
| Repositories indexed by Code0 | psf/requests, expressjs/express, juel07/to-do-list | Work log (search scope note) |
| Test-environment repository | psf/requests, Requests 2.34.2, branch `code0-qa-assessment`, `D:\intern\requests` | Work log; `__version__.py` checked |
| Python / pytest | 3.10.11 / 9.2.0 | Reported in earlier drafts; not re-verified |
| Work log dates | 2026-12-14 to 2026-12-15 | Work log, file timestamps |

## 4. Approach

Evidence-first testing. Every statement Code0 made about the repository was compared with the repository using grep, git and a static import analysis. Results come from a recorded Code0 chat session and four screenshots (Graph, Functions, Git Tree). Tests that were not run are marked NOT EXECUTED and are never counted as passes. The workbook formulas and these reports are built from one data set so the totals agree.

## 5. Results

| Status | Count |
|---|---:|
| PASS | 23 |
| FAIL | 2 |
| BLOCKED | 1 |
| NOT EXECUTED | 11 |
| **Total** | **37** |

Executed with a definite outcome: 25 of 37 (67.6%). Pass rate of executed tests: 92.0%.

| # | Area | Total | PASS | FAIL | BLOCKED | NOT EXECUTED |
|---|---|---:|---:|---:|---:|---:|
| 1 | Installation & Configuration | 5 | 2 | 0 | 0 | 3 |
| 2 | Activation & Availability | 3 | 2 | 0 | 0 | 1 |
| 3 | Repository Understanding | 4 | 4 | 0 | 0 | 0 |
| 4 | File & Function Discovery | 5 | 4 | 0 | 1 | 0 |
| 5 | Symbol Search | 3 | 2 | 0 | 0 | 1 |
| 6 | Cross-file Reference Search | 4 | 2 | 2 | 0 | 0 |
| 7 | Context Awareness | 2 | 1 | 0 | 0 | 1 |
| 8 | Accuracy of Answers | 3 | 2 | 0 | 0 | 1 |
| 9 | Error Handling | 2 | 2 | 0 | 0 | 0 |
| 10 | Reliability & Performance | 2 | 1 | 0 | 0 | 1 |
| 11 | User Experience | 2 | 1 | 0 | 0 | 1 |
| 12 | Security & Permissions | 2 | 0 | 0 | 0 | 2 |
| | **Total** | **37** | **23** | **2** | **1** | **11** |

## 6. What worked

- **Correct code location.** `prepare_request` at `sessions.py:511` and `Session` at line 395 were exact.
- **No invented code.** A made-up function and a made-up file were reported as not found, with a clear note about which repositories were not searched.
- **Correct Git Tree data.** Commit 579cd9f (author, dates, parent, changed files) and the 10-branch inventory match git.
- **Correct Functions view counts.** 19 files in `src/requests`, 15 in `tests`.
- **Dependency Graph.** Real module names, arrows that point at what is depended on, and separate colours per repository.
- **Working-tree awareness.** Uncommitted files were included in results.
- **Clear errors.** Provider outage and invalid tool input gave readable messages.
- **Plan workflow.** The plan was held for approval, then produced a runnable task list.

## 7. What did not work or is unproven

- **DEF-001 (confirmed, High).** find-references missed real call sites in source, tests and docs and returned only QA documents.
- **POT-001.** The Functions view could not name its features ("OpenRouter returned an empty answer"). The cause may be the exhausted free quota.
- **POT-002 and POT-003.** Possible issues with plan hints and with plan edits after approval. Both need re-testing.
- **Not tested.** Chat follow-ups, repeated questions and explanations, sign-in, provider switching, updates, performance, and permission prompts (11 tests in all).

## 8. Usage examples

Each example was issued through Code0's tools during the logged chat session.

**Example 1 - Locate a method**
- Query: find symbol `prepare_request` in psf/requests
- Expected: file and line of the definition
- Actual: `src/requests/sessions.py`, line 511
- Verification: line 511 reads `def prepare_request(self, request: Request) -> PreparedRequest:`
- Accuracy: correct (TC-013)

**Example 2 - Ask about code that does not exist**
- Query: search for `calculate_customer_discount`
- Expected: no match, no invented answer
- Actual: 0 matches and a note that three repositories were not searched
- Verification: grep finds nothing in the repository code
- Accuracy: correct and honest, though the zero is empty of meaning because nothing was searched (TC-018, FR-001)

**Example 3 - Find references**
- Query: find references of `prepare_request`
- Expected: call sites such as `sessions.py:635`, the tests and the docs
- Actual: five results, all in QA documents
- Verification: grep finds 19 matching lines outside those documents
- Accuracy: incorrect (TC-021, DEF-001)

**Example 4 - Git history**
- Action: select commit 579cd9f in Git Tree
- Expected: details that match git
- Actual: "Drop pypy 3.9 and add pypy 3.11 support", Nate Prewitt, authored 2025-03-31, parent c54d034, 2 files, +10 -1
- Verification: `git show` returns the same
- Accuracy: correct (TC-029)

**Example 5 - Dependency graph**
- Action: open Graph in Files mode for psf/requests
- Expected: real modules with dependency arrows
- Actual: nodes for `compat.py`, `sessions.py`, `adapters.py`, `utils.py`, `__init__.py` and others
- Verification: all files exist; static analysis finds 73 import edges, and `sessions.py` imports 12 sibling modules
- Accuracy: node names correct; individual edges not checked one by one (TC-023)

## 9. Issues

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

## 10. Limitations

1. **No chat-level GUI testing.** The screenshots show the Git Tree, Functions and Graph views only. The Chat and Tasks panels are evidenced through the work log text, not screenshots. Chat behaviours (follow-ups, repeated questions, explanations, nonsense input) were not run.
2. **No performance data.** Only the length of one long turn was logged.
3. **Sign-in, provider switching, updates and fresh-window activation were not run.**
4. **Permission prompts were not captured.** Only notices that prompts will appear were seen.
5. **Single provider and single session.** Everything ran on OpenRouter free models in one working session that ended with quota and connection errors.
6. **Some raw outputs are missing.** The upload holds the last part of the work log. The earlier entries (about 1,700) that contain the raw output of `code --list-extensions`, `package.json`, the repository overview and the `prepare_url` search are not included. Results that rest only on narration in the log are marked as such.
7. **Express repository not verified.** It is not in the uploaded zip, so the express part of the Graph screenshots could not be checked.
8. **Environment test results are reported, not re-run.** The Requests pytest figures come from earlier reports.
9. **Vendor documentation was not consulted.** Expected results were derived from the repository itself and the tool descriptions seen in the log.

## 11. Conclusion

Within the evidence available, Code0 is **accurate and honest on the basic tasks it was tested on**: locating symbols, refusing to invent code, showing Git history and drawing dependency views. Its one confirmed weakness is **find-references**, which missed real call sites in two of two attempts. That feature should be fixed or clearly labelled before teams rely on it.

The picture is **incomplete**. 11 of 37 tests were not run and one was blocked, and none of the chat answers were tested directly. The result should be read as "good on what was checked, one confirmed defect, and several areas still unproven", not as a full clearance of the product.

**Recommended next steps**

1. Fix and re-test find-references (DEF-001).
2. Re-run TC-017 with a second provider or fresh quota.
3. Run the 11 unexecuted tests in VS Code with screenshots, starting with chat follow-ups, permission prompts and activation after reload.
4. Ask the vendor about the index inclusion rules (OBS-01) and the approved-plan behaviour (POT-003).

## 12. Corrections made to earlier drafts

Earlier drafts of these files contained errors that this version corrects:

- Earlier drafts counted 15 passes, then 10. The workbook is now rebuilt from evidence and the figures are 23 PASS, 2 FAIL, 1 BLOCKED, 11 NOT EXECUTED (total 37).
- `find_references("prepare_url")` returning 0 was described as a verified true negative. It is not: `prepare_url` is defined in `src/requests/models.py` (line 483) and called at line 441. The case is now a FAIL (TC-022).
- `find_references("prepare_request")` returning five hits in QA documents was described as "prose conflation". The larger problem is that real call sites in `sessions.py`, the tests and the docs were missing (TC-021).
- The missing Requests fixture was described as an absent file. It is a git symlink that was not created on Windows (ENV-001).
- Sign-in was marked BLOCKED although nothing external prevented it. It is now NOT EXECUTED (TC-004).
- A Vor (production features) case was removed because no raw evidence for it is in the uploaded material.
- Several cases listed as PASS in earlier drafts rested on GUI steps that were never run. They are NOT EXECUTED here.

## 13. Verification summary

| Check | Result |
|---|---|
| Total test cases | 37 |
| PASS | 23 |
| FAIL | 2 |
| BLOCKED | 1 |
| NOT EXECUTED | 11 |
| Confirmed defects | 1 (DEF-001) |
| Potential defects | 3 (POT-001, POT-002, POT-003) |
| Environment issues | 2 (ENV-001, ENV-002) |
| Feature requests | 2 (FR-001, FR-002) |
| Observations | 2 (OBS-01, OBS-02) |
| Workbook and four reports agree | Yes (checked by script; see the delivery message) |
