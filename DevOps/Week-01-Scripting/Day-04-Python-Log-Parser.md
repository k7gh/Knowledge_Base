# Day 4 · Can we trust the log report?

DevOps · Week 1 · Thursday, 17 December 2026 · Python log parsing

Imagine sorting restaurant receipts into two piles, filled orders and failed orders. Some receipts have torn corners where the result should be. You can still count the readable ones. Keep a tally of the damaged receipts too. Otherwise the busiest or most troublesome part of the day might disappear from the report.

## From a log line to a number

A **parser** reads text and pulls out the parts you need. A **malformed line** breaks the rules the parser expects. A **unit test** gives one piece of code a known input and checks whether the actual result matches the expected one.

For this lab, a usable line has exactly one `route` beginning with a slash and one three-digit `status` from 100 through 599. The order of the fields can change. Other fields, including timestamps and elapsed milliseconds, can be present. Count 500 through 599 as server errors.

In `status=200 ms=503`, the server recorded success after 503 milliseconds. Looking for the digits 503 anywhere would give the wrong answer.

## Try it locally

Use a fresh Terminal window on macOS or Linux with Python 3.8 or later. These commands create a temporary folder, a sample file and a parser. No extra packages are needed.

```bash
cd "$(mktemp -d)"
cat > practice.log <<'LOG'
id=a1 route=/orders status=200 ms=503
id=a2 route=/orders status=bad
id=a3 route=/health status=200
id=a4 route=/orders
id=a5 route=/orders status=503 ms=8
LOG
cat > parser04.py <<'PY'
import re
import sys
from collections import Counter

def parse(line):
    fields = {}
    for word in line.split():
        key, _, value = word.partition("=")
        if key in ("route", "status"):
            if key in fields:
                return None
            fields[key] = value

    route = fields.get("route", "")
    status = fields.get("status", "")
    if not route.startswith("/") or not re.fullmatch(r"[1-5][0-9]{2}", status):
        return None
    return route, int(status)

def report(lines):
    totals, failures = Counter(), Counter()
    rejected = 0
    for number, line in enumerate(lines, 1):
        row = parse(line)
        if row is None:
            print("Rejected line", number)
            rejected += 1
            continue
        route, status = row
        totals[route] += 1
        if status >= 500:
            failures[route] += 1

    for route in sorted(totals):
        print(f"{route} 5xx={failures[route]}/{totals[route]}")
    print(f"valid={sum(totals.values())} rejected={rejected}")

if __name__ == "__main__":
    with open(sys.argv[1], encoding="utf-8") as log:
        report(log)
PY
python3 parser04.py practice.log
```

The loop reads one line at a time. `partition` separates the field name from its value at the first equals sign. The dictionary holds the fields for one request. A duplicate key or unusable value produces `None`. The report records its line number and continues. Each `Counter` keeps separate tallies by route.

Expect rejected lines 2 and 4, three accepted records and one server error in two accepted order requests. The last line proves that processing continued after both damaged records.

## Test the rules

In the same folder, run this small test suite.

```bash
cat > test_parser04.py <<'PY'
import unittest
from parser04 import parse

class ParserTests(unittest.TestCase):
    def test_valid(self):
        self.assertEqual(parse("ms=503 status=200 route=/orders"), ("/orders", 200))
        self.assertEqual(parse("id=a2 route=/orders status=503"), ("/orders", 503))

    def test_malformed(self):
        for line in ["", "status=200", "route=/orders",
                     "route=/orders status=oops", "route=/orders status=600",
                     "route=/orders status=200 status=503"]:
            with self.subTest(line=line):
                self.assertIsNone(parse(line))
PY
python3 -m unittest -v test_parser04
```

Expect two passing test methods covering eight inputs. Try adding a case for a route missing its leading slash.

## When the report suddenly looks better

If an exporter changes a required field name, the parser may reject requests. Check whether the number of accepted requests fell when the failure count dropped. Compare a fixed sample with the original log and independent service counters covering the same period.

After correcting the format, rerun the tests and replay a copy of the same sample. Confirm the previously missing records are counted correctly. Verify application recovery separately with fresh requests.

**Key takeaway:** Every input line should be accounted for. A low failure rate means little if the missing rows could change the conclusion.

## Interview practice

“In a local monitoring exercise, I separated parsing from reporting so I could test malformed lines independently. I exposed rejected records, reconciled totals against the source and checked service recovery with new requests.”
