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

**Operations guide (start here)**

| Part | Use it to |
|---|---|
| [A. Run steps](#a-run-steps) | Install, run, use, go live with real nodes, or try it locally |
| [B. Change guide](#b-change-guide) | Change anything: port, nodes, MOPs, users, settings, certificate, upgrade, uninstall |
| [C. Command reference](#c-command-reference) | Find a command |

**Full reference**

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
13. [What the installer does](#13-what-the-installer-does)
14. [Troubleshooting](#14-troubleshooting)
15. [What is not there yet](#15-what-is-not-there-yet)

---

# Operations guide

## A. Run steps

**How to read the commands**

- Run them **on the central server**, from an account that has `sudo`, unless a step says *on your computer* or *on the node*.
- Replace anything in `<...>` with your own value, without the `<` and `>`.
- `/opt/mop-checker` is closed to other accounts on purpose, so the commands use full paths. You do not need to `cd` into it.
- The commands assume the service user is `desouky`. If you installed with another `RUN_USER`, use that name.
- The editor is `vi`. See [C.10](#c10-vi-basics) if you need the keys.

### A.1 First installation (demo mode)

Demo mode makes **no connection to any node**. Finish this part before you think about real nodes.

**Step 1. Check the server**

```bash
cat /etc/os-release
python3 --version                  # expected: Python 3.6.8
ssh -V
command -v ssh ssh-keyscan openssl systemctl
sudo ss -ltnp | grep ':9743'       # no output = the port is free
id desouky
```

If the user does not exist:

```bash
sudo useradd -m desouky && sudo passwd desouky
```

**Step 2. Copy the package to the server** (*on your computer*, or use your approved file transfer tool)

```bash
scp <package>.zip <your-user>@<server-ip>:~/
```

**Step 3. Extract it into a new folder**

```bash
mkdir ~/mop-new && cd ~/mop-new
unzip ~/<package>.zip
cd mop-checker
```

If `unzip` is not installed, use `python3 -m zipfile -e ~/<package>.zip .` instead of the `unzip` line.

**Step 4. Install**

```bash
sudo sh install.sh <server-ip-or-dns-name>
```

Use the IP or name that the team will type in the browser. It goes into the certificate. At the end you should see `Installed in /opt/mop-checker`. What the installer does is explained in [section 13](#13-what-the-installer-does).

Only if you need them:

```bash
sudo RUN_USER=<name> sh install.sh <server-ip-or-dns-name>          # another service user
sudo PYTHON=<path-to-python3> sh install.sh <server-ip-or-dns-name> # another Python (not under /home)
```

**Step 5. Edit the settings**

```bash
sudo cp -p /opt/mop-checker/config.py /root/config.py.bak
sudo vi /opt/mop-checker/config.py
```

Change these two lines so the team can connect, and keep `MODE = "demo"`:

```python
HOST = "0.0.0.0"
SERVER_NAMES = ["<server-ip-or-dns-name>", "127.0.0.1", "localhost"]
```

Check the file **before** starting the service. A typing mistake shows here as an error:

```bash
sudo -u desouky python3 -B -c 'import sys; sys.path.insert(0, "/opt/mop-checker"); import config; print("config OK:", config.MODE, config.HOST, config.PORT, config.SERVER_NAMES)'
```

**Step 6. Check the nodes file**

For the first demo, **keep the sample nodes as they are**. The demo MOPs look for the groups `SDP` and `AIR` and the nodes `SDP-01` and `AIR-01`. Real passwords are not needed in demo mode. Check that the file loads (this never prints passwords):

```bash
sudo -u desouky python3 -B -c 'import sys; sys.path.insert(0, "/opt/mop-checker"); import inventory; print(inventory.load() or "nodes file OK"); [print(n["grp"], n["name"], n["ip"], n["username"], "login set" if n["ready"] else "login NOT set") for n in inventory.nodes()]'
```

Expected: `nodes file OK`, then one line per node. `login NOT set` is normal for the sample file.

**Step 7. Create the admin account**

```bash
sudo -u desouky python3 -B /opt/mop-checker/manage_users.py add desouky --admin
```

Type a password of at least 12 characters, twice. Nothing appears while you type.

**Step 8. Start the service, now and at every boot**

```bash
sudo systemctl enable mopchecker
sudo systemctl restart mopchecker
sudo systemctl status mopchecker           # expected: active (running)
sudo systemctl is-enabled mopchecker       # expected: enabled
sudo journalctl -u mopchecker -n 20
```

The log should contain `MOP Checker (demo mode) listening on`. If the service is not running, see [section 14](#14-troubleshooting).

**Step 9. Health check from the server itself**

```bash
sudo curl --noproxy '*' --cacert /opt/mop-checker/certs/cert.pem -s -o /dev/null -w '%{http_code}\n' https://127.0.0.1:9743/
```

Expected: `200`. This works with the self-signed certificate, with `127.0.0.1` kept in `SERVER_NAMES`, and with `HOST` set to `"0.0.0.0"` or `"127.0.0.1"`. With a company certificate, use your server name in the URL and your company CA file after `--cacert`.

**Step 10. Open the firewall for the team network only**

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<team-subnet>" port port="9743" protocol="tcp" accept'
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

If the team's interface is in another zone, add `--zone=<zone>` to the add and list commands. Make sure no wider rule already opens the port.

**Step 11. First test in the browser**

1. Open `https://<server-ip-or-dns-name>:9743`.
2. A certificate warning is expected with a self-signed certificate. Compare the fingerprint first ([C.7](#c7-certificate)).
3. Sign in with the admin account.
4. Press **RUN** on each demo MOP, with all nodes ticked.

| Demo MOP | Expected status |
|---|---|
| SDP Configuration Check | `OK 2/2` |
| AIR Configuration Check | `Not OK 1/2` |
| SDP - AIR Integration | `Error 0/1` (this is on purpose) |
| License Validation | `Warning 1/2` until 2026-12-10, then `Not OK 1/2` |

5. Open **Details**, **Nodes**, **History** and **Logs**.
6. Create the team accounts ([B.7](#b7-gui-users)).

### A.2 Daily use in the GUI

1. Open the site and sign in with **your own** account.
2. On the **MOPs** page, find the MOP (use the search box).
3. Press **RUN**, untick the nodes you do not want, and press **RUN (n)**.
4. Wait while the status is **Running**.
5. Read the status and the counter, then open **Details** to see the output of each node.
6. For older runs, open **History**.
7. Press **Logout** when you finish.

### A.3 Going live with real nodes (ssh mode)

**Do not start before all of these are true:**

- [ ] Company approval and a security review.
- [ ] Demo mode works on the central server.
- [ ] A real MOP is written and reviewed.
- [ ] A node user with the least permissions needed, created by the node administrator.
- [ ] A test node.

**Step 1. Try every command by hand** (*on the test node*, signed in as the node user)

```bash
command -v timeout
timeout -k 5 30 sh 2>&1 <<'END'
<command>
END
echo "exit=$?"
```

Type the command on its own line between `<<'END'` and `END`, so its quotes need no changes, and run `echo` right after it. This is close to the way the tool runs it. Confirm that the command is read-only, finishes quickly, and prints no secrets. Write down the exit code and keep a copy of the normal output.

**Step 2. Add the test node** to the nodes file with its real login ([B.4](#b4-nodes)).

**Step 3. Allow the real commands** ([B.6](#b6-allowed-commands)) and **upload the real MOP** ([B.5](#b5-mops)).

**Step 4. Remove the demo content:** press **Remove** on each demo MOP, then delete the three `demo` lines from `allowed_commands.txt`.

**Step 5. Switch to ssh mode**

```bash
sudo cp -p /opt/mop-checker/config.py /root/config.py.bak
sudo vi /opt/mop-checker/config.py         # MODE = "ssh"
sudo systemctl restart mopchecker
sudo journalctl -u mopchecker -n 20        # expected: (ssh mode)
```

The top bar in the GUI now shows **LIVE (SSH)**.

**Step 6.** If you edited the nodes file after the restart, press **Reload Nodes**.

**Step 7. Verify the host key.** This is required before the first connection.

1. *On the node*, over a connection you already trust:

```bash
hostname; for f in /etc/ssh/ssh_host_*_key.pub; do ssh-keygen -lf "$f"; done
```

2. In the GUI, open **Nodes** and press **Host Key** next to the node.
3. Compare **every** fingerprint shown, because **Trust** saves all of them.
4. If they **match**, press **Trust**. If they do not, **do not accept**, and ask the node administrator.

A scan is valid for **5 minutes**, and the saved keys are exactly the ones that were shown.

**Step 8. (Optional) Test the SSH login by hand** from the central server, after the key is trusted:

```bash
sudo -u desouky ssh -F /dev/null -T -p 22 -o StrictHostKeyChecking=yes -o CheckHostIP=no -o UserKnownHostsFile=/opt/mop-checker/data/known_hosts -o GlobalKnownHostsFile=/dev/null -o PubkeyAuthentication=no -o PreferredAuthentications=password -o NumberOfPasswordPrompts=1 -o ConnectTimeout=10 -l <node-user> <node-oam-ip> hostname
```

`ssh` asks for the password, and you type it. It should print the node's hostname and close. If your settings differ, use your `SSH_PORT` and `SSH_AUTH_METHOD`. A wrong password counts towards the node's account lockout.

**Step 9. RUN on the test node only.** Review **Details**, and check *on the node* that nothing unexpected happened.

**Step 10.** Add the other nodes step by step. Verify the host key of each new IP.

**To go back to demo mode:** set `MODE = "demo"` and restart. A MOP without `DEMO_OUTPUT` shows `Error` in demo mode.

#### The OAM IP case

The OAM IP may connect you to SC-1 or SC-2, depending on which one is active.

1. Compare the keys on both. **Do not perform a switchover just for this test.**
2. If they are **the same**, the normal verification is enough.
3. If they are **different**: verify the current one. When the other one becomes active in normal operation, press **Host Key** again, compare with that controller's fingerprints, tick **Keep the keys already trusted**, and then press **Trust**.

If you do not tick Keep, the old keys for that IP **are replaced**.

### A.4 Local trial without installing

Use this to try a code change or a new MOP. Work in a **separate extracted copy**, not in `/opt/mop-checker`. The port must be free, so use a computer or server where the service is not running, or change `PORT` in the copy. From inside the copy:

```bash
mkdir -p certs
openssl req -x509 -newkey rsa:2048 -nodes -days 30 -subj "/CN=localhost" \
  -keyout certs/key.pem -out certs/cert.pem
cp nodes.conf.example ../nodes-test.conf
chmod 600 ../nodes-test.conf
```

In the copy's `config.py`, set `NODES_FILE` to the full path of `nodes-test.conf`, and keep `MODE = "demo"`. Then:

```bash
python3 -B manage_users.py add tester --admin
python3 -B app.py
```

Open `https://127.0.0.1:9743`, and press **Ctrl+C** to stop. The browser will warn about the certificate. When you finish, delete the whole trial copy and `nodes-test.conf`.

---

## B. Change guide

### B.1 Two places to edit

| What | Edit it | Why |
|---|---|---|
| `config.py`, `allowed_commands.txt` | **On the server**, in `/opt/mop-checker/` | An upgrade keeps these server files |
| Your MOPs | **GUI upload** (or on the server) | An upgrade keeps them. `_template.py` is the exception |
| `nodes.conf` | **On the server**, in `/etc/mop-checker/` | An upgrade keeps it |
| GUI users | `manage_users.py` on the server | Kept in `data/` |
| Code (`*.py` other than the above), `static/`, `askpass.sh`, the service file, this README | **In your project copy**, then deploy with `install.sh` | An upgrade **overwrites** direct edits on the server |

Editing `config.py` or `allowed_commands.txt` in your project copy does **not** change an installed server.

**Quick index**

| I want to | Go to | After the change |
|---|---|---|
| Change the port | [B.2](#b2-change-the-port) | Restart, update the firewall |
| Change the server IP or name, or allow team access | [B.3](#b3-team-access-server-ip-or-dns-name) | Restart |
| Add, edit or remove nodes and passwords | [B.4](#b4-nodes) | Reload Nodes |
| Add, update, remove or restore a MOP | [B.5](#b5-mops) | See the steps |
| Allow or block a command | [B.6](#b6-allowed-commands) | See the steps |
| Manage GUI users | [B.7](#b7-gui-users) | Nothing |
| Change timeouts, log days, SSH settings or mode | [B.8](#b8-other-settings-in-configpy) | Restart |
| Change the logo, colors or tool name | [B.9](#b9-logo-colors-and-name) | Refresh the browser |
| Change values inside the code | [B.10](#b10-code-changes) | Deploy and restart |
| Renew or replace the certificate | [B.11](#b11-certificate) | Restart |
| Change the service user or Python | [B.12](#b12-service-user-or-python-path) | Reinstall and restart |
| Install a new version | [B.13](#b13-upgrade-to-a-new-version) | Restart |
| Remove the tool | [B.14](#b14-uninstall) | — |

**Before any restart:** a restart signs out all users, and a run in progress is interrupted and recorded as `ERROR`. Check that nothing is running.

**Safe way to edit `config.py`**

```bash
sudo cp -p /opt/mop-checker/config.py /root/config.py.bak      # 1. keep a copy
sudo vi /opt/mop-checker/config.py                             # 2. edit
sudo -u desouky python3 -B -c 'import sys; sys.path.insert(0, "/opt/mop-checker"); import config; print("config OK:", config.MODE, config.HOST, config.PORT, config.SERVER_NAMES)'   # 3. check
sudo systemctl restart mopchecker                              # 4. apply
sudo systemctl status mopchecker                               # 5. confirm
```

To go back:

```bash
sudo cp -p /root/config.py.bak /opt/mop-checker/config.py
sudo systemctl restart mopchecker
```

The check in step 3 finds typing mistakes. It does not prove that every value is correct.

### B.2 Change the port

1. Choose a high port and check that it is free (no output means free):

```bash
sudo ss -ltnp | grep ':<new-port>'
```

2. Set `PORT = <new-port>` using the safe edit steps in B.1.
3. Move the firewall rule:

```bash
sudo firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="<team-subnet>" port port="9743" protocol="tcp" accept'
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<team-subnet>" port port="<new-port>" protocol="tcp" accept'
sudo firewall-cmd --reload
```

In the first command, use the **old** port. Use the same `--zone` as before, if you used one.

4. Tell the team the new address: `https://<server-ip-or-dns-name>:<new-port>`. Use the new port in the health check too.

### B.3 Team access, server IP or DNS name

In `config.py`:

| Setting | Meaning |
|---|---|
| `HOST = "127.0.0.1"` | Only the server itself can open the site |
| `HOST = "0.0.0.0"` | Other computers can connect (the firewall still applies) |
| `SERVER_NAMES` | Every address or name that users type in the browser |

Apply with the safe edit steps. If the server's **IP or name changed**, also renew the certificate with the new name ([B.11](#b11-certificate)).

### B.4 Nodes

Open the file:

```bash
sudo vi -n /etc/mop-checker/nodes.conf
```

`-n` tells vi not to create a swap file, so no extra copy of the passwords is written for recovery. After editing:

```bash
sudo ls -la /etc/mop-checker/                              # no leftover copies of the file
sudo stat -c '%U %a %n' /etc/mop-checker/nodes.conf        # expected: desouky 600
```

Check it with the command in [C.4](#c4-check-files-permissions-and-disk), then press **Reload Nodes** in the GUI. If there is a mistake, the old list stays in use.

**Add a node to an existing group**

```ini
[node:SDP-03]
group = SDP
ip = <node-oam-ip>
```

It is automatically included in every MOP that targets that group. In ssh mode, verify the host key of the new IP ([A.3](#a3-going-live-with-real-nodes-ssh-mode), step 7).

**Add a new group**

```ini
[group:SAPC]
username = <node-user>
password = <node-password>

[node:SAPC-01]
group = SAPC
ip = <node-oam-ip>
```

Then put `SAPC` in the `TARGETS` of the MOPs that should use it.

**Other changes**

| Change | Steps |
|---|---|
| Different login for one node | Add `username` and/or `password` inside its `[node:...]` section |
| Change a password | Change it on the node first (by your normal process), edit the file, Reload Nodes, then RUN on **one** node before the rest, to avoid locking the account |
| Change the username | Edit the file and Reload Nodes. Old results become Outdated |
| Change an IP | Edit, Reload Nodes, then verify the host key for the new IP |
| Remove a node | Delete its section (or put `#` before all its lines) and Reload Nodes. If a MOP names that node in `TARGETS`, its RUN button is disabled until you fix `TARGETS` |
| Skip a node once | Untick it in the RUN window. No file change |

**Remove a trusted host key** that is no longer needed (use `'[<ip>]:<port>'` if the SSH port is not 22):

```bash
sudo -u desouky ssh-keygen -R <node-ip> -f /opt/mop-checker/data/known_hosts
sudo rm -f /opt/mop-checker/data/known_hosts.old
```

The format of the file is explained in [section 6](#6-the-nodes-file-nodesconf).

### B.5 MOPs

**Add**

1. Copy `mops/_template.py` to a new file name, and edit it ([section 7](#7-mops)).
2. Check the syntax **without running the code** (run this where the file is):

```bash
python3 -B -c 'import ast, sys; ast.parse(open(sys.argv[1], encoding="utf-8").read()); print("syntax OK")' <my_mop>.py
```

If you run it with Python 3.6.8 on the server, it also catches syntax that is too new. It does not catch every 3.6 difference.

3. Read the whole file. It will run on the server.
4. Add its commands to `allowed_commands.txt` ([B.6](#b6-allowed-commands)).
5. In the GUI: **Upload MOP**, choose the file, enter your GUI password, **Upload**.

**Update** (including `TARGETS`, expected values, or `WARN_DAYS` in the license example): edit your copy of the file, then upload it with the **same file name** and tick **Replace existing**.

**Remove:** press **Remove** on the MOP card. A copy is kept.

**Edit directly on the server** (when you cannot upload):

```bash
sudo vi /opt/mop-checker/mops/<name>.py
```

Then press **Reload MOPs**.

**Copy a file into the server by hand:**

```bash
sudo install -o desouky -g mopchecker -m 600 <my_mop>.py /opt/mop-checker/mops/<my_mop>.py
```

Then press **Reload MOPs**.

**Restore an old version**

```bash
sudo ls -lt /opt/mop-checker/data/mop_versions/
sudo less /opt/mop-checker/data/mop_versions/<name>-<number>.py
sudo install -o desouky -g mopchecker -m 600 /opt/mop-checker/data/mop_versions/<name>-<number>.py /opt/mop-checker/mops/<name>.py
```

Then press **Reload MOPs**. This command **overwrites** the current file without keeping a copy of it, so copy the current file first if you may need it.

### B.6 Allowed commands

1. Review the command: read-only, light on the node, no secrets in its output.
2. Edit the file **on the server**:

```bash
sudo cp -p /opt/mop-checker/allowed_commands.txt /root/allowed_commands.txt.bak
sudo vi /opt/mop-checker/allowed_commands.txt
sudo grep -v '^#' /opt/mop-checker/allowed_commands.txt      # show the active commands
```

3. Write one command per line, exactly as it appears in `COMMANDS`.
4. No restart is needed. If a MOP file failed to load because the command was missing, press **Reload MOPs**.

**To block a command,** delete its line. New executions that use it are refused immediately. It does not stop a command that is already running on a node.

### B.7 GUI users

```bash
# add a team member (view and run)
sudo -u desouky python3 -B /opt/mop-checker/manage_users.py add <name>

# add an admin
sudo -u desouky python3 -B /opt/mop-checker/manage_users.py add <name> --admin

# list users and roles
sudo -u desouky python3 -B /opt/mop-checker/manage_users.py list

# remove a user
sudo -u desouky python3 -B /opt/mop-checker/manage_users.py remove <name>
```

| Task | How |
|---|---|
| Change a password | Run `add` with the same name. **For an admin, include `--admin` again** |
| Change a role | Run `add` with the same name, with or without `--admin`. It asks for a password again |
| Sign everyone out now | `sudo systemctl restart mopchecker` |

Rules are in [section 9](#9-users-and-permissions). No restart is needed after adding or removing a user.

### B.8 Other settings in config.py

Use the safe edit steps in [B.1](#b1-two-places-to-edit). All settings and defaults are in [section 5](#5-settings-configpy).

| Need | Setting |
|---|---|
| Switch between demo and real nodes | `MODE` (read [A.3](#a3-going-live-with-real-nodes-ssh-mode) first) |
| A command needs more time | `COMMAND_TIMEOUT` (review the command first) |
| Slow connections | `CONNECT_TIMEOUT` |
| SSH is on another port | `SSH_PORT`, then verify the host keys again |
| Nodes need another password method | `SSH_AUTH_METHOD` |
| Keep logs for more or fewer days | `LOG_DAYS` (affects logs only, not runs or output) |
| Move the nodes file | `NODES_FILE` (keep mode `600`, owned by the service user, in a folder that user can read; not under `/home`) |
| Use other certificate files | `CERT_FILE`, `KEY_FILE` |

### B.9 Logo, colors and name

| Change | File | What to edit |
|---|---|---|
| Logo | `static/logo.png` | Add your PNG file, if you are allowed to use it |
| Colors | `static/style.css` | The values in `:root` at the top: `--bg`, `--panel`, `--line`, `--green`, `--text`, `--muted`, `--warn`, `--bad`, `--error`, `--run`. Some green shades are also written directly further down; search for `#22e57a` |
| Tool name | `static/index.html` | The text `MOP Checker` in `<title>` and in the top bar |
| Page text | `static/index.html`, `static/app.js` | — |

Make the change in your **project copy**, so the next upgrade keeps it. Then deploy ([B.13](#b13-upgrade-to-a-new-version)). To add only the logo on a running server:

```bash
sudo install -o root -g mopchecker -m 640 logo.png /opt/mop-checker/static/logo.png
```

Changes in `static/` need no restart; refresh the browser.

### B.10 Code changes

| Need | File → name |
|---|---|
| Session idle time and maximum length | `auth.py` → `IDLE_TIMEOUT`, `MAX_LIFETIME` |
| Lockout attempts and duration | `auth.py` → `MAX_FAILURES`, `LOCK_SECONDS` (the messages that mention 5 minutes are fixed text in `app.py`) |
| Minimum password length | `manage_users.py` → `MIN_LENGTH` |
| Output limit per command | `transport.py` → `MAX_OUTPUT` |
| Maximum upload size | `app.py` → `MAX_SCRIPT` (the 50 KB check and text also exist in `static/app.js` and `app.py`; a much larger value also needs `MAX_UPLOAD_BODY`) |
| How the connection works | `transport.py` |
| How results are calculated | `runner.py` |
| Database columns | `db.py` (an existing database also needs a migration in `init()`) |

Steps:

1. Edit your **project copy**.
2. Check the syntax (from inside the project folder):

```bash
python3 -B -c 'import ast, pathlib; [ast.parse(p.read_text(encoding="utf-8"), str(p)) for p in pathlib.Path(".").rglob("*.py")]; print("Python syntax OK")'
sh -n install.sh && sh -n askpass.sh && echo "shell syntax OK"
```

3. Try it with a local trial ([A.4](#a4-local-trial-without-installing)).
4. Deploy with [B.13](#b13-upgrade-to-a-new-version).

### B.11 Certificate

**Check the expiry** (the tool does not warn you):

```bash
sudo openssl x509 -in /opt/mop-checker/certs/cert.pem -noout -subject -enddate
sudo openssl x509 -in /opt/mop-checker/certs/cert.pem -noout -checkend 2592000   # will it expire within 30 days?
```

**Renew the self-signed certificate** (also used when the server IP or name changes). From the extracted folder of your **current** version:

```bash
sudo mv /opt/mop-checker/certs/cert.pem /opt/mop-checker/certs/cert.pem.old
sudo mv /opt/mop-checker/certs/key.pem /opt/mop-checker/certs/key.pem.old
sudo sh install.sh <server-ip-or-dns-name>
sudo systemctl restart mopchecker
```

This repeats all the installation steps. After you confirm the new certificate works, delete the two `.old` files.

**Install a company certificate.** The key must not have a passphrase, because the service cannot type one. If you received intermediate certificates, put them after the server certificate in the same file.

First check that the certificate and the key belong together. The two lines must be identical:

```bash
sudo openssl x509 -in <company.crt> -noout -pubkey | sha256sum
sudo openssl pkey -in <company.key> -pubout | sha256sum
```

Then:

```bash
sudo cp -p /opt/mop-checker/certs/cert.pem /opt/mop-checker/certs/cert.pem.old
sudo cp -p /opt/mop-checker/certs/key.pem /opt/mop-checker/certs/key.pem.old
sudo install -o root -g mopchecker -m 640 <company.crt> /opt/mop-checker/certs/cert.pem
sudo install -o root -g mopchecker -m 640 <company.key> /opt/mop-checker/certs/key.pem
sudo systemctl restart mopchecker
sudo systemctl status mopchecker
```

When it works, delete the `.old` files and any extra copy of the private key, according to company policy.

### B.12 Service user or Python path

The new user must already exist and must not be root. From the extracted folder:

```bash
sudo RUN_USER=<new-user> sh install.sh <server-ip-or-dns-name>
sudo systemctl restart mopchecker
sudo gpasswd -d <old-user> mopchecker
```

The installer gives the nodes file, `data/` and `mops/` to the new user. Run the last line only when the user really changed. In later upgrades and `manage_users.py` commands, use the new name.

For another Python: `sudo PYTHON=<path-to-python3> sh install.sh <server-ip-or-dns-name>`. The path must not be under `/home`.

### B.13 Upgrade to a new version

1. Make sure nothing is running.
2. Take a backup ([C.9](#c9-backup-and-restore)).
3. Extract the new package into a **new folder** (steps 2 and 3 of [A.1](#a1-first-installation-demo-mode)).
4. From inside that folder:

```bash
sudo sh install.sh <server-ip-or-dns-name>
sudo systemctl restart mopchecker
sudo systemctl status mopchecker
sudo journalctl -u mopchecker -n 20
```

| Updated | Kept as it is |
|---|---|
| Code files, `static/` and `README.md` | `config.py` |
| `nodes.conf.example` and `mops/_template.py` | `allowed_commands.txt` |
| systemd service file | Your MOPs and `data/` |
| | `nodes.conf` and `certs/` |

- Any manual change to the systemd file or to the code **is overwritten**.
- If you added `static/logo.png` only on the server, it stays as long as the new version has no file with the same name.
- If you used `RUN_USER` or `PYTHON` before, use them again.
- If the new version adds a setting or an allowed command, you must add it yourself, because these two files are kept.

### B.14 Uninstall

> **⚠️ This permanently deletes** the results, history, users, host keys, MOPs, certificate and the nodes file. Take a backup first if company policy requires one.

```bash
sudo systemctl disable --now mopchecker
sudo rm /etc/systemd/system/mopchecker.service
sudo systemctl daemon-reload
sudo rm -rf /opt/mop-checker
sudo rm -rf /etc/mop-checker
sudo gpasswd -d desouky mopchecker
sudo groupdel mopchecker
sudo firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="<team-subnet>" port port="9743" protocol="tcp" accept'
sudo firewall-cmd --reload
```

This does not delete the `desouky` user, the extracted folders, the zip files, or the backups in `/root`. Remove those yourself if you no longer need them.

---

## C. Command reference

All commands run on the central server unless stated. Commands marked **(changes)** modify the system.

### C.1 Service

| Task | Command |
|---|---|
| Status | `sudo systemctl status mopchecker` |
| Is it running? | `sudo systemctl is-active mopchecker` |
| Does it start at boot? | `sudo systemctl is-enabled mopchecker` |
| Start **(changes)** | `sudo systemctl start mopchecker` |
| Stop **(changes)** | `sudo systemctl stop mopchecker` |
| Restart **(changes)** | `sudo systemctl restart mopchecker` |
| Start at boot **(changes)** | `sudo systemctl enable mopchecker` |
| Do not start at boot **(changes)** | `sudo systemctl disable mopchecker` |
| Show the service file | `sudo systemctl cat mopchecker` |
| Reload systemd after editing a service file **(changes)** | `sudo systemctl daemon-reload` |
| Show which processes run as the service user | `ps -u desouky -o pid,ppid,etime,cmd` |

If the service fails with an error, systemd starts it again after 5 seconds.

**When is a restart needed?**

| Change | What to do |
|---|---|
| `nodes.conf` | **Reload Nodes** |
| Uploading or removing a MOP in the GUI | Nothing |
| Editing a MOP file on the server | **Reload MOPs** |
| `allowed_commands.txt` | Nothing for execution. If a MOP did not load because of it: **Reload MOPs** |
| Adding or removing a GUI user | Nothing |
| Files in `static/` | Refresh the browser |
| `config.py` | Restart |
| Certificate | Restart |
| Core `.py` files | Restart |

### C.2 Logs

```bash
sudo journalctl -u mopchecker -n 50                  # last 50 lines
sudo journalctl -u mopchecker -f                     # follow live (Ctrl+C to leave)
sudo journalctl -u mopchecker --since today          # since midnight
sudo journalctl -u mopchecker --since "1 hour ago"
sudo journalctl -u mopchecker -b                     # since the last boot
```

These are the **service messages** (startup, stop, errors). User actions are on the **Logs** page of the GUI. There is no web access log.

### C.3 Network, firewall and health

```bash
sudo ss -ltnp | grep ':9743'                         # is the service listening, and on which address?
ip -4 addr show                                      # the server's IPv4 addresses
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
sudo curl --noproxy '*' --cacert /opt/mop-checker/certs/cert.pem -s -o /dev/null -w '%{http_code}\n' https://127.0.0.1:9743/
```

Health check results: `200` is good. `403` means the address in the URL is not in `SERVER_NAMES`. `000` means `curl` could not complete the connection: check the service, `HOST`, `PORT` and the certificate.

Can the central server reach a node's SSH port? (No login is made.)

```bash
timeout 10 bash -c '</dev/tcp/<node-ip>/22' && echo "port open" || echo "port not reachable"
```

### C.4 Check files, permissions and disk

**Check `config.py`:**

```bash
sudo -u desouky python3 -B -c 'import sys; sys.path.insert(0, "/opt/mop-checker"); import config; print("config OK:", config.MODE, config.HOST, config.PORT, config.SERVER_NAMES)'
```

**Check the nodes file** (never prints passwords). It reads the file now; the running service changes only after **Reload Nodes**:

```bash
sudo -u desouky python3 -B -c 'import sys; sys.path.insert(0, "/opt/mop-checker"); import inventory; print(inventory.load() or "nodes file OK"); [print(n["grp"], n["name"], n["ip"], n["username"], "login set" if n["ready"] else "login NOT set") for n in inventory.nodes()]'
```

**Settings in use:**

```bash
sudo grep -vE '^\s*(#|$)' /opt/mop-checker/config.py
sudo grep -v '^#' /opt/mop-checker/allowed_commands.txt
sudo ls -l /opt/mop-checker/mops/
```

**Owners and permissions** (compare with [section 13](#13-what-the-installer-does)):

```bash
sudo ls -ld /opt/mop-checker /opt/mop-checker/data /opt/mop-checker/mops /etc/mop-checker
sudo ls -l /opt/mop-checker/askpass.sh /opt/mop-checker/certs/
sudo stat -c '%U %a %n' /etc/mop-checker/nodes.conf
id desouky
```

**Disk space** (saved output is never deleted automatically):

```bash
df -h /opt
sudo du -sh /opt/mop-checker/data
sudo sh -c 'du -h /opt/mop-checker/data/*'
```

There is currently **no supported command to delete old runs**. Do not edit the database by hand. If it grows too large, this needs a code change.

**Check that nothing keeps SSH sessions open** (no output when no run is active):

```bash
ps -u desouky -o pid,etime,cmd | grep '[s]sh '
```

This also lists SSH sessions that you opened yourself as that user.

### C.5 GUI users

```bash
sudo -u desouky python3 -B /opt/mop-checker/manage_users.py list
sudo -u desouky python3 -B /opt/mop-checker/manage_users.py add <name>
sudo -u desouky python3 -B /opt/mop-checker/manage_users.py add <name> --admin
sudo -u desouky python3 -B /opt/mop-checker/manage_users.py remove <name>
```

Details: [B.7](#b7-gui-users).

### C.6 Host keys and SSH

```bash
# fingerprints of all trusted keys, on the central server
sudo ssh-keygen -lf /opt/mop-checker/data/known_hosts

# the trusted keys of one node ( '[<ip>]:<port>' if the port is not 22 )
sudo ssh-keygen -l -F <node-ip> -f /opt/mop-checker/data/known_hosts

# on the node itself: its fingerprints
hostname; for f in /etc/ssh/ssh_host_*_key.pub; do ssh-keygen -lf "$f"; done

# SSH client version
ssh -V
```

`known_hosts` exists only after the first **Trust**. To remove a key, see [B.4](#b4-nodes). To test a login by hand, see [A.3](#a3-going-live-with-real-nodes-ssh-mode), step 8.

### C.7 Certificate

```bash
# fingerprint: compare it with the one the browser shows
sudo openssl x509 -in /opt/mop-checker/certs/cert.pem -noout -fingerprint -sha256

# name and expiry date
sudo openssl x509 -in /opt/mop-checker/certs/cert.pem -noout -subject -enddate

# addresses and names inside the certificate
sudo openssl x509 -in /opt/mop-checker/certs/cert.pem -noout -ext subjectAltName
```

Renewal and company certificates: [B.11](#b11-certificate).

### C.8 Database (read-only)

These open the database in **read-only** mode. They need no `sqlite3` program.

**Last 10 runs** (number, time, user, MOP, status, passed/selected):

```bash
sudo -u desouky python3 -B -c 'import sqlite3, time; c = sqlite3.connect("file:/opt/mop-checker/data/mopchecker.db?mode=ro", uri=True); [print(r[0], time.strftime("%F %T", time.localtime(r[1])), r[2], r[3], r[4], "%s/%s" % (r[5], r[6])) for r in c.execute("SELECT id, started, user, mop_name, status, passed, selected FROM runs ORDER BY id DESC LIMIT 10")]'
```

**Node results of one run** (replace `1` at the end with the run number):

```bash
sudo -u desouky python3 -B -c 'import sqlite3, sys; c = sqlite3.connect("file:/opt/mop-checker/data/mopchecker.db?mode=ro", uri=True); [print(*r, sep=" | ") for r in c.execute("SELECT node, ip, status, message FROM results WHERE run_id=? ORDER BY id", (int(sys.argv[1]),))]' 1
```

**Number of saved rows:**

```bash
sudo -u desouky python3 -B -c 'import sqlite3; c = sqlite3.connect("file:/opt/mop-checker/data/mopchecker.db?mode=ro", uri=True); [print(t, c.execute("SELECT COUNT(*) FROM " + t).fetchone()[0]) for t in ("runs", "results", "logs")]'
```

The database exists after the service has started once. The full command output is in the GUI under **Details**.

### C.9 Backup and restore

**Backup.** Make sure nothing is running. The service is stopped so the database is copied safely:

```bash
sudo systemctl stop mopchecker
sudo sh -c 'umask 077; tar czf /root/mopchecker-backup-$(date +%F-%H%M).tar.gz -C /opt/mop-checker data mops config.py allowed_commands.txt'
sudo systemctl start mopchecker
sudo sh -c 'ls -lh /root/mopchecker-backup-*.tar.gz'
```

- The backup contains **sensitive data**, so keep it in a protected place.
- It does not include `nodes.conf` or `certs/`. If company policy allows a copy of them, store it encrypted.

**List what is inside a backup:**

```bash
sudo tar tzf /root/<backup-file>.tar.gz
```

**Restore.** This **overwrites** the current database, users, settings and MOPs that are in the backup, so results saved after the backup are lost. Take a new backup first.

```bash
sudo systemctl stop mopchecker
sudo tar xzf /root/<backup-file>.tar.gz -C /opt/mop-checker
sudo restorecon -R /opt/mop-checker
sudo systemctl start mopchecker
sudo systemctl status mopchecker
```

MOP files that were added after the backup stay in `mops/`. On a new server, install first, then restore.

### C.10 vi basics

| Key | Action |
|---|---|
| `i` | Start typing |
| `Esc` | Stop typing (back to command mode) |
| `:wq` then Enter | Save and quit |
| `:q!` then Enter | Quit without saving |
| `/word` then Enter | Search; `n` goes to the next match |
| `dd` | Delete the line |
| `u` | Undo |

### C.11 Project copy (development)

```bash
# Python and shell syntax, without running the project (from the project folder)
python3 -B -c 'import ast, pathlib; [ast.parse(p.read_text(encoding="utf-8"), str(p)) for p in pathlib.Path(".").rglob("*.py")]; print("Python syntax OK")'
sh -n install.sh && sh -n askpass.sh && echo "shell syntax OK"

# make a package (run from the folder that contains mop-checker/)
zip -qr mop-checker.zip mop-checker -x '*/data/*' '*/certs/*' '*/users.json' '*__pycache__*'
unzip -l mop-checker.zip
```

Read the file list before you share a package. The command excludes `data/` and `certs/`, but **not** a nodes file that you placed inside the project folder.

---

# Full reference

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
| Time for the whole connection, enforced by the server | `CONNECT_TIMEOUT + number of commands × (COMMAND_TIMEOUT + 6) + 15` |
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
├── app.py                 web server and API
├── auth.py                GUI users, sessions, lockout
├── manage_users.py        command line tool for GUI users
├── inventory.py           reads nodes.conf
├── runner.py              MOP engine
├── transport.py           SSH and demo transport, host keys
├── db.py                  SQLite database
├── config.py              settings
├── askpass.sh             gives the password to ssh
├── allowed_commands.txt   approved commands
├── nodes.conf.example     sample nodes file
├── install.sh             installer
├── mopchecker.service     systemd unit template
├── README.md              this file
├── .gitignore
├── mops/
│   ├── _template.py
│   ├── sdp_config.py
│   ├── air_config.py
│   ├── license_check.py
│   └── integration_check.py
└── static/
    ├── index.html
    ├── style.css
    └── app.js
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
| `PubkeyAuthentication=no` | No key-based login |
| `NumberOfPasswordPrompts=1` | Only one password attempt |
| `ConnectTimeout` | Connection time limit |
| `ServerAliveInterval=10`, `ServerAliveCountMax=3` | Detect a dropped connection |
| `ControlMaster=no`, `ControlPath=none` | No shared connection that stays open |
| `ForwardAgent=no`, `ClearAllForwardings=yes` | No forwarding |

### 4.7 askpass.sh: passing the password to ssh

`ssh` does not accept a password as an argument. So the project uses the `SSH_ASKPASS` mechanism:

1. The server puts the password in an environment variable named `MOP_SSH_PASSWORD` for that process.
2. `ssh` runs `askpass.sh`.
3. The script prints the value, and `ssh` reads it.

No temporary file is written, and the password does not appear in the process list (`ps`). However, root and the service user can read the process environment.

For OpenSSH 8.0, the code runs `ssh` without a terminal and with `DISPLAY` set, so that it uses askpass. **This method still needs to be confirmed on the real server.**

### 4.8 db.py: the database

It works with SQLite. Each operation opens a database connection and closes it, and writes happen one at a time. The tables are described in [section 11](#11-database-and-saved-files).

### 4.9 The static folder: the GUI

| File | Purpose |
|---|---|
| `index.html` | Page structure: login, tabs, and the popup window |
| `style.css` | The black and green look, animations, and a layout that adapts to narrow screens |
| `app.js` | Talks to the API, shows the data, handles node selection, and follows runs |

- No libraries or fonts are loaded from the internet.
- Data from the server is displayed with `textContent`, so it is not executed as HTML.
- Button animations: lift on hover, shine, press, ripple, and a loading spinner during a run.
- If the device has reduced motion turned on, animations are disabled.
- **Logo:** put the file at `static/logo.png`, if you are allowed to use it. It appears in the top bar and on the browser tab.

### 4.10 Other files

| File | Purpose |
|---|---|
| `config.py` | Settings ([section 5](#5-settings-configpy)) |
| `allowed_commands.txt` | Allowed commands ([section 7](#7-mops)) |
| `nodes.conf.example` | Sample nodes file ([section 6](#6-the-nodes-file-nodesconf)) |
| `install.sh` | Install and upgrade ([A.1](#a1-first-installation-demo-mode), [section 13](#13-what-the-installer-does)) |
| `mopchecker.service` | systemd template |
| `.gitignore` | Keeps `data/`, `certs/` and key files out of Git |

`.gitignore` does **not** protect a nodes file that you create under another name inside the project. **Do not put passwords inside the project folder.**

---

## 5. Settings: config.py

Location after installation: `/opt/mop-checker/config.py`. For safe edit steps see [B.1](#b1-two-places-to-edit). After any change:

```bash
sudo systemctl restart mopchecker
```

> A restart signs out all users, and any run in progress is interrupted and recorded as `ERROR`. Make sure nothing is running first.

| Setting | Default | Meaning |
|---|---|---|
| `PORT` | `9743` | **GUI port** |
| `HOST` | `"127.0.0.1"` | Listening address. Use `"0.0.0.0"` so the team can connect (IPv4) |
| `SERVER_NAMES` | `["127.0.0.1", "localhost"]` | Addresses or names that may be typed in the browser |
| `CERT_FILE` | `"certs/cert.pem"` | Certificate |
| `KEY_FILE` | `"certs/key.pem"` | HTTPS private key |
| `MODE` | `"demo"` | `"demo"` or `"ssh"` |
| `NODES_FILE` | `"/etc/mop-checker/nodes.conf"` | Location of the nodes file |
| `SSH_PORT` | `22` | SSH port, **the same for all nodes** |
| `SSH_AUTH_METHOD` | `"password"` | Or `"keyboard-interactive"` if the nodes need it |
| `CONNECT_TIMEOUT` | `10` | Connection time limit, in seconds |
| `COMMAND_TIMEOUT` | `30` | Time limit for each command, in seconds |
| `LOG_DAYS` | `30` | How many days logs are kept |

**Example for team access** (the IP is an example):

```python
PORT = 9743
HOST = "0.0.0.0"
SERVER_NAMES = ["192.0.2.100", "127.0.0.1", "localhost"]
```

If the address in the browser is not in `SERVER_NAMES`, you get `Host not allowed`.

---

## 6. The nodes file: nodes.conf

Location: `/etc/mop-checker/nodes.conf`. It is the only source of nodes and their login details. The GUI shows them but does not edit them.

### 6.1 Format

The addresses and passwords here are **examples**:

```ini
[group:SDP]
username = desouky
password = CHANGE_ME

[node:SDP-01]
group = SDP
ip = 192.0.2.11

[node:SDP-02]
group = SDP
ip = 192.0.2.12
password = EXAMPLE_DIFFERENT_PASSWORD
```

| Section | Allowed settings |
|---|---|
| `[group:NAME]` | `username` and `password` |
| `[node:NAME]` | `group` and `ip` (required), `username` and `password` (optional) |

If a node has its own `username` or `password`, it **overrides** the group value.

### 6.2 Rules

| Item | Rule |
|---|---|
| Group name | 1 to 20: English letters, digits and `_`. Displayed in capital letters |
| Node name | 1 to 40: letters, digits, `.`, `_` and `-` |
| Duplicates | A node name or IP cannot be repeated |
| Names | A node name cannot be the same as a group name |
| IP | An IP address, not a hostname. Loopback, multicast and `0.0.0.0` are not allowed |
| Username | 1 to 32, and cannot start with `-` or `.` |
| Password | Up to 256 characters, on one line |

**Notes about the password:**

- It is everything after `=`. Symbols such as `#`, `%` and `=` are taken as they are.
- Spaces at the **start and end are removed**.
- **Do not write a comment next to a value**, because it becomes part of the password.
- The value `CHANGE_ME`, or an empty value, means **Not set**.

To remove a node completely, delete its section, or put `#` before **all** of its lines. To leave it out of a single run, just untick it in the RUN window.

### 6.3 Permissions

The file **is rejected** if:

- It has any permission for the group or for others. The correct mode is `600`.
- It is not owned by the user that runs the service.

```bash
sudo chown desouky /etc/mop-checker/nodes.conf
sudo chmod 600 /etc/mop-checker/nodes.conf
```

### 6.4 Editing

```bash
sudo vi /etc/mop-checker/nodes.conf
```

Then press **Reload Nodes** on the **Nodes** page (admin). No restart is needed.

- If the file has a mistake, **the old list stays in use** and the reason is shown.
- Passwords are loaded into the server's memory. **A password change takes effect only after a Reload or a restart.**

> **⚠️ Passwords are written in this file without encryption.** root and the service user can read them. Do not put the file in tickets, chat, Git or a shared backup.

---

## 7. MOPs

Each MOP is a Python file in `mops/`. Files that start with `_` are ignored.

### 7.1 Parts of a MOP file

| Item | Required? | Type | Meaning |
|---|---|---|---|
| `NAME` | Yes | Text | Name shown in the GUI |
| `CATEGORY` | Yes | Text | For example Configuration, License or Integration |
| `TARGETS` | Yes | list | Group names or node names |
| `COMMANDS` | Yes | dict | A short key for each command, and the command itself |
| `check(node, run)` | Yes | function | Judges the result |
| `DEMO_OUTPUT` | No | dict | Fake output for demo mode |
| `EXIT_CODES` | No | dict | Allowed exit codes for each command |

Inside `check`, `node` contains `node["name"]`, `node["ip"]`, `node["grp"]`, `node["username"]` and `node["ready"]`. It does not contain the password.

`COMMANDS` must be written in the file as a **literal dictionary of text**, not built by code, so that Upload can read it. An uploaded file runs on the server's Python, so it must be compatible with **3.6**.

### 7.2 Complete example

This example uses the `zdump` command to confirm that the 2026 daylight saving time changes exist. **It is a teaching example that checks two lines, not the official MOP.**

```python
NAME = "Example - Cairo DST 2026"
CATEGORY = "Configuration"
TARGETS = ["SDP"]

COMMANDS = {
    "dst": "zdump -v /usr/share/zoneinfo/Africa/Cairo | grep 2026",
}

EXPECTED = [
    "Fri Apr 24 01:00:00 2026 EEST isdst=1",
    "Thu Oct 29 23:00:00 2026 EET isdst=0",
]

DEMO_OUTPUT = {
    "zdump -v /usr/share/zoneinfo/Africa/Cairo | grep 2026": {
        "*": "/usr/share/zoneinfo/Africa/Cairo  Thu Apr 23 22:00:00 2026 UT = "
             "Fri Apr 24 01:00:00 2026 EEST isdst=1 gmtoff=10800\n"
             "/usr/share/zoneinfo/Africa/Cairo  Thu Oct 29 21:00:00 2026 UT = "
             "Thu Oct 29 23:00:00 2026 EET isdst=0 gmtoff=7200"
    }
}


def check(node, run):
    # Collapse repeated spaces: zdump pads some columns.
    text = " ".join(run("dst").split())
    missing = [item for item in EXPECTED if item not in text]
    if missing:
        return "NOT_OK", "Missing: " + " | ".join(missing)
    return "OK", "DST changes for 2026 were found"
```

To try it, add this line to `allowed_commands.txt`:

```text
zdump -v /usr/share/zoneinfo/Africa/Cairo | grep 2026
```

**Note about `grep`:** if it finds nothing it returns exit code `1`, so the result is `ERROR`. If you want `check()` to judge that case:

```python
EXIT_CODES = {"dst": [0, 1]}
```

Also note that a command with a pipe returns the exit code of the **last command** in it, so a failure of the first command may not show. Check the output itself inside `check()`.

### 7.3 DEMO_OUTPUT

```python
DEMO_OUTPUT = {
    "<exact command>": {
        "*": "default output",
        "SDP-02": "different output for this node",
    }
}
```

The special value `"__UNREACHABLE__"` simulates a node that cannot be reached. In demo mode the exit code is always `0`.

### 7.4 allowed_commands.txt

- One command per line.
- It must match the command in `COMMANDS` **exactly**. Spaces at the start and end of a line in the file are ignored.
- Lines that start with `#` are comments.
- After installation, **only root** can edit it.
- It is read when MOPs are loaded, and again before running on each node. So if you remove a command, any new execution that uses it is blocked without a restart.

```bash
sudo vi /opt/mop-checker/allowed_commands.txt
```

> This list is **not a sandbox**, and it cannot tell whether a command is safe. It defines which commands the engine sends. The responsibility is in the **review**: the command must be read-only, light on the node, and must not print passwords or license keys.

### 7.5 Adding a new MOP

1. On your computer, copy `mops/_template.py` to a new name, for example `sapc_ntp.py`.
2. Edit its parts and the `check` function.
3. Review each command, and add it to `allowed_commands.txt` on the server.
4. In the GUI press **Upload MOP**.
5. Choose the file, review the content shown, enter your **GUI password**, and press **Upload**.
6. It appears in the list immediately.

No approval from a second person is required.

**The server checks:**

- The file name: starts with a letter, followed by letters, digits or `_`, and ends with `.py`.
- The size is at most **50 KB**.
- The password is correct.
- All commands are allowed. This check happens **before the file's code is run**.
- The file loads, and its required parts are complete.
- No other MOP has the same `NAME`.

> **⚠️ The file's code runs on the server at the moment of upload** (the code outside functions), and again with each run. It runs with the service user's permissions, **so it can read `nodes.conf` and the database.** Upload only code that you have read and understood.

### 7.6 Update, remove and reload

| Action | How | Result |
|---|---|---|
| Update | **Upload MOP** with **Replace existing** ticked | The old version is kept, and the previous result becomes Outdated |
| Remove | **Remove** on the MOP card | The file leaves the list, a copy is kept, and the history remains |
| Reload | **Reload MOPs** | Reads the files again if you edited them on the server. If any file has a mistake, the old list stays |

Old versions are in `data/mop_versions/`. **Remove** and **Replace** do not restore an old version by themselves. To restore one, upload the version you want under the original file name.

### 7.7 Demo MOPs

| File | Targets | What it shows | Result with the sample data |
|---|---|---|---|
| `sdp_config.py` | `SDP` | A successful check | OK |
| `air_config.py` | `AIR` | A difference on node `AIR-02` | Not OK |
| `license_check.py` | `SDP-01`, `AIR-01` | Calculating an expiry date, with a warning 30 days before | Depends on today's date |
| `integration_check.py` | `SDP-01` | A node that cannot be reached | Error |
| `_template.py` | `SDP` | A template; it does not appear in the list | — |

Their commands, `demo show-...`, are **fake and will not work on a real node**.

---

## 8. GUI pages

The top bar shows: logo, tool name, a **DEMO MODE** or **LIVE (SSH)** badge, the username, and **Logout**.

### 8.1 MOPs

- Summary: total count, OK, Warning, Not OK and Error.
- Search by MOP name.
- For each MOP: name, category, groups with their node counts, last run and who started it, the nodes selected in it, and the status.
- **RUN**: opens node selection. It is disabled while the MOP is running, or if a target is missing from the nodes file.
- **Details**: for each node, the status, message, command and output.
- **Old details**: shown when the result is Outdated.
- For the admin: **Upload MOP**, **Reload MOPs** and **Remove**.

### 8.2 Nodes

- Nodes are divided by group, with the node count next to each group.
- For each node: name, IP, SSH user, and whether the login details are **Set** or **Not set**.
- **Set** means a value is written in the file, **not** that login has been tried and worked.
- For the admin: **Reload Nodes**, and in `ssh` mode a **Host Key** button.

### 8.3 History

The latest **100** runs: MOP, time, user, status, counter, number of selected nodes, and **Details**. Older runs remain in the database.

### 8.4 Logs

The latest **200** lines.

| Recorded action | Meaning |
|---|---|
| `login` / `logout` | Sign in and sign out |
| `run started` / `run finished` | Start and end of a run |
| `reload MOPs` / `reload nodes` | Reload |
| `MOP uploaded` | Upload, with the file's `sha256` |
| `MOP upload refused` | Upload rejected because of a wrong password |
| `MOP removed` | Removal |
| `host key trusted` | A host key was saved |

Sessions that expire on the server, and failed login attempts, are **not recorded** in this table.

---

## 9. Users and permissions

### 9.1 Three different kinds of users

| User | Purpose | Managed in |
|---|---|---|
| **GUI user** | Signing in to the website | `manage_users.py` |
| **Linux service user** (`desouky`) | Running the project on the central server | Linux |
| **Node user** (for example `desouky`) | SSH login on the nodes | The nodes and `nodes.conf` |

They can have the same name, but **each one is separate**, and different passwords are better.

### 9.2 GUI roles

| Action | admin | user |
|---|:---:|:---:|
| View MOPs and nodes | ✅ | ✅ |
| View results, output, History and Logs | ✅ | ✅ |
| RUN and select nodes | ✅ | ✅ |
| Upload, Remove and Reload MOPs | ✅ | ❌ |
| Reload Nodes | ✅ | ❌ |
| Host Key | ✅ | ❌ |

Permissions are enforced **on the server**, not only by hiding buttons.

### 9.3 User rules

The commands are in [B.7](#b7-gui-users).

- Username: 3 to 32 letters, digits, `.`, `-` or `_`.
- Password: **at least 12 characters**, and it is not shown while you type.
- **To change a password:** run `add` with the same name. **For an admin you must add `--admin` again**, otherwise the account becomes a normal user.
- Changing a password **does not close** open sessions. If you need to close them immediately, restart the service.
- A removed user is signed out at their next request.
- If you must use a Python from another path, replace `python3` in the commands with that path.

Each team member has **their own account**, so you can see who did what.

---

## 10. API

The GUI uses it internally. All replies are JSON, except the page files.

| Method | Path | Permission | Purpose |
|---|---|---|---|
| POST | `/api/login` | No session | Sign in |
| POST | `/api/logout` | Any user | Sign out |
| GET | `/api/state` | Any user | MOPs, nodes and session data |
| GET | `/api/history` | Any user | Latest 100 runs |
| GET | `/api/logs` | Any user | Latest 200 lines |
| GET | `/api/results?run=ID` | Any user | Details of a run |
| POST | `/api/run` | Any user | Start a run: `{"id": "sdp_config", "nodes": ["SDP-01"]}` |
| POST | `/api/mops/reload` | admin | Reload MOPs |
| POST | `/api/mops/upload` | admin + password | Upload a MOP |
| POST | `/api/mops/remove` | admin | Remove a MOP |
| POST | `/api/nodes/reload` | admin | Read `nodes.conf` again |
| POST | `/api/hostkey/scan` | admin, ssh mode | Read a host key |
| POST | `/api/hostkey/trust` | admin, ssh mode | Save the key after comparing it |

| Code | Meaning |
|---|---|
| `200` | Success |
| `202` | The run has started |
| `400` | Bad request; the reason is in `error` |
| `401` | Login required, or wrong login details |
| `403` | No permission, or a wrong token, Host or Origin |
| `404` | Not found |
| `409` | The MOP is already running |
| `429` | Temporary lock after wrong login attempts |
| `500` | A problem with a file or program on the server |

---

## 11. Database and saved files

### 11.1 Tables

**`runs`**: one row for each run.

| Column | Meaning |
|---|---|
| `id` | Run number |
| `mop_id` | MOP file name without `.py` |
| `mop_name` | MOP name at the time of the run |
| `user` | Who started it |
| `started`, `finished` | Start and end time |
| `status` | Overall status |
| `fingerprint` | Fingerprint used for Outdated |
| `selected`, `passed` | Number of selected nodes and of passed nodes |
| `scope` | Names of the selected nodes, plus selected and total counts for each group |

**`results`**: one row for each node in each run.

| Column | Meaning |
|---|---|
| `id` | Row number |
| `run_id` | Run number |
| `node`, `ip` | Node and its address at the time of the run |
| `status`, `message` | Result and message (up to 500 characters) |
| `outputs` | Commands, exit codes and output |

**`logs`**: its columns are `id`, `at`, `user`, `action` and `detail` (up to 500 characters).

`Outdated` and `Not Checked` are **not saved**; they are calculated when the page is shown.

### 11.2 What is saved where, and for how long

| Data | Location | When it is deleted |
|---|---|---|
| Logs | `data/mopchecker.db` | Entries older than `LOG_DAYS`: at startup and every 6 hours |
| Runs and output | `data/mopchecker.db` | **No automatic deletion** |
| GUI users | `data/users.json` | With `manage_users.py` |
| Host keys | `data/known_hosts` | Changed by **Trust** |
| Old MOP versions | `data/mop_versions/` | **No automatic deletion** |
| Nodes and logins | `/etc/mop-checker/nodes.conf` | By hand |
| Sessions and attempt counter | Memory | On logout, expiry or restart |

- **Watch the disk space**, because output is not deleted automatically.
- Service messages in `journalctl` follow the server's own retention settings.
- Output is saved **as it is**, and every GUI user can see it.

---

## 12. Security

### 12.1 Protections in place

**Login and web**

- HTTPS only, TLS 1.2 or newer.
- GUI passwords are saved as hashes.
- Lockout after wrong attempts.
- Cookie with `HttpOnly`, `Secure` and `SameSite=Strict`.
- CSRF token, and checks on `Host` and `Origin`.
- `Content-Security-Policy`, no display inside a frame, and no caching.
- Limits on request size, and a timeout for idle connections.

**Node data**

- The permissions of `nodes.conf` are checked.
- Passwords are not sent to the browser.
- The application does not write them to the database or the logs.
- They do not appear in the arguments of the `ssh` command.

**Nodes**

- Strict host key checking.
- A command allow-list.
- Command timeouts and an output limit.
- Protection against repeating a wrong password inside a run.
- A lock for each IP, so checks do not overlap on the same node.

**Central server**

- The service does not run as root.
- Code files are owned by root, and the service can only read them. It can write to `data/` and `mops/`.
- `NoNewPrivileges`, `PrivateTmp`, `ProtectSystem=full`, `ProtectHome` and `LimitCORE=0`.

These protections restrict the service, but they do **not** stop the `desouky` user from doing what its own permissions allow.

### 12.2 Risks you must know about

| Risk | How to handle it |
|---|---|
| Unencrypted passwords in `nodes.conf` | Mode `600`, and check company policy |
| root can read the file, process memory and process environment | Control who has root on the server |
| A MOP is full code running on the server | Review every file, keep one admin, and protect that account |
| Any GUI user can RUN using the node logins | Accounts for the team only, removed when no longer needed |
| A command that is heavy or changes something | Review it and try it on a test node |
| Sensitive data in the output | Choose commands that do not print secrets |
| A node user with too many permissions | A user with the least permissions needed, **not root** |
| `desouky` has sudo or can reach Ansible files | Review its permissions, because MOPs run as this user |
| Self-signed certificate | Use a company certificate |

**There is no guarantee of zero risk.** The project needs a security review before production.

The application copies no files to the node, but a command itself may leave an effect, and the node **records our logins** in its system and audit logs. **Do not delete those records.**

---

## 13. What the installer does

The steps to run it are in [A.1](#a1-first-installation-demo-mode).

### 13.1 What install.sh does

1. Checks for root access, the server name, the required programs and the Python version.
2. Checks that the service user exists and is not root. If it is in the `wheel` or `sudo` group, it prints a **WARNING**.
3. Creates a group named `mopchecker` and adds the user to it.
4. Copies the files to `/opt/mop-checker`.
5. Creates a **self-signed certificate** valid for one year, if there is no certificate.
6. Creates `/etc/mop-checker/nodes.conf` from the sample, if it does not exist.
7. Sets owners and permissions.
8. Installs the service file and runs `daemon-reload`.

It does **not** start the service, and does **not** change the firewall.

### 13.2 Permissions after installation

| Path | Owner | Permission |
|---|---|---|
| `/opt/mop-checker` | `root:mopchecker` | Read-only for the service |
| `/opt/mop-checker/data` | `desouky:mopchecker` | Private to the service user |
| `/opt/mop-checker/mops` | `desouky:mopchecker` | The service can write |
| `/opt/mop-checker/certs/key.pem` | `root:mopchecker` | `640` |
| `/etc/mop-checker` | `root:mopchecker` | `750` |
| `/etc/mop-checker/nodes.conf` | `desouky` | `600` |

---

## 14. Troubleshooting

Start with:

```bash
sudo systemctl status mopchecker
sudo journalctl -u mopchecker -n 50
```

Before you send any log to someone, **remove the sensitive data**.

### 14.1 Startup and website

| Message or problem | Likely cause and fix |
|---|---|
| `No users yet` | Create an admin with `manage_users.py` |
| `HTTPS certificate not found` | Check `certs/`, `CERT_FILE` and `KEY_FILE` |
| `Address already in use` | The port is taken. Change `PORT` |
| The site does not open from another computer | Check `HOST`, the firewall and the network |
| `Host not allowed` | Add the address you type in the browser to `SERVER_NAMES` |
| `Too many attempts` | Wait 5 minutes |
| `Admin permission required` | The account is not an admin |
| You were signed out | 10 minutes without use, 8 hours in total, or a restart |
| Permission denied on `cd /opt/mop-checker` | This is expected for accounts outside the `mopchecker` group. Use full paths, as in [part C](#c-command-reference) |
| The health check prints `403` | The address in the URL is not in `SERVER_NAMES` |
| The service keeps restarting after an edit | Run the `config.py` check in [C.4](#c4-check-files-permissions-and-disk), or restore `/root/config.py.bak` |

### 14.2 Nodes file

| Message | Fix |
|---|---|
| `unsafe permissions` | `chmod 600` on the file |
| `must be owned by the user` | `chown desouky` on the file |
| `cannot read` | Check the path and permissions |
| `cannot understand line(s)` | Check the line numbers given |
| `section number N` | Check section number N, counting in file order |
| `repeated section or setting` | A section or setting is duplicated |
| `Username or password is not set` | Enter the details, then **Reload Nodes** |

### 14.3 MOPs

| Message | Fix |
|---|---|
| `command not in allowed_commands.txt` | Review the command and add it exactly |
| `Add these commands to allowed_commands.txt` | Same fix, then upload again |
| `COMMANDS must be a plain dictionary of text` | Write `COMMANDS` as a literal dictionary of text |
| `The script has an error` | Fix the error shown, and check Python 3.6 compatibility |
| `Another MOP already has this NAME` | Change `NAME` |
| `This file already exists` | Tick **Replace existing** if you mean to update it |
| `No node in the nodes file for` | Check `TARGETS` and `nodes.conf` |
| `The node list changed` | Close the window and press RUN again |
| `This MOP is already running` | Wait for it to finish |
| `no demo output for this command` | Add the command to `DEMO_OUTPUT`, or check the mode |
| `check returned OK without reading any command output` | Read the output with `run()` |

### 14.4 SSH

| Message | Likely cause and fix |
|---|---|
| `login failed` | Check the username and password, and whether the account is locked. Try `SSH_AUTH_METHOD` if the node administrator confirms the method |
| `Skipped: this username/password already failed` | Fix the problem on the first node that failed |
| `host key is not trusted or has changed` | Verify the key from the beginning. **Do not accept a changed key without knowing why it changed** |
| `no host key received` | Check the IP, port and network |
| `connection timed out` | The connection exceeded the total time limit. Check the network, the node's load and the command |
| `SSH failed:` | The rest of the message is the reason from `ssh` |
| `'timeout' command is missing` | The node has no `timeout`, and the MOP's commands were not run |
| `askpass.sh cannot run` | Mode must be `750` and owner `root:mopchecker`; also check SELinux and mount options |
| `command ... timed out on the node` | The command took longer than the limit. Review it before raising the limit |
| `failed with exit code` | Look at the output. Add `EXIT_CODES` if that code is normal |
| `output too large` | Reduce the output in the command itself |
| `incomplete output from node` | The connection or the shell stopped before the end |

---

## 15. What is not there yet

**Needed before using it for SAPC**

- The **complete MOP** has not been written yet.
- **`cliss`** is interactive. The engine gives commands no interactive input. Input could be sent through a pipe inside the command, **if `cliss` accepts that**, which has not been confirmed yet.
- **A status for each step** does not exist. Currently there is one result and one message per node, even if the MOP has many steps.
- Verifying the **host keys** on SC-1 and SC-2.
- Defining the **permissions** the node user needs.

**Tests not done yet**

- Python 3.6.8.
- Real SSH with OpenSSH 8.0p1.
- systemd and SELinux on RHEL 8.10.
- The effect of real commands on node load.

**Features that do not exist**

- Stopping a run from the GUI.
- Automatic scheduling of checks.
- Running nodes in parallel within the same MOP.
- Email or chat alerts.
- Report export.
- Comparing two results, for example before and after an upgrade.
- Different permissions for each MOP or group.
- Changing a password from the GUI.
- Automatic deletion of old runs.
- Jump server support.
- A different SSH port for each node.
- Integration with the existing internal MOP website.
