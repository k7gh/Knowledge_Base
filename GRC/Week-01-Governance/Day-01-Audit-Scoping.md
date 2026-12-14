# Day 1 · Who can see or change a customer’s order?

GRC foundations · 14 December 2026 · Governance and audit scope

Imagine a restaurant promises to keep delivery addresses private. You check who can open the order book. Then you notice the kitchen printer makes a second copy, and a manager can give new staff access to the ordering system. Where else should you look?

**Audit scope** means deciding what to examine to answer a particular question. Start with the promise. Follow the information, then follow the people and systems that can change what happens to it.

## Three ideas in plain English

| Term | What it means at the restaurant |
| --- | --- |
| Governance | The manager decides who may read addresses and who approves access. |
| Risk | Someone without permission could read a printed order. |
| Compliance | You check whether the restaurant followed the rules that apply to it. |

A **control** is an action that reduces a risk, such as requiring approval before someone can view orders. **Evidence** is what you inspect to see whether it happened, such as a dated approval and a record of the access actually granted.

## The CloudCart exercise

CloudCart is a fictional online store. Its internal promise for 1–30 November 2026 was that only authorized people and services could view or change order details. This is a practice review, with no conclusion about real compliance.

A customer types an address into CloudCart’s checkout page. The page sends it to the Orders API, the program that handles order requests. The program saves the order in a PostgreSQL database. The customer then goes to PayCo to pay.

| What to examine | Why it matters | What to ask for |
| --- | --- | --- |
| Checkout, Orders API and database | They handle the address directly. | A diagram of where the fields go and a list of who can read or change them. |
| Identity provider | It gives support staff access through groups. | November membership changes and approvals. |
| GitHub Actions | It can change the code that handles addresses. | A deployment record linked to the exact change and its approval. |
| PayCo | Another company takes payments. CloudCart still controls the handoff. | A sample with sensitive values removed showing which fields return, plus the agreement describing each party’s responsibilities. |
| Application logs | A troubleshooting setting could create an extra copy of an address. | Logging settings from the relevant dates and a list of fields recorded. |

## Worked example · Did an address reach the logs?

On November 18, an engineer recorded that detailed logging was enabled for 15 minutes on a test system. The attached setting said `capture_body=true`, which could copy information submitted by customers. The attachment did not identify which system used it. A November 23 log entry showed a request ID, a path and a response code.

**Decision:** Keep logging in scope. The later entry cannot tell us what the live service recorded five days earlier. The evidence also does not establish that a customer address was exposed.

**Next step:** Ask the platform engineer for the live service’s dated settings and a list of recorded fields from those 15 minutes. If addresses were stored, check who could read them and how long the copies remained.

## Connect it to DevOps

A successful `/health` check tells you that the app answered a simple request. It leaves another question open. Could someone view an order without permission? To investigate that, compare approved access with actual permissions and test with fictional accounts.

## Explain it in an interview

“In a practice audit, I traced an order from checkout to the database. I included the deployment pipeline because it could change how the application handled addresses. When the logging evidence covered a different date, I requested records from the incident window and kept the question open.”

**Practice question:** A manager says the payment provider handles everything. What would you ask to see before deciding which parts of checkout to include?
