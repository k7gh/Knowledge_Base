# Day 2 · Did the order fail, or did we stop waiting?

Week 1 · Bash and Python · 15 December 2026

Imagine calling a restaurant. The kitchen says it cannot take your order, someone puts you on hold until you hang up, or the call cannot connect. Each leaves you hungry. Each points to a different first check.

## Read the two numbers separately

**HTTP status** is the reply from the service. **curl exit code** tells the shell how the request went from the caller’s point of view. In this example plain curl has no `--fail` option.

| What happened in the lab | HTTP | curl | What to check first |
| --- | --- | --- | --- |
| The order lookup succeeded | 200 | 0 | Was it fast enough? |
| The API reported inventory unavailable | 503 | 0 | Read the response and inspect the dependency. |
| The deadline passed before any HTTP status arrived | 000 | 28 | Check how long it took to connect and how long the server spent working. |
| The local server was stopped and the connection was refused | 000 | 7 | Check the address, port and whether the app is running. |

`000` is curl’s placeholder when it has no HTTP status to show. Code 7 means the connection failed. Check the error text and local conditions before calling it a refusal. Code 28 means a deadline expired. It can happen during connection setup or later.

## Run a local experiment

Use two Terminal windows on macOS or Linux. In the first, start the Day 1 Orders API from its disposable lab directory with `python3 api.py 2>>access.log`. If you already have it running, keep it running.

<details>
<summary>Starting without the Day 1 files? Run this smaller substitute in the first window instead.</summary>

This creates a temporary folder, prints its location and starts a Python 3 server. It models the status and delay only. Use the printed folder in the second window.

```bash
cd "$(mktemp -d)"
pwd
echo ok > fault.txt
cat > api.py <<'PY'
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path
import time

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        mode = Path("fault.txt").read_text().strip()
        if self.path == "/orders" and mode == "slow":
            time.sleep(2)
        code = 503 if self.path == "/orders" and mode == "down" else 200
        self.send_response(code)
        self.end_headers()

ThreadingHTTPServer(("127.0.0.1", 8080), Handler).serve_forever()
PY
python3 api.py 2>>access.log
```

</details>

In the second window, use `cd` to enter the same lab folder. Paste this Bash function once.

```bash
probe() {
  local result rc
  result=$(curl -sS -o /dev/null --connect-timeout 0.5 \
    --max-time "${2:-1}" \
    -w 'http=%{http_code} connect=%{time_connect}s total=%{time_total}s' \
    "http://127.0.0.1:8080/$1")
  rc=$?
  printf '%s %s curl=%s\n' "$1" "$result" "$rc"
  return "$rc"
}
```

The first argument selects a route. The optional second argument sets the maximum total wait in seconds. The default is one second. The half-second connection limit fits **inside** that total. The function hides the body, displays timings and saves curl’s exit code immediately so printing the results cannot replace it.

Run each line separately. These commands change only the lab’s fault setting.

```bash
echo ok > fault.txt
probe health
probe orders
echo down > fault.txt
probe orders
echo slow > fault.txt
probe orders
probe orders 3
```

Expect two quick successes, a 503, a timeout near one second and a 200 near two seconds. The longer deadline lets you measure the delay. The application still takes two seconds.

## Recover and verify

```bash
echo ok > fault.txt
probe orders
probe orders
tail -5 access.log
```

Look for two 200 responses with curl 0 under the original one-second limit. Stop the lab with Control+C in the first window. Try `probe orders` again to see what a connection failure looks like with no listener on port 8080.

**Key takeaway:** A server can record success after the caller has already given up. Compare the client deadline, elapsed time and server logs before deciding what to fix.

**Interview practice**

“In a local lab, I recorded the HTTP status, curl exit code and elapsed time. That helped me separate an explicit service error from a missed deadline and a connection failure. I verified recovery using the original customer deadline.”
