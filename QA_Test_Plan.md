# QA Test Plan - Code0 VS Code Extension

## 1. Document control

| Item | Value |
|---|---|
| Assessment | Software Test Engineer Intern assessment, Frigga Cloud |
| Product under test | **Code0 VS Code extension** (`frigga.code0` 2.3.2) |
| Test environment | psf/requests checkout (Requests 2.34.2), used only as code to exercise Code0 |
| Related files | QA_Test_Cases.xlsx, QA_Execution_Report.md, QA_Bug_Report.md, QA_Final_Report.md |
| Planned test cases | 37 (TC-001 to TC-037) in 12 areas |

> **Important.** The Requests library is not being tested. It only provides real code for Code0 to read, search, trace and display. No Requests behaviour is judged in this package.

## 2. Objective

Find out how well Code0 does the job it is built for: understanding a repository, finding code, tracing relationships, showing Git history, and supporting a plan-and-task workflow. The assessment checks whether Code0 is **correct**, **honest about what it cannot see**, **stable** and **safe to use**.

## 3. Scope

**In scope**

- Installation, configuration and activation of the extension
- Repository overview and multi-repository awareness
- Symbol and file discovery, code search, find-references
- The Functions, Graph and Git Tree views
- Chat, plan approval and the Tasks panel
- Error messages, reliability and permission behaviour

**Out of scope**

- Quality or behaviour of the Requests library
- Load testing and security penetration testing
- Features that need accounts or services this assessment did not have (for example production/cloud features)

## 4. Test areas

1. **Installation & Configuration** - Extension install, version, provider configuration, sign-in, updates.
2. **Activation & Availability** - Extension panel availability and activation behaviour.
3. **Repository Understanding** - Repository overview, language/composition, multi-repo and working-tree awareness.
4. **File & Function Discovery** - Locating classes/methods and the Functions view.
5. **Symbol Search** - Code search for present, absent and near-miss symbols and paths.
6. **Cross-file Reference Search** - find-references and the dependency Graph view.
7. **Context Awareness** - Follow-up handling and context retention across turns.
8. **Accuracy of Answers** - Correctness of information Code0 displays or generates.
9. **Error Handling** - Behaviour on provider failure and invalid input.
10. **Reliability & Performance** - Stability over long multi-step runs; response time.
11. **User Experience** - Plan/task workflow and interface controls.
12. **Security & Permissions** - Approval gates and permission prompts.

## 5. Test approach and method

- **Evidence-first.** A result is recorded only when it can be pointed to. Evidence comes from three sources (see the key below).
- **Ground truth checks.** Whenever Code0 states a fact about the repository (a line number, a call site, a commit, a branch list) the fact is compared with the repository itself using grep, git and a line read.
- **Honest statuses.** A test that was not run is NOT EXECUTED, never PASS.
- **Separate classification of problems.** Each issue is placed in exactly one category: confirmed defect, potential defect, environment issue, feature request, or observation.

**Status definitions**

| Status | Meaning |
|---|---|
| PASS | Code0 behaved as expected and the evidence supports it |
| FAIL | Code0 did not behave as expected and the evidence supports it |
| BLOCKED | The test started but could not be completed because of an external limitation |
| NOT EXECUTED | The test was not performed in this cycle |

**Issue categories**

| Category | Rule |
|---|---|
| Confirmed defect | Seen in Code0, backed by evidence, expected result is clear, and checked against ground truth |
| Potential defect | Suspicious behaviour that needs more evidence |
| Environment issue | Caused by the test environment or an outside service; never a Code0 defect |
| Feature request | Reasonable improvement, not a failure of current behaviour |
| Observation | Something worth clarifying that is not claimed to be a defect |

**Evidence key**

| Key | Description |
|---|---|
| LOG | Code0 chat work log (uploaded text file): plan submission, approval, task run, tool outputs, provider notices. |
| FIG-1 | proofs_of_code0.docx, image 1: Graph view, All repositories, Files mode; express cluster with index.js hub. |
| FIG-2 | proofs_of_code0.docx, image 2: Graph view with psf/requests module nodes and the express cluster. |
| FIG-3 | proofs_of_code0.docx, image 3: Functions view for src/requests with the 'OpenRouter returned an empty answer' message. |
| FIG-4 | proofs_of_code0.docx, image 4: Git Tree with branches, changes, and commit 579cd9f details. |
| VER | Independent checks made during this review on the uploaded repository: grep, git show, git branch -a, git ls-files, line reads, static import analysis. |

## 6. Environment and setup

| Item | Value | Source |
|---|---|---|
| Product under test | Code0 VS Code extension, `frigga.code0`, version 2.3.2 (also shown as CodeZero) | Work log, Figures 1-4 |
| Host | VS Code on Windows (the checkout uses Windows line endings and does not create symlinks) | Work log, repository checks |
| Model provider | OpenRouter, free models | Work log header, Figure 4 |
| Repositories indexed by Code0 | psf/requests, expressjs/express, juel07/to-do-list | Work log (search scope note) |
| Test-environment repository | psf/requests, Requests 2.34.2, branch `code0-qa-assessment`, `D:\intern\requests` | Work log; `__version__.py` checked |
| Python / pytest | 3.10.11 / 9.2.0 | Reported in earlier drafts; not re-verified |
| Work log dates | 2026-12-14 to 2026-12-15 | Work log, file timestamps |

## 7. Entry and exit criteria

**Entry**

- Code0 is installed in VS Code and at least one model provider is connected
- The psf/requests repository is open and indexed

**Exit**

- Every test case has a status backed by evidence, or is marked NOT EXECUTED
- Status totals are the same in the workbook and every report
- Each issue is classified once and linked to its tests
- Missing evidence and limitations are written down

## 8. Risks and limitations

1. **No chat-level GUI testing.** The screenshots show the Git Tree, Functions and Graph views only. The Chat and Tasks panels are evidenced through the work log text, not screenshots. Chat behaviours (follow-ups, repeated questions, explanations, nonsense input) were not run.
2. **No performance data.** Only the length of one long turn was logged.
3. **Sign-in, provider switching, updates and fresh-window activation were not run.**
4. **Permission prompts were not captured.** Only notices that prompts will appear were seen.
5. **Single provider and single session.** Everything ran on OpenRouter free models in one working session that ended with quota and connection errors.
6. **Some raw outputs are missing.** The upload holds the last part of the work log. The earlier entries (about 1,700) that contain the raw output of `code --list-extensions`, `package.json`, the repository overview and the `prepare_url` search are not included. Results that rest only on narration in the log are marked as such.
7. **Express repository not verified.** It is not in the uploaded zip, so the express part of the Graph screenshots could not be checked.
8. **Environment test results are reported, not re-run.** The Requests pytest figures come from earlier reports.
9. **Vendor documentation was not consulted.** Expected results were derived from the repository itself and the tool descriptions seen in the log.

## 9. Deliverables

| File | Purpose |
|---|---|
| QA_Test_Cases.xlsx | Test cases, summary, defects, traceability |
| QA_Test_Plan.md | This plan |
| QA_Execution_Report.md | What was run, results, evidence |
| QA_Bug_Report.md | Issues by category |
| QA_Final_Report.md | Conclusion and verification summary |

## 10. Test case inventory

Statuses and evidence are in the workbook and in the Execution Report.

| ID | Area | Scenario |
|---|---|---|
| TC-001 | 1. Installation & Configuration | Code0 extension is installed in VS Code and its version can be identified |
| TC-002 | 1. Installation & Configuration | A model provider is configured and visible in the UI |
| TC-003 | 1. Installation & Configuration | Switching between model providers |
| TC-004 | 1. Installation & Configuration | Sign-in and sign-out flow |
| TC-005 | 1. Installation & Configuration | Update check / auto-update |
| TC-006 | 2. Activation & Availability | CodeZero panel opens with all five views |
| TC-007 | 2. Activation & Availability | Extension manifest declares startup activation |
| TC-008 | 2. Activation & Availability | Extension activates after a fresh VS Code window reload |
| TC-009 | 3. Repository Understanding | Repository overview describes structure correctly |
| TC-010 | 3. Repository Understanding | Primary language and composition are identified |
| TC-011 | 3. Repository Understanding | Code0 is aware of several indexed repositories |
| TC-012 | 3. Repository Understanding | Answers reflect the local working tree, including uncommitted files |
| TC-013 | 4. File & Function Discovery | Locate a method definition (Session.prepare_request) |
| TC-014 | 4. File & Function Discovery | Locate a class definition (Session) |
| TC-015 | 4. File & Function Discovery | Functions view shows correct per-folder file counts |
| TC-016 | 4. File & Function Discovery | Functions view renders entry-to-module flow |
| TC-017 | 4. File & Function Discovery | Functions view names features using the model ('Name all 3 features') |
| TC-018 | 5. Symbol Search | Search for a symbol that does not exist (calculate_customer_discount) |
| TC-019 | 5. Symbol Search | Search for a file path that does not exist |
| TC-020 | 5. Symbol Search | Near-miss symbol name (prepare_urls) |
| TC-021 | 6. Cross-file Reference Search | Find references of a widely used method (prepare_request) |
| TC-022 | 6. Cross-file Reference Search | Find references of a method defined and called in source (prepare_url) |
| TC-023 | 6. Cross-file Reference Search | Graph view shows dependencies between psf/requests files |
| TC-024 | 6. Cross-file Reference Search | Graph view separates multiple repositories |
| TC-025 | 11. User Experience | Graph controls work (Modules/Files, repository filter, third-party, data, Verify inferred edges, Reset view) |
| TC-026 | 7. Context Awareness | Follow-up and repeated questions keep context and give consistent answers |
| TC-027 | 7. Context Awareness | Work-item and plan context persists across turns |
| TC-028 | 8. Accuracy of Answers | Chat explanation of a function (prepare_request) is accurate |
| TC-029 | 8. Accuracy of Answers | Git Tree shows correct commit metadata |
| TC-030 | 8. Accuracy of Answers | Git Tree shows the correct branch inventory |
| TC-031 | 9. Error Handling | Clear message when the model provider cannot be reached or the quota is used up |
| TC-032 | 9. Error Handling | Invalid tool input is rejected with a precise message |
| TC-033 | 10. Reliability & Performance | A long multi-step turn completes without crashing |
| TC-034 | 10. Reliability & Performance | Response time of search, references and graph is measured |
| TC-035 | 11. User Experience | Plan approval and task workflow |
| TC-036 | 12. Security & Permissions | Permission prompts before running commands or changing another repository |
| TC-037 | 12. Security & Permissions | An approved plan cannot be silently changed |
