# Synthetic engineering walkthroughs

These examples are newly authored, fictional scenarios illustrating the original design. They are **not production data, original source code, actual customer reports or executed test results**.

## 1. A submission arrives before roster data

A Classroom event says assignment A has a submission from a student not present in the local enrolled roster. A naive import might discard the submission, or restart the entire course sync.

| Step | Intended handling |
|---|---|
| Receive event | Validate event, identify applicable scoped teacher/course and record processing state. |
| Process available items | Persist valid known-student submissions; retain the unresolved reference. |
| Repair missing relationship | Refresh the relevant roster within the current synchronization job. |
| Retry subset | Reprocess only previously unresolved items against the refreshed roster. |
| Still unresolved | Keep a visible failure or reconciliation candidate rather than fabricating a student match. |
| Scheduled repair | Incremental/full reconciliation can recover work after missed or interrupted events. |

This preserves successful work, reduces redundant provider requests and makes missing identity data explicit. Duplicate events and failures between persistence/acknowledgement still need reconciliation and testing.

## 2. Attendance from overlapping intervals

For an illustrative 60-minute session from 10:00 to 11:00, suppose one enrolled student has these provider intervals across two devices:

| Raw interval | Minutes |
|---|---:|
| 10:00–10:25 | 25 |
| 10:15–10:40 | 25 |
| 10:45–11:05 | 20 |

Clamp the last interval to 11:00, then merge overlapping presence. The union is 10:00–10:40 plus 10:45–11:00: **55 minutes**. Summing the raw intervals would incorrectly count 70 minutes.

For a hypothetical 80% presence threshold, 55 / 60 = 91.7%, so this fictional student meets the threshold. A different configurable lateness rule would be evaluated separately. A teacher-entered attendance correction should remain authoritative during automated recalculation. Unknown identities should enter review instead of being assigned to whoever has the closest-looking name.

## 3. Recover a partial reporting run

A fictional report run targets three eligible students.

| Recipient | Generation | Provider status | Next step |
|---|---|---|---|
| Student A | PDF stored | Delivered | No duplicate send |
| Student B | PDF stored | Status pending | Reconcile provider status before retry decision |
| Student C | Generation failed | Not sent | Retry eligible failed item |

The run has three independent recipient states. A retry must not treat a successful PDF generation as confirmation of delivery, or resend every successful recipient. Stable idempotency identities, delivery reconciliation and targeted work-item retry improve recoverability. Exactly-once external delivery still is not guaranteed.

## 4. AI grading: why criterion-level tests matter

For a fictional three-mark question with criteria A, B and C, a response satisfying only A and B should not receive all three marks merely because it contains some correct text.

| Input | Expected behavior for the synthetic rubric |
|---|---|
| All three criteria present | 3 / 3 |
| Criterion C removed | 2 / 3 |
| Blank answer | 0 / 3 |
| Unclear scan | Mark uncertainty and seek appropriate review |

The original early grading experiments used a reviewed human reference set, partial-answer tests and model/prompt comparisons. This scenario illustrates the evaluation approach, not measured AI accuracy. The platform was not an official examination marker.

[Back to README](README.md)
