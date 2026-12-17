# Day 4 · Turn an access policy into a procedure you can test

GRC · Week 1 · Thursday, 17 December 2026 · Governance and scope

Imagine a hotel guest checking out. The receptionist records the checkout, the front desk cancels the room key, and a garage attendant turns off the parking pass. If a manager asks when the guest lost access to the garage, the checkout receipt alone cannot answer that question.

The same problem comes up when someone leaves a software team. A single ticket might cover several ways to get in. Each one needs evidence.

## What makes a rule testable?

A **policy** states the outcome the organization wants. A **procedure** tells a person how to achieve it. An **audit test** tells a second person how to check what happened. An **evidence gap** means the available records leave a question unresolved.

CloudCart is a fictional online ordering service. Its internal training rules give the identity team four hours from the effective departure time to disable sign-in. The platform team has one hour from that same departure time to end access through existing cloud sessions. A session is access someone already obtained by signing in. These deadlines belong to the simulation.

A useful procedure answers five questions.

1. Which event starts the clock, and who authorizes it?
2. Who acts on each system, and how do they identify the correct account?
3. What must be true by the deadline?
4. Which record shows the action took effect, and who reviews it?
5. Who handles a delay, a missing record or evidence that access still works?

Start the audit with the complete list of departures from HR. Starting with closed tickets can hide anyone who never received a ticket. Match each person to their system accounts and keep unmatched records visible. This is the same idea as counting rejected lines in a log parser.

## Worked example · A temporary reporting role

**Fictional internal rule.** A support analyst’s temporary permission to view order reports must end within 30 minutes of the approved shift end.

**Risk.** The analyst could continue reading reports after the assignment ends.

| Evidence | What it establishes |
| --- | --- |
| Shift record H7 ends at 14:00 UTC | Permission must end by 14:30 |
| Ticket T7 closes at 14:12 | The operator marked the task complete |
| Application event R7 removes the matching role at 14:38 | The application removed the role eight minutes late |
| A check at 14:41 denies access to that report | The tested path was blocked at the time of the check |

**Decision.** Record a timing exception. The later denial supports recovery for the tested path. It cannot change the time when the role was removed.

**Outstanding questions.** Did the analyst open any reports during the delay? What allowed the ticket to close early? The records above do not establish that anyone viewed data.

**Next action.** Have the application owner review report activity for the interval and require the role removal event before closure. Test the next temporary assignment against the same deadline.

## Key takeaway

A reviewer should be able to repeat the test from the records alone. Preserve the starting event, identity, deadline, actual result and any unresolved question.

## Interview practice

“In a simulated access review, I translated a policy into timed steps for each owner. I compared the approved end time with the application’s own record, documented a late removal and checked recovery separately. I also identified the additional evidence needed to determine whether the access was used.”
