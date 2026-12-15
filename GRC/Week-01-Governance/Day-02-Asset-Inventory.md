# Day 2 · Who is responsible for this system?

GRC · Week 1 · 15 December 2026 · Asset inventory and ownership

Imagine a restaurant with a list of refrigerators. A technician discovers a small fridge in the delivery room. It works, and someone checks its temperature, but the list says nothing about it. If the temperature rises overnight, who decides whether the food is safe to use?

A digital inventory has the same purpose. It helps people find what matters, understand what could go wrong and reach someone who can make a decision.

## Four terms in everyday language

| Term | Meaning |
| --- | --- |
| Asset | Something the service relies on or needs to protect. A database, deployment workflow, hosted login service or copy of a report can qualify. |
| Inventory | A maintained list of those assets, what they do, where they run, what they contain and who is responsible. |
| Accountable owner | The person or role authorized to make decisions about an asset and answer for them. |
| Operator | The team that runs or maintains the asset. It may have a different role from the owner. |

A provider can operate a service while the customer organization still makes decisions about its own users, configuration and data.

## How to check an inventory

Start with the service boundary. For a fictional online store, trace customer orders from the browser through the application to the database. Then look for tools that deploy software, grant access, monitor requests or create additional copies of information.

1. **Compare in both directions.** Check live records against the inventory to find omissions. Check the inventory against live records to flag outdated entries or gaps in the evidence.
2. **Match by a stable identifier.** A display name can change. Use a resource ID and environment where possible. Record uncertain matches for review.
3. **Check what each source proves.** A successful request shows a system answered. A configuration tag suggests a contact. An approved assignment can establish who accepted responsibility.
4. **Report the denominator.** State which sources and dates you covered. An accurate count for one environment says little about an environment you never examined.

## Worked case · A forgotten delivery report

This training example uses a fictional internal rule. Every active production data store needs a registered record and an internal owner who has accepted responsibility.

**Evidence.** A December 15 job history shows a delivery report written to storage ID `report-17`. The same ID appears in a production storage export. A field list shows delivery addresses. The inventory has no matching ID. A tag says “Dispatch,” and the operations team handles alerts.

**Risk.** An extra copy of addresses could escape routine access and retention reviews.

**Decision.** Add a provisional entry for the store and record the missing inventory entry. List Dispatch as a possible contact. Leave ownership unconfirmed until someone with the right authority accepts it. The evidence supports a documentation gap. It does not show that anyone read the report without permission.

**Open questions.** Who approves access? How long are reports kept? Is the destination already registered under another identifier?

**Next action.** Ask the service lead to reconcile the storage ID, confirm the owner and provide the dated assignment. Recheck the updated inventory against the storage export before closing the issue.

## From monitoring to governance

An application may log a successful request after a customer has timed out. A monitoring tool may also be working perfectly while nobody has agreed to review its alerts. Technical behavior and human responsibility each need their own evidence.

**Key takeaway:** If you find a system, record it. If you have only a clue about ownership, label it as a clue and give someone a specific follow-up.

## Interview practice

“In a simulated review, I compared the asset register with deployment records and storage exports. I matched systems by ID, separated operational contacts from confirmed owners and recorded the evidence needed to close each gap. I reported coverage only for the systems I could verify.”
