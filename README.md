# MOP Checker

A central web GUI that runs MOP checks on nodes over SSH, collects the command output, shows a status for each check, and saves the results on the central server.

> **Project status**
> - Target server: **RHEL 8.10**, **Python 3.6.8**, **OpenSSH 8.0p1**.
> - Testing was done on **Python 3.13**, with stand-in programs for `ssh`, `ssh-keyscan` and `systemctl`.
> - **Not yet tested on Python 3.6.8, a real SSH server, or real systemd.**
> - The project starts in **demo** mode: it makes no connection to any node, and the results are fake.
> - The included MOPs are examples with fake commands. **There is no real MOP yet.**
> - Before production: company approval, a security review, and a trial on a test node.

## Contents

1. [Project idea](#1-project-idea)
2. [The big picture](#2-the-big-picture)
3. [How the project works](#3-how-the-project-works)
4. [Project components](#4-project-components)
5. [Settings: config.py](#5-settings-configpy)
6. [The nodes file: nodes.conf](#6-the-nodes-file-nodesconf)
7. [MOPs](#7-mops)
8. [GUI pages](#8-gui-pages)
9. [Users and permissions](#9-users-and-permissions)
10. [API](#10-api)
11. [Database and saved files](#11-database-and-saved-files)
12. [Security](#12-security)
13. [Installation](#13-installation)
14. [Moving from demo to real nodes](#14-moving-from-demo-to-real-nodes)
15. [Daily operation and maintenance](#15-daily-operation-and-maintenance)
16. [Troubleshooting](#16-troubleshooting)
17. [Where do I change something?](#17-where-do-i-change-something)
18. [What is not there yet](#18-what-is-not-there-yet)

---

## 1. Project idea

Instead of logging in to each node, running the verification steps by hand, and comparing the results yourself:

1. Each MOP is written once as a **Python script**: the commands, and how to judge the result.
2. In the GUI you press **RUN** and choose the nodes.
3. The central server connects to each node, runs the commands, collects the output, and closes the connection.
4. The script compares the result with what is expected and returns a status.
5. The result and the output are saved on the central server.

**Main principles:**

| Principle | How it is applied |
|---|---|
| Nothing is installed on the nodes | No agent, no cron job, and the application copies no files to them |
| Connections are temporary | One session per node per run, closed afterwards |
| Central storage | Results, output and logs stay on the central server |
| Easy to extend | A new node is a few lines in a file; a new MOP is a Python file |
| No external libraries | Only the Python standard library, plus system programs |

---

## 2. The big picture

```text
  Team browsers
       |
       |  HTTPS (port 9743)
       v
+--------------------------- Central server (RHEL 8) ----------------------------+
|                                                                                |
|  systemd service "mopchecker"   (user: desouky, group: mopchecker)             |
|                                                                                |
|   app.py  (web server + API)                                                   |
|     |-- auth.py        GUI users, sessions, lockout   --> data/users.json      |
|     |-- inventory.py   nodes and node logins          <-- /etc/mop-checker/    |
|     |                                                       nodes.conf         |
|     |-- runner.py      MOP engine                     <-- mops/*.py            |
|     |                                                 <-- allowed_commands.txt |
|     |-- transport.py   SSH or demo                    <-> data/known_hosts     |
|     '-- db.py          results, history, logs         <-> data/mopchecker.db   |
|                                                                                |
|   static/  (index.html, style.css, app.js)  = the GUI                          |
+--------------------------------------+-----------------------------------------+
                                       |
                                       |  SSH (port 22), ssh mode only
                                       v
                      Target nodes (selected nodes only)
```

**Programs required on the server:** `python3`, `ssh`, `ssh-keyscan`, `openssl` and `systemctl`.

**Required on each node:** SSH that accepts password login, `sh`, a `timeout` command that supports the `-k` option, and a user for the checks.

---

## 3. How the project works

### 3.1 When the service starts

`app.py` does these steps in order:

1. Checks that `MODE` is `demo` or `ssh`, and that `LOG_DAYS` is at least 1.
2. Checks that the certificate and the key exist.
3. Checks that there is at least one GUI user.
4. Prepares the database. Any run that was still `RUNNING` when the server stopped **is changed to `ERROR`**, so an interrupted run never looks successful.
5. Reads `nodes.conf`.
6. Loads the MOP files from `mops/`.
7. Deletes old logs, and starts a thread that repeats this cleanup every 6 hours.
8. Opens HTTPS on `HOST` and `PORT` (TLS 1.2 or newer).

If there is a problem in steps 1 to 3, the program stops with a message. If the problem is in `nodes.conf` or in a MOP file, the server **still starts**:
- Problem in `nodes.conf`: the node list is empty, and the reason is shown on the **Nodes** page.
- Problem in a MOP file: that file is not loaded, and the reason is shown on the **MOPs** page.

### 3.2 Login

```text
Browser                                   Server
   |  POST /api/login (user, password)       |
   |---------------------------------------->|  check lockout
   |                                         |  PBKDF2 hash, compare with users.json
   |                                         |  create session in memory
   |  cookie: mop_session                    |
   |<----------------------------------------|
   |  GET /api/state                         |
   |---------------------------------------->|
   |  user, role, CSRF token, MOPs, nodes    |
   |<----------------------------------------|
```

- The cookie holds only a random value. The session data stays in the **server's memory**, so any restart signs everyone out.
- Every `POST` request after login must include a **CSRF token**.
- A session ends on **Logout**, after **10 minutes** without use, or after **8 hours** at most.
- **5 wrong attempts** from the same IP for the same username cause a **5-minute** lock.

### 3.3 The full RUN lifecycle

**First: in the browser**

1. You press **RUN** next to a MOP.
2. A window shows the target nodes, divided by group, with **all of them ticked**.
3. You untick the ones you do not want. There are **Select all** and **Select none** buttons, and the run button shows the count, for example `RUN (3)`.
4. The browser sends only the MOP ID and the names of the selected nodes. **No password is sent.**

This selection is **for this run only**. Next time, all nodes are ticked again.

**Second: validation on the server (`runner.start`)**

The server does not rely on the browser. It checks that:

- The MOP exists.
- Every name in `TARGETS` has a node in the nodes file.
- At least one node is selected, with no duplicates.
- Every selected node is one of the MOP's targets.
- In `ssh` mode: every selected node has a username and a password.
- The same MOP is not already running.

If everything is fine, a run is recorded in the database with status `RUNNING`, a **background thread** starts, and the browser gets a reply immediately. This means the run **continues even if you log out or close the tab**.

**Third: execution, one node after another**

For each selected node:

1. It takes a lock on the node's IP, so **two MOPs never run on the same node at the same time**.
2. It checks again that all the MOP's commands are still in `allowed_commands.txt`.
3. In `demo` mode it takes fake output from `DEMO_OUTPUT`. In `ssh` mode it opens one connection and runs **all** the commands in `COMMANDS`.
4. The connection is closed.
5. It calls the MOP's `check()` function, which judges the output **on the central server**.
6. It saves the node's result: status, message, commands, exit codes and output.

**Fourth: the end**

- It calculates the overall status and the number of nodes that passed.
- It clears the run's temporary dictionary of node passwords.
- It records `run finished` in the logs.

**Fifth: the browser follows the progress**

While any MOP is `Running`, the browser asks the server about every **1.2 seconds**. These requests **do not extend the session**.

### 3.4 Exactly what happens on the node (ssh mode)

The server runs the system's `ssh`, and the command executed on the node is `sh -s`. So the script **is sent through the connection itself (stdin)** and is not copied as a file. This is what it looks like for a MOP with one command:

```sh
command -v timeout >/dev/null 2>&1 || exit 97
echo 'MOPMARK<random> begin 0'
timeout -k 5 30 sh -c '<the command>' </dev/null 2>&1
rc=$?; echo; echo "MOPMARK<random> end 0 $rc"
exit 0
```

| Part | Purpose |
|---|---|
| `command -v timeout` | If `timeout` is missing, exit before running any of the MOP's commands |
| `MOPMARK<random>` | A random marker for each connection, used to separate the output of each command |
| `timeout -k 5 30` | Asks the command to stop after 30 seconds; if it does not stop, kills it 5 seconds later |
| `</dev/null` | The command cannot take input, and cannot read the rest of the script |
| `2>&1` | Error messages are saved with the output |

Commands run with `sh` and without a login shell, so `PATH` may be limited. **Use full paths for non-standard commands.**

**Protection limits:**

| Limit | Value |
|---|---|
| Time to open the connection | `CONNECT_TIMEOUT` = 10 seconds |
| Time for each command on the node | `COMMAND_TIMEOUT` = 30 seconds |
| Time for the whole connection, enforced by the server | `CONNECT_TIMEOUT + number of commands Ã (COMMAND_TIMEOUT + 6) + 15` |
| Maximum output per command | 100,000 bytes |

If the output exceeds the limit or the connection drops, the node's result is `ERROR`. In that case no partial output is saved.

`timeout` is not a complete guarantee: a command that starts separate processes may leave something running. That is why every command must be reviewed and tried first.

### 3.5 The check function and judging the result

`check(node, run)` runs once for each node and returns `(status, message)`.

- `run("key")` **does not execute the command at that moment**. All commands have already run, and the function returns the saved output of that command.
- `run("key")` raises an error if the command timed out (code `124` or `137`), or ended with an exit code that is not allowed.
- The allowed exit code is `0`, unless `EXIT_CODES` lists others.

**Rules that prevent a false OK:**

- Any error inside `check()` gives `ERROR`.
- An unknown status gives `ERROR`.
- `OK` without `check()` reading any output through `run()` gives `ERROR`.

> If `check()` **does not read** a command with `run()`, that command's output and exit code are still saved, but **its failure does not affect the result**. So read every important command inside `check()`.

### 3.6 Statuses

| Status | Meaning |
|---|---|
| **Not Checked** | It has never been run |
| **Running** | It is running now |
| **OK** | All selected nodes passed |
| **Warning** | There is a warning, for example a license that expires soon |
| **Not OK** | The check ran, and the result is not what was expected |
| **Error** | The check itself failed: connection, login, command or script |
| **Outdated** | The old result no longer represents the current situation |

The **overall status** takes the **worst** result among the nodes, in this order:

```text
NOT_OK  (worst)  >  ERROR  >  WARNING  >  OK  (best)
```

### 3.7 The 3/3 counter and the node count

If a group has 10 nodes and you select 3:

| Result | Display |
|---|---|
| All three passed | `OK 3/3` |
| One is Not OK | `Not OK 2/3` |
| One is a Warning | `Warning 2/3` |
| One could not be reached | `Error 2/3` |

- First number: the nodes whose result is **OK only**. A Warning is not counted.
- Second number: the nodes **selected** for the run.
- Next to the group name you see the **total number** in the nodes file: `SDP (10 nodes)`.
- The card also shows `SDP: 3 of 10 nodes` and the node names.

**`OK 3/3` does not mean the whole group is healthy.** It means the selected nodes passed.

The number next to the group is the **current** count. The `3 of 10` of the last run, and in History, is the count **at the time of the run**.

### 3.8 When a result becomes Outdated

Each run saves a **fingerprint** made of:

- The mode (`demo` or `ssh`).
- The content of the MOP file.
- For each selected node: name, IP, group and username.

If any of these changes, or one of the selected nodes is removed or is no longer a target of the MOP, the status becomes **Outdated** and the counter is hidden.

- Changing only the **password** does **not** make a result Outdated.
- Adding a new node to the group does **not** make it Outdated, but the total next to the group goes up.
- Changing only `allowed_commands.txt` does **not** make it Outdated.
- The status does not change just because time passes, or because someone changed something on the node itself. **Check the time of the last run.**

### 3.9 Login failures and protecting the account from lockout

If login fails on a node, **the same username and password are not tried on the remaining nodes in that run**. Those nodes show:

```text
Skipped: this username/password already failed on another node
```

- Nodes with different login details continue normally.
- This protection works **inside one run only**. A new run, or another MOP, will try again. Make sure the password is correct before you retry.
- If all nodes share the same login, one node that is missing the user can cause the nodes after it to be skipped. Remove it from the selection.
- Detecting a login failure depends on the `ssh` error message, and must be confirmed with real SSH.

---

## 4. Project components

```text
mop-checker/
âââ app.py                 web server and API
âââ auth.py                GUI users, sessions, lockout
âââ manage_users.py        command line tool for GUI users
âââ inventory.py           reads nodes.conf
âââ runner.py              MOP engine
âââ transport.py           SSH and demo transport, host keys
âââ db.py                  SQLite database
âââ config.py              settings
âââ askpass.sh             gives the password to ssh
âââ allowed_commands.txt   approved commands
âââ nodes.conf.example     sample nodes file
âââ install.sh             installer
âââ mopchecker.service     systemd unit template
âââ README.md              this file
âââ .gitignore
âââ mops/
â   âââ _template.py
â   âââ sdp_config.py
â   âââ air_config.py
â   âââ license_check.py
â   âââ integration_check.py
âââ static/
    âââ index.html
    âââ style.css
    âââ app.js
```

These appear at run time:

```text
/opt/mop-checker/data/       users.json, mopchecker.db, known_hosts, mop_versions/
/opt/mop-checker/certs/      cert.pem, key.pem
/etc/mop-checker/nodes.conf  nodes and node logins
```

### 4.1 app.py: the server

The entry point of the project. It uses the web server from the Python standard library, and each request gets its own thread.

| Part | Purpose |
|---|---|
| `main()` | Startup steps, running HTTPS, and a clean stop on `SIGTERM` |
| `Server` | Hides errors from dropped or refused connections so they do not fill the logs |
| `Handler.do_GET` | GUI files and read requests |
| `Handler.do_POST` | Login, run, and admin actions |
| `Handler.send` | Sends the reply with the security headers |
| `login` | Verifies the user and creates the session |
| `upload` | Receives a MOP file after checking the admin's password |
| `host_key` | Reads a host key and saves it after approval |

The GUI files that can be downloaded are a **fixed list**: the page, `style.css`, `app.js` and `logo.png`. No other path is turned into a file on the server.

### 4.2 auth.py: login and sessions

| Function | Purpose |
|---|---|
| `make_record` | Creates the salt and hash for a password |
| `load_users` | Reads `data/users.json` |
| `verify` | Checks a password and counts wrong attempts |
| `is_locked` | Checks whether there is a lock |
| `role_of` | Returns the role: `admin` or `user` |
| `create_session` / `get_session` / `end_session` | Session management |
| `active_sessions` | Number of open sessions (the server does not currently use it) |

- Passwords are saved as **PBKDF2-SHA256** with 600,000 iterations and a random salt.
- At most **2** hash operations run at the same time, so login attempts cannot use up the CPU.

### 4.3 manage_users.py: managing users

A terminal tool to add, remove and list GUI users. See [section 9](#9-users-and-permissions).

### 4.4 inventory.py: reading the nodes

| Function | Purpose |
|---|---|
| `path` | Location of the file, from `NODES_FILE` |
| `_read_private` | Checks the file's permissions and owner, then reads it |
| `parse` | Validates the content and separates public data from passwords |
| `load` | Loads the file; if it has a mistake, keeps the old list |
| `snapshot` | Returns nodes and logins from the same load |
| `nodes` | Public data only: `name`, `ip`, `grp`, `username` and `ready` |

Error messages give a **line number or section number** without copying values from the file, so a password cannot appear by mistake.

### 4.5 runner.py: the MOP engine

| Function | Purpose |
|---|---|
| `allowed_commands` | Reads the list of allowed commands |
| `load_mops` | Loads all files in `mops/` |
| `_load_source` | Loads one file and checks its required parts |
| `upload` / `remove` / `_archive` | Uploads and removes MOPs, and keeps old versions |
| `_missing_commands` | Reads `COMMANDS` from an uploaded file before running its code |
| `resolve` | Turns `TARGETS` into a list of nodes |
| `fingerprint` / `_is_outdated` | Decides whether a result has become Outdated |
| `snapshot` | Prepares the MOP data for the GUI |
| `start` | Validates the request and starts the run |
| `_work` | Goes through the nodes and calculates the result |
| `_check_node` | Runs a MOP on one node |

### 4.6 transport.py: the connection

| Part | Purpose |
|---|---|
| `DemoTransport` | Fake output, with no network |
| `SSHTransport` | A real session through `ssh` |
| `build_script` | Builds the script sent to the node |
| `parse_output` | Separates the output and exit code of each command |
| `_run_limited` | Runs a local process with limits on time and output size |
| `scan_host_keys` | Reads public host keys with `ssh-keyscan`, without logging in |
| `trust_host_keys` | Saves the keys in `data/known_hosts` |
| `AuthError` | The login failure error, which triggers the lockout protection |

**`ssh` options used:**

| Option | Reason |
|---|---|
| `-F /dev/null` | Ignore both the user's and the system's SSH configuration files |
| `-T` | No terminal |
| `StrictHostKeyChecking=yes` | Reject any node whose key is not saved or has changed |
| `CheckHostIP=no` | Verify by the address used to connect, with no extra IP check |
| `UserKnownHostsFile` | Use `data/known_hosts` |
| `GlobalKnownHostsFile=/dev/null` | Ignore the system-wide host key file |
| `PreferredAuthentications` | Value taken from `SSH_AUTH_METHOD` |
| `PubkeyAuthentication=no` | No key-
