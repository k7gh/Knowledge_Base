# Day 8 · Let a request finish during shutdown

DevOps · Week 2 · Wednesday, 23 December 2026 · Linux operations

Imagine a café closing for the evening. A customer has already paid and the barista is making their coffee. The manager turns off the open sign and lets the barista hand over the drink. If the manager cuts the power halfway through, the customer is left wondering whether to order again.

A software release creates a similar decision. A replacement process may be ready while the old one is still answering customers.

## What the words mean

- A **signal** is a notification the operating system delivers to a process.
- **SIGTERM** asks a process to terminate. An application can handle it and arrange an orderly exit. Without a handler, its default action is termination.
- **In flight** means the server has begun processing a request and the exchange is still underway.
- **Draining** means winding down new work and allowing existing work to finish.
- A **grace period** is the time allowed for shutdown. A supervisor may force an exit with **SIGKILL** when that time runs out. The application cannot catch that signal to run cleanup code.

## Try a small local example

Use a terminal on macOS or Linux with Python 3. This example starts a short-lived child process to represent a worker handling one order lookup. It opens no network port and writes no files.

```bash
python3 - <<'PY'
import subprocess, sys
worker = """
import signal, time
closing = False
def stop(number, frame):
    global closing
    closing = True
signal.signal(signal.SIGTERM, stop)
print('Lookup started', flush=True)
time.sleep(2)
print('Lookup finished')
print('Shutdown requested:', closing)
"""
with subprocess.Popen([sys.executable, "-c", worker],
                      stdout=subprocess.PIPE, text=True) as child:
    first = child.stdout.readline().strip()
    print(first, flush=True)
    if first == "Lookup started":
        child.terminate()
    output, _ = child.communicate()
    print(output, end="")
    print("Exit code:", child.returncode)
PY
```

The parent waits for a message from its own worker before sending the signal. That avoids guessing when the handler is ready. The handler sets a flag. The worker finishes the two-second lookup and reports that it received the shutdown request.

Expect “Lookup started”, then “Lookup finished”, “Shutdown requested: True” and exit code 0. The example demonstrates signal handling. A real network test also needs evidence from the client.

## A common failure

The supervisor may allow less time than the application needs. A server log can show that a request started and shutdown began, yet the customer may receive an empty reply. If curl prints 000, it received no HTTP status in that exchange.

To verify recovery, replay a slow lookup during shutdown. Match the client’s response and expected body to the server’s completion record. Confirm the old process exited, then try a fresh lookup against the replacement. Choose a deadline using measured request times, routing delays and cleanup time.

**Key takeaway.** A clean shutdown protects work already accepted. A healthy replacement alone cannot tell you what happened to the last request on the old process.

## Interview practice

“In a local exercise, I sent SIGTERM only after confirming that a slow lookup had started. I compared the client response, completion log and process exit status, then repeated the test with a different shutdown deadline.”
