# Day 6 · Write a risk statement a business owner can use

GRC · Week 2 · Monday, 21 December 2026 · Risk management

Imagine the freezer alarm in a restaurant rings only in the kitchen. The building is empty overnight. “Freezer alarm issue” gives the owner very little to work with. Try this instead.

> Because nobody can hear the alarm after closing, a freezer failure could go unnoticed overnight, forcing the restaurant to discard food and cancel morning orders.

That sentence gives the owner three things to discuss. What makes the problem possible? What could happen? What would it cost the business in time, money or service?

## How to build the sentence

| Part | Plain meaning | Check your wording |
| --- | --- | --- |
| Cause or condition | Something that makes the event possible | Can you point to evidence for it? |
| Event | A specific thing that could go wrong | Could someone recognize it in a record? |
| Impact | What the event would mean for people or operations | Who would have to do what differently? |

A **finding** records what you observed against a rule. A **risk** describes an uncertain outcome. A **control** is an action that can reduce the chance of that outcome or limit the harm. A **risk register** is a working list of these scenarios, their owners and the decisions still needed.

An observed problem can support a risk about what might happen next. Keep the two easy to distinguish. If a team missed one alert, say so. If you have no record of spoiled food, describe that consequence as a possibility.

## Worked case · A dispatch report arrives late

CloudCart is a fictional online ordering service. Its **internal dispatch rule** says the daily list of paid orders must reach the warehouse by 07:00. This deadline belongs to the exercise.

| Synthetic evidence | What it establishes |
| --- | --- |
| Job J41 reported success at 06:42 | The export program finished. |
| Warehouse receipt W41 recorded the same file at 07:18 | The file arrived 18 minutes late. |
| The alert configuration checks only whether the export job finished | A late arrival can escape this check. |

**Risk statement.** Because dispatch monitoring checks only export completion, a late file could go unnoticed until the first truck leaves, delaying deliveries and creating extra work for customer support.

**Decision.** Record the late receipt as an observed exception. Open a risk for undetected delays and propose the dispatch manager as owner. The records do not show whether a truck left without any orders.

**Outstanding questions.** When did the first truck leave? Was there a backup list? Which orders, if any, missed dispatch?

**Next action.** Match the file to the loading manifest. Ask engineering to test a deliberately delayed file in a practice environment and confirm that someone receives an alert before dispatch.

## Connect it to DevOps

A successful deployment job tells you that the job finished. A check of the running release and a fresh order lookup tell you what customers could actually use. Look for the same difference between a completed task and a verified result when reviewing audit evidence.

**Key takeaway.** Write one specific path from an observed condition to a possible event and its business consequence. Record the evidence that could change your judgment.

## Interview practice

“In a simulated dispatch review, I matched an export record to a warehouse receipt and identified a late handoff. I documented the delay separately from the possibility of missed deliveries. I proposed a business owner and a test that would show whether the team could detect the next delay in time.”
