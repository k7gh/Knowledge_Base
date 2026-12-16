# Day 3 · Who does the work, and who can approve it?

GRC · Week 1 · 16 December 2026 · RACI and control ownership

A restaurant refrigerator stops cooling. A technician fixes it. The shift manager decides whether the food can still be served. The chef explains which ingredients were affected, and the front desk learns which dishes are available again. A repair receipt answers only one of those questions.

Software teams face the same problem. An alert can reach the right engineer while nobody has agreed to decide whether service has recovered.

## The four roles

A **RACI matrix** is a table with one activity per row. It records how people contribute to that activity.

| Letter | Role | Plain-language test |
| --- | --- | --- |
| R | Responsible | Who performs the work and produces the record? |
| A | Accountable | Who answers for the outcome and makes sure the work gets done? |
| C | Consulted | Whose input is needed before the decision? |
| I | Informed | Who needs the result afterward? |

An **approver** has authority to authorize a specific action. A **control owner** answers for whether a safeguard works over time. One person may hold both roles if the applicable rules allow it. Record the approval authority explicitly so an auditor can tell who was allowed to say yes.

## How to build a useful row

Start with a verb. “Backups” is too broad. “Restore a test copy” and “authorize use of the restored data” are separate activities. They produce different evidence and can have different owners.

For this fictional CloudCart exercise, use one accountable role and at least one responsible role per activity. Record unresolved assignments as open. Put suggested owners in a separate column until they accept. These are internal training conventions.

## Worked case · A backup restore

**Risk.** A restore job can finish successfully even if the recovered copy is missing recent orders. Releasing it too early could cause staff to act on incomplete information.

**Fictional internal rule.** A Data Manager must approve a restored copy before the reporting team uses it. The engineer who performs the restore cannot approve it.

| Activity | R | A | C | I | Evidence |
| --- | --- | --- | --- | --- | --- |
| Restore the copy in an isolated environment | Platform Engineer | Platform Lead | Database Analyst | Data Manager | Restore job ID and completion time |
| Compare the copy with the source and prepare the release request | Database Analyst | Data Manager | Platform Engineer | Reporting Lead | Comparison and dated decision tied to the copy ID |

**Evidence.** Job R17 completed at 09:00. An analyst recorded matching totals at 09:12. The reporting system opened copy R17 at 09:20. A manager wrote “looks good” at 09:25 without naming the copy.

**Decision.** The records support a completed restore and a comparison. The note alone cannot establish that the authorized manager approved R17 before use. Keep the approval check open.

**Outstanding questions.** Was there an earlier decision in the approval system? Did it identify R17 and the authorized reviewer?

**Next action.** Request the decision history for R17 and compare the approver and timestamp with the access record. If the history confirms late approval, document the timing exception. If records remain unavailable, describe the evidence limitation.

## Connect it to operations

A report showing server errors on an order route helps quantify the incident. The report alone cannot tell you who reviewed it, whether someone approved a change, or who accepted the recovery evidence. Keep the technical observation, the decision and the timestamps together.

**Key takeaway:** A RACI records the intended division of work. Test an actual event to see whether people followed it.

## Interview practice

“In a simulated review, I separated technical execution from the decision to release recovered data. I checked who had authority, matched records by copy ID and compared timestamps. When the evidence was incomplete, I documented the exact decision I still needed to verify.”
