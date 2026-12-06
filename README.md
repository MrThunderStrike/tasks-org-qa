# Tasks.org - Android Mobile QA Portfolio

Independent manual QA training project focused on local task management in Tasks.org 15.14.1. The project demonstrates test design, manual execution, Android lifecycle and compatibility testing, evidence collection, and retrospective test management in Qase.

Historical testing: November 27-28, 2026; initial setup reviewed November 26. Qase reporting: November 29-December 1, 2026. This is a training portfolio, not an official release certification.

## Results at a glance

| Metric | Result |
|---|---:|
| Distinct Test Cases | 14 |
| Formal execution results | 25/25 Passed |
| Formal Pass Rate | 100% |
| Additional exploratory input length iterations | 4 |
| Total historical test iterations | 29 |
| Recorded step results | 92 |
| Completed Qase Test Runs | 3 |
| Confirmed defects | 0 |
| Recorded observations | 2 |
| Indexed evidence files | 54 (51 screenshots, 3 PDF reports) |

The 100% Pass Rate applies only to the selected formal execution results. It does not establish full test coverage or a defect-free application. The exploratory length checks are excluded from the formal Pass Rate.

## Test environment and tools

| Attribute | Physical device | Emulator |
|---|---|---|
| Device | OnePlus 13R | Android Emulator - Medium Phone |
| Android version | Android 16 (API 36) | Android 17 (API 37) |
| App version | 15.14.1 | 15.14.1 |
| Synchronization | Not configured (tester-confirmed) | Not configured (tester-confirmed) |

**Tools:** Windows, Android Studio, Android Emulator, ADB, Windows Command Prompt (`certutil`), and Qase.

## Testing scope and skills demonstrated

| Area | Coverage |
|---|---|
| Functional and negative testing | Create, rename, delete, cancel deletion, complete tasks, and handle empty names |
| Lifecycle and data persistence | Backgrounding, Recent Apps dismissal, Force-stop and device reboot |
| Offline testing | Local task creation, editing and deletion under historical offline conditions |
| Data-driven input validation | Seven character input categories, including whitespace-only rejection |
| Exploratory testing | BVA-inspired checks of 1, 50, 100 and 500 characters |
| Compatibility testing | Five selected UI-level scenarios compared across Android 16 and Android 17 |
| Installation and launch verification | ADB installation, package registration, version metadata and initial launch on the emulator |
| QA documentation | Test design, Expected/Actual Results, Qase execution records, evidence traceability and privacy review |

## Execution summary

| Retrospective Qase Test Run | Passed | Step results | Report |
|---|---:|---:|---|
| Android 16 - Core, Lifecycle and Offline | 13/13 | 50 | [PDF](evidence/qase/TASK_Android16_Core_Lifecycle_Offline_Report_Redacted.pdf) |
| Android 16 - Input Validation | 7/7 | 21 | [PDF](evidence/qase/TASK_Android16_Input_Validation_Report_Redacted.pdf) |
| Android 17 - Compatibility | 5/5 | 21 | [PDF](evidence/qase/TASK_Android17_Compatibility_Report_Redacted.pdf) |
| **Total** | **25/25** | **92** | |

The seven parameterized character iterations belong to one Test Case (TASK-14). Android 17 compatibility scenarios reuse five existing cases. Qase records document historical results; the reporting sessions were not new application test executions.

## Key findings

- **OBS-001 - Potential usability concern:** empty and whitespace-only task names were discarded without reported validation feedback. No confirmed defect was established.
- **OBS-002 - UI state observation:** the Completed section was initially collapsed after Recent Apps dismissal and relaunch on both Android versions. The reference task remained available after expansion.
- **Exploratory rendering finding:** longer task names were displayed with an ellipsis. Full text preservation was tester-reported; exact stored character counts and the maximum supported input length remain unverified.

## Project documentation

| Document | Purpose |
|---|---|
| [Test Summary Report](Tasks_org_QA_Test_Summary_Report.md) | Test objective, methodology, scope, results, findings and residual risks |
| [Evidence Inventory](Tasks_org_QA_Evidence_Inventory.md) | File-level traceability for all 54 indexed evidence files, privacy treatment and limitations |
| [Exploratory Input Length Testing Report](Practice_215_Tasks_org_Exploratory_Input_Length_Testing_Report.md) | Detailed exploratory input length results and limitations |

### Selected screenshot evidence

| Scenario | Evidence |
|---|---|
| TASK-1 - Task creation | [Android 16](evidence/functional/TASK-01_Task_Created.webp) |
| TASK-11 - Offline creation | [Android 16](evidence/offline/TASK-11_Task_Created_Offline.webp) |
| TASK-8 - Collapsed Completed section | [Android 16](evidence/lifecycle/TASK-08_Completed_Section_Collapsed.webp) / [Android 17](evidence/compatibility/TASK-08_Android17_Completed_Section_Collapsed.webp) |
| TASK-14 / TD-11 - 500-character input rendering | [Android 16](evidence/input-validation/TASK-14_TD-11_Exploratory_Length_500.webp) |

## Limitations

Testing was limited to selected local task workflows. Cloud synchronization, account management, reminders, recurring tasks, broader settings, accessibility, performance, security, upgrades and comprehensive device compatibility were not established. No formal product requirements were available to establish complete requirements coverage or classify every observed behavior.

Screenshots support selected visible UI states, not every action, timing, process state or continuous network condition. Four historical physical-device installation screenshots were unavailable. Matching application version names do not prove binary equivalence. Qase reports contain attachment filenames rather than embedded screenshots; the Evidence Inventory links to separately organized evidence. Public-facing report and terminal screenshot copies have been redacted; original private exports are excluded from the intended portfolio.

## Conclusion

The selected local task workflows met the defined test acceptance criteria, with no confirmed defects within the tested scope. The results support a limited positive assessment of the tested scenarios, not a recommendation for unrestricted production release. See the [Test Summary Report](Tasks_org_QA_Test_Summary_Report.md) for the full assessment.
