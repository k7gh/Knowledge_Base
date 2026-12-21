# Day 6 · Who is answering on this port?

DevOps · Week 2 · Monday, 21 December 2026 · Linux operations

Imagine calling a shop after a shift change. The phone number is the same, and someone picks up. How do you know which employee is still on duty? The rota tells you who should be working. Checking who answered tells you what is happening right now.

That distinction matters after a software release. A deployment record can say the new version is ready while an older process continues to answer requests.

## The words behind the commands

- A **process** is a running instance of a program. Several processes can run the same Python file.
- A **PID** is the number the operating system gives a process. It can be reused after the process ends.
- A **PPID** identifies the process’s current parent. In a simple terminal exercise this is usually the shell that started Python.
- A **TCP listener** is a socket waiting for new connections at an address and port. The address `127.0.0.1` keeps this exercise on your computer.
- A **working directory** is where the process starts looking for relative paths such as `fault.txt`. A second terminal can be looking at a different folder.

## Try it with an empty folder

Use two terminals on macOS or Linux with Python 3, curl, lsof and ps. This example uses a separate practice port. Start in the first terminal.

```bash
demo=$(mktemp -d)
cd "$demo" || exit
echo "Shell PID $$"
python3 -m http.server 18080 --bind 127.0.0.1
```

The first two lines create and enter a fresh empty directory. The shell prints its ID and starts a small web server. Leave it running. If the port is occupied, stop this exercise and leave the existing listener alone.

Switch to the second terminal.

```bash
lsof -nP -iTCP:18080 -sTCP:LISTEN
curl -q --noproxy '*' -sS -m 3 -o /dev/null -w '%{http_code}\n' http://127.0.0.1:18080/
```

The first command finds processes waiting for TCP connections on this port. Numeric addresses and ports make the output easier to compare. Expect a Python process with a PID and a line ending in `127.0.0.1:18080 (LISTEN)`. The second command requests the empty directory listing and should print `200`.

Replace 4321 with the Python PID from your own output.

```bash
ps -p 4321 -o pid,ppid,user,comm
lsof -a -p 4321 -d cwd
```

Compare the PPID with the shell ID printed earlier. The second command shows the working directory. Compare that path with the folder you created.

## A common failure

An operator edits a configuration file in a new release folder while the running process still reads the old folder. Check the listener, working directory and application response together. After a controlled restart in the intended folder, repeat those checks and test a customer operation. A different PID by itself cannot prove the correct version is running.

For cleanup, press Control+C in the first terminal. Return to your home directory with `cd`, then run `rmdir "$demo"` there. Repeat the listener check in the second terminal. The practice listener should be gone.

**Key takeaway.** Follow the port to the running process, then verify what that process actually serves.

## Interview practice

“In a local exercise, I used lsof to identify the listener and ps to trace its parent. I checked the working directory and response before deciding what to restart. I verified recovery with a fresh request and a second ownership check.”
