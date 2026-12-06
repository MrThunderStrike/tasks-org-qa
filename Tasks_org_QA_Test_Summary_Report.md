# Test Summary Report - Tasks.org

**Version:** 1.0  
**Report date:** December 5, 2026  
**Report type:** Retrospective manual QA training portfolio report  
**Historical testing:** November 27-28, 2026 (initial setup reviewed November 26)  
**Application version:** 15.14.1

## 1. Test Objective

The objective was to evaluate selected core functionality, task name input validation, user interface (UI) behavior, application lifecycle and data persistence, offline operations, installation and Android compatibility of Tasks.org. Testing focused on observable functional outcomes, identification of potential defects and assessment of the selected features against defined test acceptance criteria.

This is an independent training project, not an official product acceptance or release certification exercise. No new application testing was performed for this retrospective report.

## 2. Test Environment

| Attribute | Physical device | Emulator |
|---|---|---|
| Device | OnePlus 13R | Android Emulator - Medium Phone |
| OS | Android 16 | Android 17 |
| API level | 36 | 37 |
| Application version | 15.14.1 | 15.14.1 |
| Version verification | About screen | ADB package metadata |
| Synchronization | Not configured (tester-confirmed) | Not configured (tester-confirmed) |
| Observed theme | Dark | Light |
| Historical execution | November 27-28, 2026 | November 28, 2026 |

**Tools:** Windows, Android Studio, Android Emulator, Android Debug Bridge (ADB), Windows Command Prompt (`certutil` for APK checksum calculation), and Qase for test management and retrospective reporting. Screenshots and historical tester confirmations supported the execution records.

The physical-device version was verified through the displayed About screen. The emulator package `org.tasks` was verified through ADB, with `versionName=15.14.1`, `versionCode=151410`, `minSdk=26` and `targetSdk=36`. Matching version names do not establish binary equivalence between the two environments.

## 3. Test Scope

| Area | Tested scope |
|---|---|
| Core and additional functional operations | TASK-1 to TASK-6: create, rename, delete, cancel deletion, complete and save with an empty task name |
| Application lifecycle and data persistence | TASK-7 to TASK-10: backgrounding, Recent Apps dismissal, Force-stop and device reboot |
| Offline testing | TASK-11 to TASK-13: local task creation, editing and deletion under historical offline conditions |
| Character input validation | TASK-14, TD-01 to TD-07: seven selected input categories |
| Exploratory input length | TASK-14 procedure reused for TD-08 to TD-11: 1, 50, 100 and 500 ASCII characters |
| Android 17 compatibility | TASK-1, TASK-2, TASK-3, TASK-7 and TASK-8 repeated on the emulator |
| Installation and launch | Physical-device installed status and onboarding review; emulator APK installation, package registration, metadata and initial launch |

The scope was restricted to local task operations without configured cloud synchronization. Account management, cloud synchronization, notifications and reminders, recurring tasks, subtasks, comprehensive settings and other task attributes, accessibility, performance, security, comprehensive network transition/recovery testing, upgrade testing and broader OS/device coverage were not established by this project. The Android 17 comparison did not cover all Android 16 scenarios.

Installation and setup checks were not counted as formal Test Case execution results. No formal product requirements were available to establish complete requirements coverage or classify every observed behavior.

## 4. Testing Approach

| Approach | Application |
|---|---|
| Manual black-box testing | Evaluated observable UI behavior against selected acceptance criteria, without inspecting internal implementation or database contents. |
| Risk-based scenario selection | Prioritized core CRUD flows and selected lifecycle scenarios for Android 17 compatibility. |
| Positive and negative testing | Verified valid task operations and handling of empty and whitespace-only task names. |
| Controlled test data and state | Used artificial task names, a reference task and checks for preservation of relevant attributes. |
| Data-driven testing | Reused TASK-14 with seven character input rows, subsequently represented by a Qase parameter group. |
| Exploratory, BVA-inspired testing | Investigated four selected input lengths and list rendering; no established maximum or exhaustive formal Boundary Value Analysis (BVA) was available. |
| Compatibility comparison | Compared five selected functional outcomes across the physical device and emulator. |
| Retrospective reporting | Recorded historical outcomes in three Qase Test Runs, using screenshots and tester reports rather than repeating application testing. |

Input categories were chosen to investigate diverse character handling, not to claim comprehensive Equivalence Partitioning (EP) against verified requirements. Historical results reflect the selected acceptance criteria, not independently established official product specifications.

## 5. Test Execution Summary

### 5.1 Formal Qase results

| Test Run | Recording date | Distinct cases within run | Passed | Total results | Recorded step results |
|---|---|---:|---:|---:|---:|
| Android 16 - Core, Lifecycle and Offline | 2026-11-29 | 13 | 13 | 13 | 50 |
| Android 16 - Input Validation | 2026-11-30 | 1 | 7 | 7 | 21 |
| Android 17 - Compatibility | 2026-12-01 | 5 | 5 | 5 | 21 |
| **Project total (deduplicated cases)** | | **14** | **25** | **25** | **92** |

| Metric | Result |
|---|---:|
| Completed Qase Test Runs | 3 |
| Android 16 formal execution results | 20/20 Passed |
| Android 17 formal execution results | 5/5 Passed |
| Formal Pass Rate | 100% (25/25) |
| Failed / Blocked / Untested / Retest / Skipped / Invalid | 0 / 0 / 0 / 0 / 0 / 0 |
| Additional exploratory input length iterations | 4 |
| Total historical test iterations | 29 |
| Confirmed application defects | 0 |
| Recorded observations | 2 |

The seven parameterized character input iterations belong to one Test Case (TASK-14) and are already included in the 20 Android 16 execution results. The five Android 17 scenarios reuse existing Test Cases; they do not increase the number of distinct cases. The four exploratory length iterations are not formal Qase Passed results. Qase timestamps and recorded durations relate to retrospective documentation, not the original application execution durations.

### 5.2 Results by testing area

| Area | Outcome within the selected scope |
|---|---|
| Functional | 6/6 Passed. Task creation, renaming, deletion, deletion cancellation, completion and empty-name handling matched selected acceptance criteria. |
| Lifecycle | 4/4 Passed. The reference task remained available with its recorded name, completion status and visible priority indicator after the selected lifecycle scenarios. |
| Offline | 3/3 Passed. Local task creation, editing and deletion succeeded under the historical offline conditions; the reference task was preserved. |
| Character validation | 7/7 Passed: six inputs accepted and one whitespace-only input rejected as expected under the selected criteria. |
| Exploratory length | All four selected inputs accepted according to the historical record; longer names displayed with an ellipsis. Not included in the formal Pass Rate. |
| Compatibility | 5/5 Passed. Selected Android 17 CRUD and lifecycle outcomes were consistent with the Android 16 outcomes at UI level. |
| Installation and launch | Emulator ADB installation returned Success, package registration and metadata were verified, and the initial My Tasks empty state was observed. Physical-device installed status, onboarding and displayed version were historically reviewed. Setup is excluded from formal counts. |

## 6. Findings and Observations

**Confirmed application defects: 0 within the selected scope.** Two observations were recorded; neither was classified as a confirmed defect.

| ID | Reference | Finding | Classification |
|---|---|---|---|
| OBS-001 | TASK-6; TASK-14 / TD-05 | Empty and whitespace-only (three ordinary spaces) task names were discarded without validation feedback, according to historical tester reports. No additional visible task was created. | Potential usability concern; explicit feedback requirements unconfirmed. |
| OBS-002 | TASK-8, both environments | The Completed section was initially collapsed after Recent Apps dismissal and relaunch. The original task remained visible after manual expansion. | UI state observation; persistence of the expansion state was not an established requirement. |

### Exploratory input length findings

| Data ID | Length | Historical outcome |
|---|---:|---|
| TD-08 | 1 | Accepted; task name visible on one line. |
| TD-09 | 50 | Accepted; list rendering with an ellipsis. |
| TD-10 | 100 | Accepted; list rendering with an ellipsis. |
| TD-11 | 500 | Accepted; list rendering with an ellipsis. |

The tester reported that full long task names remained available when reopened for editing. Exact stored character counts and text equality were not independently verified. Visual truncation is not evidence of data loss, and 500 characters is the maximum tested length, not a verified application limit. This rendering finding is documented separately and is not an additional confirmed defect or numbered observation.

## 7. Limitations and Residual Risks

| Area | Limitation and remaining uncertainty |
|---|---|
| Requirements and coverage | No formal product requirements were available to establish full coverage or validate all expected behavior. Untested features may contain defects. |
| UI and historical evidence | Static screenshots support selected observable states, not every action, transient message, exact wait time, process termination, reboot completion or internal storage operation. Some step-level Actual Results repeat Expected Results and rely on historical reporting. |
| Input validation | Exact saved character counts, Unicode code points and the maximum supported input length remain unverified. Long-name preservation and absence of transient feedback rely on tester confirmation. |
| Offline testing | Airplane mode and successful UI outcomes are visible at selected moments. Continuous network isolation and restoration rely on historical tester confirmations; network recovery and synchronization were not assessed. |
| Compatibility | Only five selected scenarios were compared. Device type, OS, architecture and configuration differ. The cause of the observed dark/light theme difference and exact binary equivalence were not verified. |
| Installation | The local APK checksum matched a tester-supplied published digest; the available release screenshot shows only a digest prefix. This does not independently establish publisher authenticity or signature validity. Upgrade behavior and the original physical-device installation process were not established. Four historical Android 16 installation screenshots are unavailable in the portfolio. |
| Reporting and traceability | Qase attachment references are retained, but the original PDFs do not embed the screenshots. The separate evidence inventory indexes selected evidence, not a one-to-one mapping for all historical attachments. |
| Publication | Local folder placement was visually verified. Exact local file hashes, full truncated filenames, final screenshot metadata privacy and repository link resolution remain to be checked before public release of the portfolio. |

### Supporting documentation and evidence

The portfolio contains 54 indexed evidence files: 51 screenshots (48 WebP and 3 permanently redacted PNG copies) and 3 privacy-reviewed Qase PDF reports containing 58 pages. Original reports and screenshots were preserved during redaction; the indexed PDFs have account display names and internal URLs removed, and the terminal screenshots have selected personal identifiers removed. No new application test results were generated during evidence organization.

- [QA Evidence Inventory](Tasks_org_QA_Evidence_Inventory.md) - file-level traceability, observations, privacy treatment and evidence limitations.
- [Exploratory Input Length Testing Report](Practice_215_Tasks_org_Exploratory_Input_Length_Testing_Report.md) - TD-08 to TD-11, detailed exploratory results.
- [Android 16 - Core, Lifecycle and Offline Qase report](evidence/qase/TASK_Android16_Core_Lifecycle_Offline_Report_Redacted.pdf)
- [Android 16 - Input Validation Qase report](evidence/qase/TASK_Android16_Input_Validation_Report_Redacted.pdf)
- [Android 17 - Compatibility Qase report](evidence/qase/TASK_Android17_Compatibility_Report_Redacted.pdf)

## 8. QA Conclusion

The selected functionality performed consistently with the established test acceptance criteria. All 25 formal execution results were recorded as Passed across three retrospective Qase Test Runs, and four additional exploratory input length outcomes were documented separately. No confirmed application defects were identified within the tested scope. The two recorded observations remain subject to clarification of product requirements.

The 100% formal Pass Rate applies only to the 25 selected execution results and does not establish 100% test coverage, complete Android compatibility or a defect-free application. Substantial functionality remains untested, and the available evidence is insufficient to establish overall application quality or recommend an unrestricted production release. The results support a limited positive assessment of the tested local task workflows on the two specified environments.
