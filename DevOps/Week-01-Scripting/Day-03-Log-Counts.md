# Day 3 · Counting failures by route with awk

DevOps · Week 1 · 16 December 2026

A restaurant records every phone call. Some people ask about opening hours. Others try to place an order. If you want to measure how often orders fail, divide failed orders by **all order attempts**. Mixing in calls about opening hours makes the ordering problem look smaller.

## Read one line before counting anything

```text
id=a1 route=/orders status=200 ms=503
```

- A **log** is a record of events. Here each line describes one request.
- A **route** is the part of the application someone called, such as `/orders`.
- **Status** is the HTTP result the server recorded. Today we count server errors, codes 500 through 599, also called **5xx**.
- **ms** is elapsed time in milliseconds. This request succeeded and took 503 milliseconds.

A search for the digits `503` would flag that successful request and miss a 500 error. Look at the field name as well as the value.

## Try it on macOS or Linux

Run the following in a fresh temporary directory. The first block creates six fictional entries. Read them and tally each route by hand before running the script.

```bash
cd "$(mktemp -d)"
cat > practice.log <<'EOF'
id=a1 route=/orders status=200 ms=503
id=a2 route=/health status=200 ms=1
id=a3 route=/orders status=503 ms=8
id=a4 route=/missing status=404 ms=2
id=a5 route=/orders status=200 ms=7
id=a6 route=/orders status=500 ms=9
EOF
cat -n practice.log
```

The command `awk` reads one line at a time. By default it splits each line into pieces separated by whitespace. The program below finds the route and status by name, so it also works when a timestamp appears before them.

```bash
cat > counts.awk <<'AWK'
{
  route = code = ""
  for (i = 1; i <= NF; i++) {
    if ($i ~ /^route=\//) route = substr($i, 7)
    if ($i ~ /^status=[1-5][0-9][0-9]$/) code = substr($i, 8)
  }
  if (route == "" || code == "") { skipped++; next }
  total[route]++
  if (code >= 500) errors[route]++
}
END {
  for (r in total)
    printf "%s %d/%d %.1f%%\n", r, errors[r], total[r], 100*errors[r]/total[r]
  print "skipped", skipped+0
}
AWK
awk -f counts.awk practice.log | sort
```

The file `counts.awk` holds the instructions. The `-f` option loads them. The pipe sends the report to `sort` so rows appear in a consistent order.

- `NF` counts the fields on the current line. `$i` reads the field at position `i`.
- `substr` removes the label. For example, the eighth character of `status=500` starts the number.
- `total[route]++` adds one to that route’s tally. A separate tally tracks server errors.
- `END` prints the results once the file has been read. The script counts lines missing a route or valid status as skipped.

## Check the result

| Route | Server errors / requests | Rate |
| --- | --- | --- |
| `/health` | 0 / 1 | 0% |
| `/missing` | 0 / 1 | 0% |
| `/orders` | 2 / 4 | 50% |

Expect zero skipped lines. The 404 is a failed lookup in a different category. It falls outside the 5xx measure.

Confirm the order tally with `grep 'route=/orders ' practice.log`. Read each status yourself. Look for discrepancies even when two methods give the same total.

## Verify recovery

After fixing a simulated fault, check a fresh sample of the affected route. Keep the incident records separate. Try this small example of a recovery window.

```bash
printf '%s\n' 'route=/orders status=200' 'route=/orders status=200' |
  awk -f counts.awk
```

Expect `/orders 0/2 0.0%` and `skipped 0`. Those two attempts succeeded. Longer monitoring is needed to rule out recurring failures.

**Key takeaway:** Count the right field, use the same route and time window for both counts, and state what the measurement covers. A client may time out even when the server later logs a 200.

## Interview practice

“In a local exercise, I isolated the incident window and grouped requests by route. I counted server errors, checked the raw records by hand and measured recovery on a fresh sample. I kept client timeouts separate because server logs alone can miss them.”
