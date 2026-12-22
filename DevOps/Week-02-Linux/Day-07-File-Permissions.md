# Day 7 · Why an application can see a file name but fail to open it

DevOps · Week 2 · Tuesday, 22 December 2026 · Linux file permissions

Imagine a hotel receptionist who can read a list of room numbers. The list tells them room 204 exists. To collect an envelope from that room, they still need a key to the corridor and permission to open the envelope.

An application reading a configuration file faces a similar sequence of checks. It needs a route through the folders and permission to read the file itself. If one check fails, the customer may see a service error even though the application is running.

## Read the permission marks

Run `ls -ld` on a folder to inspect the folder itself. The first character is usually `d` for a directory or `-` for a regular file. The next nine characters form three groups for the owner, the owning group and everyone else.

| Mark | On a regular file | On a directory |
| --- | --- | --- |
| r | Read the contents | List entry names |
| w | Change the contents | With search permission, create or remove entries, subject to other restrictions |
| x | Execute a program | Look up a known name and traverse the directory |

In a numeric mode, read counts as 4, write as 2 and execute or search as 1. Add the values for each group separately. For example, `400` lets the owner read a file and grants no permissions to the other two groups.

**Least privilege** means giving the application only the access its job needs. A program reading a setting usually has no reason to edit that setting.

## Try it in a temporary directory

Use a normal, unprivileged account on macOS or Linux. Paste the entire block into a terminal. The parentheses keep the directory change and file creation settings inside the exercise.

```bash
(
  [ "$(id -u)" != 0 ] || exit 1
  work=$(mktemp -d) || exit 1
  cd "$work" || exit 1
  umask 077
  echo enabled > sample.conf
  chmod 000 sample.conf
  ls -l sample.conf
  cat sample.conf || echo "Read was blocked"
  chmod u+r sample.conf
  ls -l sample.conf
  cat sample.conf
  test ! -w sample.conf && echo "Write is still blocked"
  rm -f sample.conf
  cd /
  rmdir "$work"
)
```

The example creates a disposable setting and removes all ordinary permission bits. Expect the first read to fail with a permission error. The owner can still change the mode. Adding `u+r` restores only owner read permission. Look for `-r--------`, the word `enabled` and confirmation that writing is blocked.

## When the file already looks right

A common mistake is checking only the final file. Identify the running process, its account and working directory. Inspect each folder on the actual path. Compare the application’s error log with a fresh customer request after correcting the specific missing permission.

A basic health check might continue to succeed because it never opens that configuration. Test the order lookup too.

**Key takeaway.** A useful recovery check proves both that the needed operation works and that unnecessary access stays blocked.

## Interview practice

“In a local Orders API exercise, I traced a failed lookup to a configuration read. I checked the process identity and path, restored the permission required for that operation, then verified the customer response and checked that file writes remained blocked.”
