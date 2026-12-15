# QA Execution Report - Code0 VS Code Extension

## 1. Summary

The product under test is the **Code0 VS Code extension** (`frigga.code0` 2.3.2). psf/requests was used only as the code base to exercise it.

| Status | Count |
|---|---:|
| PASS | 23 |
| FAIL | 2 |
| BLOCKED | 1 |
| NOT EXECUTED | 11 |
| **Total** | **37** |

- Executed with a definite outcome (PASS + FAIL): **25 of 37 (67.6%)**
- Pass rate of executed tests: **92.0%**
- Issues logged: 1 confirmed defect, 3 potential defects, 2 environment issues, 2 feature requests, 2 observations

Results by area:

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

## 2. Environment and setup

| Item | Value | Source |
|---|---|---|
| Product under test | Code0 VS Code extension, `frigga.code0`, version 2.3.2 (also shown as CodeZero) | Work log, Figures 1-4 |
| Host | VS Code on Windows (the checkout uses Windows line endings and does not create symlinks) | Work log, repository checks |
| Model provider | OpenRouter, free models | Work log header, Figure 4 |
| Repositories indexed by Code0 | psf/requests, expressjs/express, juel07/to-do-list | Work log (search scope note) |
| Test-environment repository | psf/requests, Requests 2.34.2, branch `code0-qa-assessment`, `D:\intern\requests` | Work log; `__version__.py` checked |
| Python / pytest | 3.10.11 / 9.2.0 | Reported in earlier drafts; not re-verified |
| Work log dates | 2026-12-14 to 2026-12-15 | Work log, file timestamps |

## 3. How the testing was done

The evidence for this report comes from three places:

| Key | Description |
|---|---|
| LOG | Code0 chat work log (uploaded text file): plan submission, approval, task run, tool outputs, provider notices. |
| FIG-1 | proofs_of_code0.docx, image 1: Graph view, All repositories, Files mode; express cluster with index.js hub. |
| FIG-2 | proofs_of_code0.docx, image 2: Graph view with psf/requests module nodes and the express cluster. |
| FIG-3 | proofs_of_code0.docx, image 3: Functions view for src/requests with the 'OpenRouter returned an empty answer' message. |
| FIG-4 | proofs_of_code0.docx, image 4: Git Tree with branches, changes, and commit 579cd9f details. |
| VER | Independent checks made during this review on the uploaded repository: grep, git show, git branch -a, git ls-files, line reads, static import analysis. |

The work log is a record of a Code0 chat session in which Code0's tools (repository overview, symbol lookup, code search, find-references, plan submission and tasks) were used against psf/requests. The screenshots show the Git Tree, Functions and Graph views. Every fact Code0 reported (line numbers, call sites, commit data, branch counts, file counts) was compared with the uploaded repository.

Checks made against the repository (all on the uploaded copy):

- `sed -n 395p;511p;908p src/requests/sessions.py` - confirmed the class and method lines
- `grep -rn prepare_request` and `grep -rn prepare_url` - located real definitions and call sites
- `grep -rn calculate_customer_discount` - no match outside the QA files
- `git show 579cd9f`, `git branch -a`, `git ls-files` - checked the Git Tree screenshot and file counts
- A static import analysis of `src/requests` (73 intra-package import edges) - checked the Graph screenshot

## 4. Detailed results

| ID | Area | Scenario | Status | Key observation | Evidence |
|---|---|---|---|---|---|
| TC-001 | 1 | Code0 extension is installed in VS Code and its version can be identified | **PASS** | Work log records `code --list-extensions` returning frigga.code0, installed as frigga.code0-2.3.2. The CodeZero panel is visibly running inside VS Code (Figures 1-4). | LOG; FIG-1..4 |
| TC-002 | 1 | A model provider is configured and visible in the UI | **PASS** | Chat header shows 'OpenRouter - free' (work log). The Git Tree commit-message box shows an 'OpenRouter' provider drop-down (Figure 4). | LOG; FIG-4 |
| TC-003 | 1 | Switching between model providers | **NOT EXECUTED** | Not performed. Only OpenRouter free models were used. | - |
| TC-004 | 1 | Sign-in and sign-out flow | **NOT EXECUTED** | Not performed. No sign-in or sign-out flow was exercised or captured. | - |
| TC-005 | 1 | Update check / auto-update | **NOT EXECUTED** | Not performed. No older version was installed. | - |
| TC-006 | 2 | CodeZero panel opens with all five views | **PASS** | All four screenshots show the CodeZero tab with the five view buttons: Git Tree, Chat, Functions, Tasks, Graph. Git Tree, Functions and Graph were opened and rendered. | FIG-1..4; LOG |
| TC-007 | 2 | Extension manifest declares startup activation | **PASS** | Work log reports activation onStartupFinished and entry dist/extension.js 'per extension package.json'. | LOG |
| TC-008 | 2 | Extension activates after a fresh VS Code window reload | **NOT EXECUTED** | Not performed. | - |
| TC-009 | 3 | Repository overview describes structure correctly | **PASS** | Overview described a Python project with a src/requests package, a tests suite and docs. Checkout has .github, docs, ext, src, tests at top level and 19 modules in src/requests. | LOG; VER |
| TC-010 | 3 | Primary language and composition are identified | **PASS** | Overview reported Python 37 files, Markdown 13, YAML 12. Python is correctly the primary language. Git tracks 39 .py, 18 .md and 12 YAML files. | LOG; VER |
| TC-011 | 3 | Code0 is aware of several indexed repositories | **PASS** | Search note names psf/requests, expressjs/express and juel07/to-do-list. Graph legend lists expressjs/express and psf/requests with 'All repositories' selected (Figures 1, 2). | LOG; FIG-1; FIG-2 |
| TC-012 | 3 | Answers reflect the local working tree, including uncommitted files | **PASS** | Result note says 'this machine's checkout (includes uncommitted changes)' and returned hits in QA_Deliverables/*.md, files that were new or modified and uncommitted (also visible as unstaged in Figure 4). | LOG; FIG-4 |
| TC-013 | 4 | Locate a method definition (Session.prepare_request) | **PASS** | Returned src/requests/sessions.py line 511. The checkout has `def prepare_request(self, request: Request) -> PreparedRequest:` on line 511. | LOG; VER |
| TC-014 | 4 | Locate a class definition (Session) | **PASS** | Returned sessions.py line 395 (class) and line 908 (function). Line 395 is `class Session(SessionRedirectMixin):`. Line 908 is `def session() -> Session:`. | LOG; VER |
| TC-015 | 4 | Functions view shows correct per-folder file counts | **PASS** | Figure 3 shows src/requests = 19 files and tests = 15 files. git tracks 19 .py files under src/requests and 15 under tests. | FIG-3; VER |
| TC-016 | 4 | Functions view renders entry-to-module flow | **PASS** | Figure 3 shows entries conf.py, help.py and packages.py flowing through __version__, __init__, models, sessions, utils, adapters, auth, _types and on to cookies, status_codes, api, hooks, _internal_utils, compat, structures, exceptions. docs/conf.py does contain `import requests` (line 27). | FIG-3; VER |
| TC-017 | 4 | Functions view names features using the model ('Name all 3 features') | **BLOCKED** | Figure 3 shows a red message 'OpenRouter returned an empty answer' above the 'Name all 3 features' button; no names are shown. | FIG-3; LOG |
| TC-018 | 5 | Search for a symbol that does not exist (calculate_customer_discount) | **PASS** | 0 matches, with an explicit note that psf/requests, expressjs/express and juel07/to-do-list were not searched because their source is indexed from editors. Grep finds no such symbol in the repository code. | LOG; VER |
| TC-019 | 5 | Search for a file path that does not exist | **PASS** | count 0, matches empty, same notSearched scope note (raw output in work log). The file does not exist in the checkout. | LOG; VER |
| TC-020 | 5 | Near-miss symbol name (prepare_urls) | **NOT EXECUTED** | Not performed. | - |
| TC-021 | 6 | Find references of a widely used method (prepare_request) | **FAIL** | Raw output: count 5, all inside QA_Deliverables/*.md. None from sessions.py, tests or docs. Grep finds 19 matching lines outside QA files (sessions.py 2, tests/test_requests.py 13, docs/user/advanced.rst 3, HISTORY.md 1). | LOG; VER |
| TC-022 | 6 | Find references of a method defined and called in source (prepare_url) | **FAIL** | Work log records 0 references. Grep finds models.py lines 441 and 483, plus a separate same-named helper in tests/conftest.py (lines 15, 36, 41). | LOG; VER |
| TC-023 | 6 | Graph view shows dependencies between psf/requests files | **PASS** | Figure 2 shows nodes compat.py, _internal_utils.py, auth.py, cookies.py, structures.py, adapters.py, _types.py, sessions.py, exceptions.py, utils.py and __init__.py with dependency arrows. All names exist. A static analysis finds 73 intra-package import edges; sessions.py imports 12 sibling modules; models.py and compat.py are the most imported (10 each). | FIG-2; VER |
| TC-024 | 6 | Graph view separates multiple repositories | **PASS** | Figures 1 and 2 show expressjs/express in blue (index.js hub with utils.js) and psf/requests in green, with a REPOSITORIES legend and no edges between them. | FIG-1; FIG-2 |
| TC-025 | 11 | Graph controls work (Modules/Files, repository filter, third-party, data, Verify inferred edges, Reset view) | **NOT EXECUTED** | Controls are visible in Figures 1 and 2 and 'Files' mode with 'All repositories' was in use. The other controls were not exercised. | FIG-1; FIG-2 |
| TC-026 | 7 | Follow-up and repeated questions keep context and give consistent answers | **NOT EXECUTED** | Not performed in the chat UI. | - |
| TC-027 | 7 | Work-item and plan context persists across turns | **PASS** | Work item 6b2031bda25f3964b64acf33 was referenced consistently through plan submission, a failed call, work-status lookups, resubmission, approval, branch switch to code0-qa-assessment and task execution. | LOG |
| TC-028 | 8 | Chat explanation of a function (prepare_request) is accurate | **NOT EXECUTED** | Not performed in the chat UI. | - |
| TC-029 | 8 | Git Tree shows correct commit metadata | **PASS** | Figure 4: 579cd9f 'Drop pypy 3.9 and add pypy 3.11 support', Nate Prewitt, authored 2025-03-31 10:43:23 -0700, committed 2025-05-01 21:54:57 -0500, parent c54d034, 2 files (+10 -1). `git show` matches exactly (run-tests.yml +5 -1, HISTORY.md +5). | FIG-4; VER |
| TC-030 | 8 | Git Tree shows the correct branch inventory | **PASS** | Figure 4 shows 10 branches: 2 local (code0-qa-assessment, main) and 8 origin (bug, dependabot, proposed, 3.0, init_level_types, main, update-3.0). `git branch -a` shows 2 local and 8 remote branches, excluding the origin/HEAD alias. | FIG-4; VER |
| TC-031 | 9 | Clear message when the model provider cannot be reached or the quota is used up | **PASS** | Notice: '52 of 50 free-model requests used today ... Buying $10 of OpenRouter credits raises the limit to 1,000 a day.' Later: 'Could not reach OpenRouter: fetch failed Check the connection and send again'. | LOG |
| TC-032 | 9 | Invalid tool input is rejected with a precise message | **PASS** | code0_plan_submit returned 'Invalid input: expected string, received undefined at work_id'. The next calls (work status, resubmission) succeeded. | LOG |
| TC-033 | 10 | A long multi-step turn completes without crashing | **PASS** | Planning turn: 11m 47s, 524k tokens, 46 tool calls; plan submitted and approved; 'Run all' then started the 5 tasks. | LOG |
| TC-034 | 10 | Response time of search, references and graph is measured | **NOT EXECUTED** | Not performed. Only the total duration of one long turn was logged. | - |
| TC-035 | 11 | Plan approval and task workflow | **PASS** | Code0 held the plan ('Waiting for a human to approve it'), then reported '5 tasks in 5 phases are ready in the Tasks panel. Press Run on one, or Run all.' After Run all the tasks were started one at a time and recorded as complete in .code0/tasks. It also showed plan-quality hints on submission. | LOG; VER |
| TC-036 | 12 | Permission prompts before running commands or changing another repository | **NOT EXECUTED** | Notices were seen: 'Any command you run will ask the user first' and 'asks before changing scholarshift-build'. The prompts themselves were not captured. | LOG |
| TC-037 | 12 | An approved plan cannot be silently changed | **NOT EXECUTED** | Not tested as a controlled test. The log shows the plan file rewritten (39 to 31 lines) after the approval notice, with no re-approval request visible. | LOG |

## 5. Failed tests

**TC-021 - find-references for `prepare_request`.** Code0 returned five results, all in `QA_Deliverables/*.md`. The repository has 19 matching lines outside those files (`src/requests/sessions.py` 2, `tests/test_requests.py` 13, `docs/user/advanced.rst` 3, `HISTORY.md` 1). The real call site `sessions.py:635` is missing.

**TC-022 - find-references for `prepare_url`.** The log records 0 results. The repository defines it at `src/requests/models.py:483` and calls it at line 441.

Both are linked to **DEF-001**. The raw output exists in the log for TC-021; for TC-022 only the narrated result is available.

## 6. Blocked test

**TC-017 - Functions view "Name all 3 features".** The view showed "OpenRouter returned an empty answer" (Figure 3). The feature depends on an external model, and the same session recorded the free-tier quota as used up (52 of 50 requests). The link is likely but not proven, so the test is BLOCKED and recorded as POT-001 and ENV-002.

## 7. Tests not executed

| ID | Scenario | Reason |
|---|---|---|
| TC-003 | Switching between model providers | Not performed. Only OpenRouter free models were used. |
| TC-004 | Sign-in and sign-out flow | Not performed. No sign-in or sign-out flow was exercised or captured. |
| TC-005 | Update check / auto-update | Not performed. No older version was installed. |
| TC-008 | Extension activates after a fresh VS Code window reload | Not performed. |
| TC-020 | Near-miss symbol name (prepare_urls) | Not performed. |
| TC-025 | Graph controls work (Modules/Files, repository filter, third-party, data, Verify inferred edges, Reset view) | Controls are visible in Figures 1 and 2 and 'Files' mode with 'All repositories' was in use. The other controls were not exercised. |
| TC-026 | Follow-up and repeated questions keep context and give consistent answers | Not performed in the chat UI. |
| TC-028 | Chat explanation of a function (prepare_request) is accurate | Not performed in the chat UI. |
| TC-034 | Response time of search, references and graph is measured | Not performed. Only the total duration of one long turn was logged. |
| TC-036 | Permission prompts before running commands or changing another repository | Notices were seen: 'Any command you run will ask the user first' and 'asks before changing scholarshift-build'. The prompts themselves were not captured. |
| TC-037 | An approved plan cannot be silently changed | Not tested as a controlled test. The log shows the plan file rewritten (39 to 31 lines) after the approval notice, with no re-approval request visible. |

## 8. Actual observations worth noting

- **Honest about scope.** For absent symbols and paths Code0 returned zero matches and said which repositories it had not searched (TC-018, TC-019).
- **Accurate symbol location.** `prepare_request` and `Session` were found on the correct lines (TC-013, TC-014).
- **Accurate Git data.** Commit 579cd9f and the branch inventory match git exactly (TC-029, TC-030).
- **Accurate Functions view counts.** 19 files in `src/requests` and 15 in `tests` (TC-015).
- **Working tree aware.** Results included uncommitted files (TC-012).
- **Weak spot.** The find-references feature misses real source call sites (DEF-001).
- **Clear errors.** Provider failure and invalid tool input produced readable messages (TC-031, TC-032).

## 9. Environment figures (not Code0 results)

Earlier reports recorded Requests' own test suite as 630 passed, 1 failed, 3 skipped, 1 xfailed. These numbers were not re-run for this report. They describe the test environment only. The one failing test is explained by ENV-001: `tests/certs/valid/ca` is a git symlink that was not created on this Windows checkout. This is unrelated to Code0.

## 10. Corrections to earlier drafts

Earlier drafts of these files contained errors that this version corrects:

- Earlier drafts counted 15 passes, then 10. The workbook is now rebuilt from evidence and the figures are 23 PASS, 2 FAIL, 1 BLOCKED, 11 NOT EXECUTED (total 37).
- `find_references("prepare_url")` returning 0 was described as a verified true negative. It is not: `prepare_url` is defined in `src/requests/models.py` (line 483) and called at line 441. The case is now a FAIL (TC-022).
- `find_references("prepare_request")` returning five hits in QA documents was described as "prose conflation". The larger problem is that real call sites in `sessions.py`, the tests and the docs were missing (TC-021).
- The missing Requests fixture was described as an absent file. It is a git symlink that was not created on Windows (ENV-001).
- Sign-in was marked BLOCKED although nothing external prevented it. It is now NOT EXECUTED (TC-004).
- A Vor (production features) case was removed because no raw evidence for it is in the uploaded material.
- Several cases listed as PASS in earlier drafts rested on GUI steps that were never run. They are NOT EXECUTED here.

## 11. Limitations and missing evidence

1. **No chat-level GUI testing.** The screenshots show the Git Tree, Functions and Graph views only. The Chat and Tasks panels are evidenced through the work log text, not screenshots. Chat behaviours (follow-ups, repeated questions, explanations, nonsense input) were not run.
2. **No performance data.** Only the length of one long turn was logged.
3. **Sign-in, provider switching, updates and fresh-window activation were not run.**
4. **Permission prompts were not captured.** Only notices that prompts will appear were seen.
5. **Single provider and single session.** Everything ran on OpenRouter free models in one working session that ended with quota and connection errors.
6. **Some raw outputs are missing.** The upload holds the last part of the work log. The earlier entries (about 1,700) that contain the raw output of `code --list-extensions`, `package.json`, the repository overview and the `prepare_url` search are not included. Results that rest only on narration in the log are marked as such.
7. **Express repository not verified.** It is not in the uploaded zip, so the express part of the Graph screenshots could not be checked.
8. **Environment test results are reported, not re-run.** The Requests pytest figures come from earlier reports.
9. **Vendor documentation was not consulted.** Expected results were derived from the repository itself and the tool descriptions seen in the log.
