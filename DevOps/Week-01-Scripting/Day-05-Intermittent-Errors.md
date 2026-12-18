# Day 5 · When order lookups sometimes fail

DevOps · Week 1 · Friday, 18 December 2026 · Bash and Python

Imagine a supermarket with four checkout lanes. One card reader occasionally stops working. A manager calls the front desk and gets an immediate answer. Meanwhile, some shoppers have to try their cards twice, and one leaves without finishing. The manager needs to know how often the reader failed and how many shoppers ran into trouble. Those questions use different counts.

## What the signals mean

- **Intermittent** means the same operation sometimes succeeds and sometimes fails. A single successful check can miss the problem.
- **HTTP 503** means the service replied that it was temporarily unable to handle the request. The status alone cannot identify the broken component.
- A **health check** tests a particular path. A lightweight check may work even when an order lookup needs an unavailable inventory service.
- A **request** is one attempt. A customer can make several attempts. A successful retry can still leave the customer with a frustrating experience.

## Try a small local example

On macOS or Linux, paste this block into a terminal with Python 3 installed. It reads a fictional set of observations directly from the terminal. It needs no server, accounts or network connection.

```bash
python3 - <<'PY'
rows = [
    ("desk", "/health", 200),
    ("blue", "/orders", 503),
    ("blue", "/orders", 200),
    ("gold", "/orders", 200),
    ("gold", "/orders", 200),
    ("gold", "/orders", 200),
]
orders = [(u, s) for u, path, s in rows if path == "/orders"]
failed = [u for u, s in orders if s == 503]
people = {u for u, s in orders}
print("Failed attempts:", len(failed), "of", len(orders))
print("People affected:", len(set(failed)), "of", len(people))
PY
```

The shell passes the lines between the two markers to Python. Each row holds a fictional visitor, the requested path and the response code. The list keeps every attempt. A set keeps each label once, even when it appears repeatedly.

Expect one failed attempt out of five, or 20%. One of two shoppers encountered an error, or 50%. Both shoppers had a successful lookup during this sample. There is no record here of a completed purchase, so lost sales remain unknown.

## Avoid a misleading recovery report

A common mistake is to mix healthy checks and customer traffic into one percentage. More monitoring traffic can make the overall number look better even while customers keep seeing errors.

Save the original observations. After a fix, repeat the same customer operation in a fresh window and compare equal workloads. Check the client responses against the server log. If a counter records failures since startup, compare its value before and after the test. Old failures can remain visible long after the service recovers.

**Key takeaway.** When reporting a percentage, name what you counted, what you divided by and which period you observed.

## Interview practice

“In a local exercise, I reproduced an intermittent failure with repeated order lookups. I measured both failed attempts and distinct customers affected, then checked recovery using fresh traffic. I kept any claim about lost sales separate because I had no checkout evidence.”
