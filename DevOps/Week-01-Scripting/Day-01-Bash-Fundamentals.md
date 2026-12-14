# Day 1 · The shop is open, but can I get my order?

DevOps foundations · 14 December 2026 · Bash and application monitoring

Imagine calling a restaurant. Someone answers the phone, but the kitchen has run out of ingredients. The phone works. Your order still fails.

**Check what the customer needs to do.** A second check can tell you whether the application is answering at all.

| Ask the application | What the answer tells you |
| --- | --- |
| `/health` — “Are you there?” | The application can answer a simple request. |
| `/orders` — “Can you find my order?” | The order lookup works for this request, or something prevented it. |

An **API** is a way for programs to ask each other for information. Each path, such as `/orders`, is an **endpoint**. The app in this exercise pretends to check inventory. No real orders or cloud accounts are involved.

## The tools in everyday language

- **Terminal** is the window where you type instructions on your Mac.
- A **shell** reads those instructions. Bash and Zsh are two shells. You can run a Bash script from Zsh.
- A **script** is a saved list of instructions. A monitoring script repeats the same check so you can catch problems without checking by hand.
- **curl** asks the application for a response.
- A **log** is a record of what happened. Use it to compare what the application saw with what the customer saw.

## A few commands to recognize

| Command | What it tells you |
| --- | --- |
| `whoami` | Which account am I using? |
| `pwd` | Which folder am I in? |
| `ls -la` | What files are here, including hidden ones, and who can use them? |
| `echo "$SHELL"` | Which shell is set as my login shell? |
| `bash --version` | Which version of Bash is available? |
| `uname -a` | What system and kernel am I running? |
| `python3 --version` and `curl --version` | Can I run the programs used in this lab? |

## Try it in five minutes

Use the extracted Day 1 DevOps starter folder containing `api.py`, `fault.txt` and `check.sh`. You need Python 3, Bash and curl. If the folder is elsewhere, change the path in both windows.

### 1. Open the shop

In the first Terminal window, run these commands one line at a time.

```bash
cd ~/Downloads/DevOps
pwd
ls
echo ok > fault.txt
python3 api.py 2>>access.log
```

`cd` takes you into the folder. `pwd` shows where you are. `ls` lists the files. Confirm the starter files are there before continuing. The last two lines set the app to normal and start it. The app writes its messages to `access.log`. Leave this window running. A quiet window is normal.

### 2. Make two calls

In a second Terminal window, run the following.

```bash
cd ~/Downloads/DevOps
curl -i http://127.0.0.1:8080/health
curl -i http://127.0.0.1:8080/orders
```

`127.0.0.1` means your own computer. `8080` is the numbered door the app listens at. The `-i` option lets you see the response status. Look for **200 OK** twice, first with `alive` and then with `order 1042 confirmed`.

### 3. Make the kitchen unavailable

Before running this, predict which call will fail. Stay in the second window.

```bash
echo down > fault.txt
curl -i http://127.0.0.1:8080/health
curl -i http://127.0.0.1:8080/orders
echo $?
bash check.sh orders
echo $?
tail -5 access.log
```

The first command saves the word `down` in the lab’s `fault.txt`. The `>` symbol replaces the file contents, so check that you are in the lab folder first. The app reads that file on each request. The last command prints the five most recent log lines.

| Observation | Explanation |
| --- | --- |
| Health returns 200 | Someone answered the phone. |
| Orders returns 503 and `inventory unavailable` | The kitchen cannot fulfill the order. |
| First `echo $?` prints 0 | Plain curl received a complete reply, even though it was bad news. |
| Second `echo $?` prints 1 | The Bash script checked the reply and flagged the failed order lookup. |

**Two numbers answer two different questions.** The HTTP status is the application's reply. The exit code is the result a command gives the shell. Run `echo $?` immediately after the command you want to check. Another command changes the result.

The supplied script uses 0 for HTTP 200, 1 for an unexpected HTTP response and 2 when curl itself fails, such as a timeout. These are choices made by this particular script.

### 4. Restore the shop and prove it works

```bash
echo ok > fault.txt
bash check.sh orders
echo $?
```

Look for `HTTP=200 curl=0` and a final `0`. Return to the first window and press **Control + C** to stop the app.

## Explain it in an interview

“In a local lab, I simulated a situation where the app answered a health check but customers couldn't retrieve orders. I compared the two endpoints, found a 503 on the order lookup and checked the logs. After restoring the simulated inventory service, I repeated the order lookup to verify recovery.”

**Practice question** If you could see only one result to decide whether customers can look up an order, which would you choose? Explain what that result proves and what it leaves unknown.
