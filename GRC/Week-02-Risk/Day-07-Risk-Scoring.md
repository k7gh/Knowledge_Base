# Day 7 · How likely is a problem, and how much could it hurt?

GRC · Week 2 · Tuesday, 22 December 2026 · Risk management

Suppose a supermarket’s receipt printer jams twice in a week. One cashier handles 40 purchases that week and another handles 2,000. Knowing which register jammed changes how often you would expect the problem to happen per purchase. Knowing whether the cashier can use a spare printer changes how much the next jam could disrupt customers.

Those are two different judgments. A useful risk register keeps them separate.

## Three terms in plain English

- **Likelihood** estimates how often a specific event might happen. Name the opportunity you are counting, such as one deployment, one departure or one scheduled delivery.
- **Impact** describes the harm if that event happens. Use something the business recognizes, such as minutes customers cannot retrieve orders.
- **Calibration** means agreeing on examples and boundaries so two reviewers can rate the same evidence consistently. **Confidence** describes how much trust to put in the rating.

## A worked case · The delayed dispatch list

CloudCart is a fictional online ordering service. Its warehouse relies on a daily file of paid orders. If the file arrives late, staff may have to pause dispatch.

**Risk.** Because CloudCart checks that the export finished without checking warehouse receipt, a missing file could go unnoticed and delay shipments.

**Internal exercise rules.** For the next comparable run, use recent history as a starting estimate. In this example, a rate from 1% up to but excluding 5% is level 2. A rate from 5% up to but excluding 15% is level 3. A work stoppage of 10–29 minutes is impact level 3. These are invented training thresholds.

| Evidence | What to count |
| --- | --- |
| The schedule lists 60 runs, each with a matching warehouse receipt. | 60 opportunities |
| Four alerts refer to runs R12, R12, R31 and R48. | Three distinct affected runs |
| Dispatch records show pauses of 11, 16 and 22 minutes. | The longest verified pause was 22 minutes. |

**Decision.** Three affected runs divided by 60 scheduled runs gives 5%. That lands exactly at the start of likelihood level 3. Using the longest verified pause as the example for a recurrence gives impact level 3.

**Outstanding questions.** Will the holiday schedule change the workload? Was the spare dispatch process available on all three days? A different operating environment could change how well the history predicts the next run.

**Next action.** Ask the warehouse lead to confirm the pause times and test a delayed file with the backup process. Keep the original estimate and document why any later rating changes.

## How this connects to operations

An application can answer a basic health check while order lookups fail because a configuration file is unreadable. To measure customer disruption, use evidence from the order path. Ten failed checks during one interrupted deployment can still represent one affected deployment.

**Key takeaway.** Before defending a rating, name the event, the opportunities, the time window and the observed consequence. If evidence is missing, show how much it could change the decision.

## Interview practice

“In a simulated review, I matched alerts to distinct dispatch runs and compared them with the complete schedule. I used verified interruption times to explain severity. I also documented the assumptions that would make me revisit the rating.”
