# Tasks.org - QA Evidence Inventory

**Version:** 1.0  
**Prepared:** December 5, 2026  
**Scope:** Selected historical Android 16 and Android 17 test evidence, installation evidence and retrospective Qase execution reports.

## 1. Purpose and test environment

This inventory provides file-level traceability between Test Cases, Test Data IDs, observations and their supporting evidence. It is an index of selected portfolio evidence, not an exhaustive record of every screenshot or test action. No new application testing was performed for this inventory.

| Attribute | Physical device | Emulator |
|---|---|---|
| Application | Tasks.org | Tasks.org |
| Version | 15.14.1 | 15.14.1 |
| Device | OnePlus 13R | Medium Phone emulator |
| OS | Android 16 (API 36) | Android 17 (API 37) |
| Historical testing | November 27-28, 2026 | November 28, 2026 |
| Synchronization | Not configured (tester-confirmed) | Not configured (tester-confirmed) |

## 2. Evidence overview

| Category | Directory | Files | Scope |
|---|---|---:|---|
| Functional | `evidence/functional/` | 8 WebP | TASK-1 to TASK-6 |
| Lifecycle | `evidence/lifecycle/` | 10 WebP | TASK-7 to TASK-10 |
| Offline | `evidence/offline/` | 8 WebP | TASK-11 to TASK-13 |
| Input Validation | `evidence/input-validation/` | 11 WebP | TASK-14, TD-01 to TD-11 |
| Compatibility | `evidence/compatibility/` | 9 WebP | TASK-1, 2, 3, 7, 8 on Android 17 |
| Installation | `evidence/installation/` | 2 WebP + 3 PNG | Android 17 installation and launch |
| Qase | `evidence/qase/` | 3 PDF | Three retrospective Test Runs |
| **Total** | | **54** | **51 screenshots + 3 PDFs** |

The 14 distinct Test Cases are represented by 25 formal execution results (20 on Android 16 and 5 on Android 17), all recorded as Passed in Qase, and 92 recorded step results. Four additional exploratory input length checks are documented separately and are not included in the 25 Passed results. No confirmed application defects were identified within the tested scope; two observations were recorded.

## 3. File-level traceability

File links are relative to the repository root. Historical times below are visible device UI times or recorded sequence references, not verified capture metadata. Installation file timestamps and Qase recording dates are identified separately.


### 3.1 Functional - Android 16

November 27, 2026. All six selected functional Test Cases passed: creation, editing, deletion, deletion cancellation, completion and empty-name handling. No confirmed defects were identified within this scope.

| Reference | Historical time / reference | Evidence file | Visible evidence / limitation |
|---|---|---|---|
| TASK-1 | 20:59 | [TASK-01_Task_Created.webp](evidence/functional/TASK-01_Task_Created.webp) | My Tasks shows `Go shopping`, unchecked blue checkbox. |
| TASK-2 | 21:25 | [TASK-02_Task_Renamed.webp](evidence/functional/TASK-02_Task_Renamed.webp) | `Go shopping edited` visible, blue unchecked checkbox unchanged. |
| TASK-3 | 22:09 | [TASK-03_Deletion_Confirmation.webp](evidence/functional/TASK-03_Deletion_Confirmation.webp) | Delete this task? dialog over correct target, Cancel and OK visible. |
| TASK-3 | 22:11 | [TASK-03_Task_Deleted.webp](evidence/functional/TASK-03_Task_Deleted.webp) | My Tasks empty-state message, not proof of database deletion. |
| TASK-4 | 23:07 | [TASK-04_Task_Preserved_After_Cancel.webp](evidence/functional/TASK-04_Task_Preserved_After_Cancel.webp) | Target retained, unchecked blue checkbox; Cancel action itself not captured. |
| TASK-5 | 23:31 | [TASK-05_Task_Completed.webp](evidence/functional/TASK-05_Task_Completed.webp) | Completed section, checked blue checkbox, struck-through target, Task completed Snackbar and Undo. |
| TASK-6 | 23:52 | [TASK-06_Empty_Name_Input.webp](evidence/functional/TASK-06_Empty_Name_Input.webp) | Creation form with empty Task name placeholder. |
| TASK-6 | 23:53 | [TASK-06_Empty_Name_Final_State.webp](evidence/functional/TASK-06_Empty_Name_Final_State.webp) | Completed reference preserved, no additional visible task; absence of transient feedback remains tester-reported. |

### 3.2 Lifecycle - Android 16

November 28, 2026. Screenshots support visible task data preservation across backgrounding, Recent Apps dismissal, force-stop and device reboot. They do not establish process state, exact wait times or reboot completion independently.

| Reference | Historical time / reference | Evidence file | Visible evidence / limitation |
|---|---|---|---|
| TASK-7 | 15:18 prior | [TASK-07_Recent_Apps_Card_Visible.webp](evidence/lifecycle/TASK-07_Recent_Apps_Card_Visible.webp) | Tasks card with completed reference; time not displayed. |
| TASK-7 | 15:18 | [TASK-07_Task_Preserved_After_Backgrounding.webp](evidence/lifecycle/TASK-07_Task_Preserved_After_Backgrounding.webp) | Completed reference preserved. |
| TASK-8 | 15:29 prior | [TASK-08_No_Recent_Tasks.webp](evidence/lifecycle/TASK-08_No_Recent_Tasks.webp) | No recent tasks; time not displayed. |
| TASK-8 | 15:29 | [TASK-08_Completed_Section_Collapsed.webp](evidence/lifecycle/TASK-08_Completed_Section_Collapsed.webp) | OBS-002: Completed collapsed. |
| TASK-8 | 15:30 | [TASK-08_Completed_Section_Expanded.webp](evidence/lifecycle/TASK-08_Completed_Section_Expanded.webp) | Reference visible after expansion. |
| TASK-9 | 16:02 | [TASK-09_Force_Stop_Confirmation.webp](evidence/lifecycle/TASK-09_Force_Stop_Confirmation.webp) | Android force-stop confirmation. |
| TASK-9 | 16:03 | [TASK-09_Force_Stop_App_Info.webp](evidence/lifecycle/TASK-09_Force_Stop_App_Info.webp) | Dimmed Force stop and app version. |
| TASK-9 | 16:03 | [TASK-09_Task_Preserved_After_Force_Stop.webp](evidence/lifecycle/TASK-09_Task_Preserved_After_Force_Stop.webp) | Completed reference preserved. |
| TASK-10 | Not displayed | [TASK-10_Device_Restart_Menu.webp](evidence/lifecycle/TASK-10_Device_Restart_Menu.webp) | Restart option, not proof of reboot. |
| TASK-10 | 16:16 | [TASK-10_Task_Preserved_After_Reboot.webp](evidence/lifecycle/TASK-10_Task_Preserved_After_Reboot.webp) | Completed reference preserved. |

### 3.3 Offline - Android 16

November 28, 2026. Creation, editing and deletion were accepted under the historical offline conditions. Airplane mode and successful UI outcomes are visible at selected moments. Continuous network isolation and network restoration rely on historical tester confirmation.

| Reference | Historical time / reference | Evidence file | Visible evidence / limitation |
|---|---|---|---|
| TASK-11 | 17:03 | [TASK-11_Airplane_Mode_Enabled.webp](evidence/offline/TASK-11_Airplane_Mode_Enabled.webp) | Airplane mode enabled. |
| TASK-11 | 17:09 | [TASK-11_Task_Created_Offline.webp](evidence/offline/TASK-11_Task_Created_Offline.webp) | Go shopping offline and reference visible. |
| TASK-12 | 17:20 | [TASK-12_Airplane_Mode_Enabled.webp](evidence/offline/TASK-12_Airplane_Mode_Enabled.webp) | Airplane mode enabled. |
| TASK-12 | 17:21 | [TASK-12_Offline_Task_Name_Edited.webp](evidence/offline/TASK-12_Offline_Task_Name_Edited.webp) | Edited name in form. |
| TASK-12 | 17:22 | [TASK-12_Task_Renamed_Offline.webp](evidence/offline/TASK-12_Task_Renamed_Offline.webp) | Renamed offline task and reference visible. |
| TASK-13 | 17:30 | [TASK-13_Airplane_Mode_Enabled.webp](evidence/offline/TASK-13_Airplane_Mode_Enabled.webp) | Airplane mode enabled. |
| TASK-13 | 17:31 | [TASK-13_Offline_Deletion_Confirmation.webp](evidence/offline/TASK-13_Offline_Deletion_Confirmation.webp) | Deletion dialog over correct target. |
| TASK-13 | 17:31 | [TASK-13_Task_Deleted_Offline.webp](evidence/offline/TASK-13_Task_Deleted_Offline.webp) | Only reference remains visible. |

### 3.4 Input Validation - Android 16

November 28, 2026. Seven character input iterations (TD-01 to TD-07) passed the selected criteria: six accepted inputs and one expected rejection. Four exploratory input lengths (TD-08 to TD-11) were accepted in the historical record; these are not formal Qase Passed results. Longer names are rendered with an ellipsis in My Tasks. Full long-name preservation was tester-reported; exact stored counts and maximum supported length remain unknown. See the [Exploratory Input Length Testing Report](Practice_215_Tasks_org_Exploratory_Input_Length_Testing_Report.md).

| Reference | Historical time / reference | Evidence file | Visible evidence / limitation |
|---|---|---|---|
| TASK-14 / TD-01 | 19:09 | [TASK-14_TD-01_Alphanumeric_Accepted.webp](evidence/input-validation/TASK-14_TD-01_Alphanumeric_Accepted.webp) | Go shopping 2. |
| TASK-14 / TD-02 | 19:10 | [TASK-14_TD-02_Numeric_Accepted.webp](evidence/input-validation/TASK-14_TD-02_Numeric_Accepted.webp) | 23421. |
| TASK-14 / TD-03 | 19:11 | [TASK-14_TD-03_Mixed_Special_Characters_Accepted.webp](evidence/input-validation/TASK-14_TD-03_Mixed_Special_Characters_Accepted.webp) | Mixed text and special characters. |
| TASK-14 / TD-04 | 19:12 | [TASK-14_TD-04_Special_Characters_Accepted.webp](evidence/input-validation/TASK-14_TD-04_Special_Characters_Accepted.webp) | Special characters. |
| TASK-14 / TD-05 | 19:13 | [TASK-14_TD-05_Whitespace_Rejected_Final_State.webp](evidence/input-validation/TASK-14_TD-05_Whitespace_Rejected_Final_State.webp) | Only completed reference visible; three spaces tester-reported. |
| TASK-14 / TD-06 | 19:15 | [TASK-14_TD-06_Unicode_Symbols_Accepted.webp](evidence/input-validation/TASK-14_TD-06_Unicode_Symbols_Accepted.webp) | Unicode symbol rendering. |
| TASK-14 / TD-07 | 19:15 | [TASK-14_TD-07_Emoji_Accepted.webp](evidence/input-validation/TASK-14_TD-07_Emoji_Accepted.webp) | Emoji rendering. |
| TASK-14 / TD-08 (exploratory) | 19:35 | [TASK-14_TD-08_Exploratory_Length_1.webp](evidence/input-validation/TASK-14_TD-08_Exploratory_Length_1.webp) | A visible. |
| TASK-14 / TD-09 (exploratory) | 19:36 | [TASK-14_TD-09_Exploratory_Length_50.webp](evidence/input-validation/TASK-14_TD-09_Exploratory_Length_50.webp) | Ellipsis; length attribution by upload order/historical record. |
| TASK-14 / TD-10 (exploratory) | 19:36 | [TASK-14_TD-10_Exploratory_Length_100.webp](evidence/input-validation/TASK-14_TD-10_Exploratory_Length_100.webp) | Ellipsis; length attribution by upload order/historical record. |
| TASK-14 / TD-11 (exploratory) | 19:39 | [TASK-14_TD-11_Exploratory_Length_500.webp](evidence/input-validation/TASK-14_TD-11_Exploratory_Length_500.webp) | Ellipsis; transient overlay at lower left. |

### 3.5 Compatibility - Android 17

November 28, 2026. All five selected emulator scenarios demonstrated consistent observable functional outcomes compared with Android 16 within the tested UI-level scope. This is not a claim of full Android 17 compatibility or binary equivalence. Dark physical-device and light emulator themes were observed; their cause was not independently established.

| Reference | Historical time / reference | Evidence file | Visible evidence / limitation |
|---|---|---|---|
| TASK-1 | 09:04 | [TASK-01_Android17_Task_Created.webp](evidence/compatibility/TASK-01_Android17_Task_Created.webp) | Created task visible. |
| TASK-2 | 09:07 | [TASK-02_Android17_Task_Renamed.webp](evidence/compatibility/TASK-02_Android17_Task_Renamed.webp) | Renamed task visible. |
| TASK-3 | 09:09 | [TASK-03_Android17_Deletion_Confirmation.webp](evidence/compatibility/TASK-03_Android17_Deletion_Confirmation.webp) | Delete confirmation. |
| TASK-3 | 09:10 | [TASK-03_Android17_Task_Deleted.webp](evidence/compatibility/TASK-03_Android17_Task_Deleted.webp) | Empty state. |
| TASK-7 | Before 09:15 | [TASK-07_Android17_Recent_Apps_Card_Visible.webp](evidence/compatibility/TASK-07_Android17_Recent_Apps_Card_Visible.webp) | Tasks card visible; time faint. |
| TASK-7 | 09:15 | [TASK-07_Android17_Task_Preserved_After_Backgrounding.webp](evidence/compatibility/TASK-07_Android17_Task_Preserved_After_Backgrounding.webp) | Completed reference preserved. |
| TASK-8 | 09:17 | [TASK-08_Android17_No_Recent_Items.webp](evidence/compatibility/TASK-08_Android17_No_Recent_Items.webp) | No recent items; time faint. |
| TASK-8 | 09:18 | [TASK-08_Android17_Completed_Section_Collapsed.webp](evidence/compatibility/TASK-08_Android17_Completed_Section_Collapsed.webp) | OBS-002 collapse. |
| TASK-8 | 09:19 | [TASK-08_Android17_Completed_Section_Expanded.webp](evidence/compatibility/TASK-08_Android17_Completed_Section_Expanded.webp) | Reference visible after expansion. |

### 3.6 Installation - Android 17

November 28, 2026 historical setup. Five screenshots cover release asset selection, local APK details, SHA-256 calculation, ADB installation, package registration and metadata, and the initial application launch. Installation is setup evidence, not a counted formal Test Case execution. The release screenshot shows only a digest prefix; full published digest comparison relied on tester-supplied data. APK authenticity, upgrade behavior and complete application functionality are not established.

| Reference | Historical time / reference | Evidence file | Visible evidence / limitation |
|---|---|---|---|
| Setup | Not displayed | [01_Android17_GitHub_APK_Release.webp](evidence/installation/01_Android17_GitHub_APK_Release.webp) | 15.14.1 release assets, selected APK variant, digest prefix. |
| Setup | 28 Nov 21:45 file timestamp | [02_Android17_Local_APK_File_Details_Redacted.png](evidence/installation/02_Android17_Local_APK_File_Details_Redacted.png) | 27,642,708-byte APK; Windows username and volume serial masked. |
| Setup | Not displayed | [03_Android17_SHA256_Checksum_Redacted.png](evidence/installation/03_Android17_SHA256_Checksum_Redacted.png) | Successful local SHA-256 calculation; username masked. |
| Setup | Not displayed | [04_Android17_ADB_Installation_and_Package_Metadata_Redacted.png](evidence/installation/04_Android17_ADB_Installation_and_Package_Metadata_Redacted.png) | Install Success; org.tasks; versionName 15.14.1, versionCode 151410, minSdk 26, targetSdk 36; username masked. |
| Setup | 08:56 | [05_Android17_Initial_My_Tasks_Empty_State.webp](evidence/installation/05_Android17_Initial_My_Tasks_Empty_State.webp) | Empty My Tasks; emulator header. |

### 3.7 Qase execution reports - retrospective documentation

The reports preserve recorded actions, expected and actual results, test data, statuses and recording timestamps. These are retrospective records, not new application executions; Qase recorded durations are not original historical test durations. Exploratory length checks are excluded.

| Test Run | Scope | Recording date | Pages | Passed results | Step results | Evidence file |
|---|---|---|---:|---:|---:|---|
| Core, Lifecycle and Offline | TASK-1 to TASK-13 | 2026-11-29 | 30 | 13 | 50 | [TASK_Android16_Core_Lifecycle_Offline_Report_Redacted.pdf](evidence/qase/TASK_Android16_Core_Lifecycle_Offline_Report_Redacted.pdf) |
| Input Validation | TASK-14 / TD-01 to TD-07 | 2026-11-30 | 15 | 7 | 21 | [TASK_Android16_Input_Validation_Report_Redacted.pdf](evidence/qase/TASK_Android16_Input_Validation_Report_Redacted.pdf) |
| Compatibility | TASK-1, 2, 3, 7, 8 | 2026-12-01 | 13 | 5 | 21 | [TASK_Android17_Compatibility_Report_Redacted.pdf](evidence/qase/TASK_Android17_Compatibility_Report_Redacted.pdf) |
| **Total** | | | **58** | **25** | **92** | |

Attachment references such as `image.png` are retained in the reports, but the original PDF exports do not embed the screenshots. The separately indexed screenshots support selected steps or final UI outcomes; a one-to-one mapping for all historical Qase attachments is not claimed.

## 4. Observations and defect status

| ID | Observation | Supporting evidence reference | Classification |
|---|---|---|---|
| OBS-001 | Whitespace-only input (three ordinary spaces) was rejected without reported validation feedback. | TASK-14 / TD-05 (section 3.4) | Potential usability concern; not a confirmed defect |
| OBS-002 | After Recent Apps dismissal and relaunch, Completed was initially collapsed on both Android versions. The original task remained visible after expansion. | TASK-8 (sections 3.2 and 3.5) | UI state observation; not a confirmed defect |

The ellipsis for 50-, 100- and 500-character inputs is a separate exploratory rendering observation, not an additional confirmed defect. The lack of established requirements limits defect classification; it does not prove that the observed behavior is correct in every situation.

## 5. Privacy and redaction

- Three terminal screenshots were permanently redacted to remove the Windows username and, where visible, disk volume serial number. Redacted copies are flattened PNG files; original uploads were preserved. The other 48 screenshot copies retain their uploaded WebP format. Technical identifiers such as the QA working directory, local emulator identifier and APK checksum were intentionally retained.
- Three Qase PDFs were permanently redacted to remove account display-name occurrences and printed internal Qase URLs. Clickable attachment links and PDF metadata were removed. The prior review also removed accessibility tag structures. Visible test content, page counts and result counts were preserved. Attachment filenames remain visible as non-clickable references.
- Only the reviewed copies are indexed. Original PDFs, CSV exports and the APK are retained outside the public portfolio directory. Final screenshot metadata review and publication privacy audit remain pending.

## 6. Evidence limitations and missing items

- Screenshots do not independently prove every test step, action, setting, process state, exact wait duration or internal storage operation. Historical tester confirmations supplement the visible evidence where recorded. An empty list does not prove database deletion.
- TD-05 shows the final state, not the exact three-space input or absence of transient feedback. TD-09 and TD-10 share the same visible prefix and time; their attribution follows historical records and upload order. Full text equality, exact saved character counts and Unicode code-point identity were not independently verified. The maximum tested length was 500 characters; the maximum supported length remains unknown.
- Four historical Android 16 installation screenshots were unavailable: Google Play installed status, onboarding, initial My Tasks empty state and About/version screen. Their absence is recorded rather than reconstructed; the original historical review is not replaced by this inventory.
- Local folder views established visible placement and file counts; full local filename suffixes where truncated, local file hashes and exact device-file provenance remain unverified. Archive filenames were checked against this index. Repository link resolution must be verified on the actual repository before publication.

## 7. Conclusion

The selected evidence set contains 54 files across seven categories, representing all 14 distinct formal Test Cases and five selected compatibility scenarios. The inventory supports traceability of historical outcomes within the stated scope; it is not proof of exhaustive coverage, absence of defects or release readiness.
