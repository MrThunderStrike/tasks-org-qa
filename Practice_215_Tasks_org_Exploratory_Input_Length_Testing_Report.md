# Tasks.org - Exploratory Input Length Testing Report

**Practice:** #215  
**Report type:** Retrospective exploratory testing report  
**Original execution date:** November 28, 2026  
**Reference:** TC-TASK-014, Practices #162-163

## 1. Test Objective

Investigate task name input length behavior and identify potential input restrictions, UI rendering issues and data loss. The approach was inspired by Boundary Value Analysis (BVA), but it was exploratory rather than formal BVA because the official input boundaries were not established.

## 2. Test Environment

| Attribute | Value |
|---|---|
| Application | Tasks.org |
| Version | 15.14.1 |
| Device | OnePlus 13R |
| OS | Android 16 (API 36) |
| Testing date | November 28, 2026 |

## 3. Test Scope and Test Data

Four selected ASCII input lengths were investigated using the existing task name validation procedure. No official input length specification was available to the tester.

| Data ID | Test data | Length (characters) | Selection rationale |
|---|---|---:|---|
| TD-08 | `A` | 1 | Minimum non-empty candidate, following the earlier observed rejection of empty input |
| TD-09 | `Abcdef1234` repeated 5 times | 50 | Explore a potential single-line display boundary |
| TD-10 | `Abcdef1234` repeated 10 times | 100 | Explore rendering of a longer task name |
| TD-11 | `Abcdef1234` repeated 50 times | 500 | Investigate potential input length restrictions |

The task name input field and the task name rendering area in My Tasks were treated as distinct UI components.

## 4. Actual Results

| Data ID | Input acceptance | My Tasks rendering | Historical screenshot time |
|---|---|---|---|
| TD-08 | Accepted | `A` displayed on a single line | 19:35 |
| TD-09 | Accepted | Name visually truncated with an ellipsis | 19:36 |
| TD-10 | Accepted | Name visually truncated with an ellipsis | 19:36 |
| TD-11 | Accepted | Name visually truncated with an ellipsis | 19:39 |

All four inputs were accepted according to the historical execution record. No warnings or input length restrictions were reported. The tester confirmed that the full names of the 50-, 100- and 500-character tasks were preserved when reopened for editing. Baseline restoration was also tester-confirmed.

## 5. Findings and Observations

- Functional behavior: all four selected input lengths were accepted.
- UI rendering: longer task names were displayed with an ellipsis in My Tasks.
- Data preservation: full long task names were reportedly preserved when reopened for editing. Visual truncation alone does not establish data loss.
- Input restrictions: none were reported for the selected values; the maximum supported length remains unknown.
- Defects: no confirmed defects were identified within this exploratory scope.

## 6. Limitations and Conclusion

The maximum tested input length was 500 characters. This does not establish the maximum supported input length. The four selected values do not constitute exhaustive input length coverage or formal BVA around an established upper boundary.

Historical screenshots support visible list rendering and the final UI states, but do not independently establish exact saved character counts, full text equality or internal storage contents. Full long-name preservation and absence of warnings rely on historical tester confirmation. No official input length or rendering requirements were available to the tester, so compliance with such requirements cannot be established.

No defects were identified within the tested input length scope. The four exploratory outcomes are documented separately from formal Passed execution results in Qase. No new application testing was performed for this retrospective report.
