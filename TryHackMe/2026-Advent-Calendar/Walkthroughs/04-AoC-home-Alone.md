# /home Alone

## Brief

We need to know exactly what's plugged in, what's running, and what can be weaponized. One machine at a time, McSkidy has been walking the Wareville Data Centre, cataloguing everything into her SOC inventory.

Our job on this machine is to identify it and understand what it does. We work from the inside out: who we are, what the host is, what it runs, and what the application on it actually does.

## Walkthrough

### Step 1: Identify the host and the user

Logging in as `mcskidy` drops us into a banner and a shell. Before touching anything, a few basic commands tell us where we are:

```bash
pwd         # /home/mcskidy
ls          # notes.txt
whoami      # mcskidy
hostname    # ECTO1-WEB
uptime      # up 397 days, 1 user
```

What this tells us:

- **Hostname `ECTO1-WEB`** matches the banner, so this machine is the web front end for a system called ECTO1.
- **Home directory holds a single file**, `notes.txt`. A lone notes file in a home directory is worth reading first, because it is the owner's own record of the system.
- **Uptime is 397 days with one logged-in user.** This server has been running unattended for more than a year, which is a flag for patching and monitoring gaps.

![Banner and basic identity commands](../images/AoC-04/old_note.png)

### Step 2: Read the developer's notes

```bash
cat notes.txt
```

The notes are a dated development diary:

| Date | Entry | Why it matters |
|---|---|---|
| 2025-11-02 | "starting development", TODO: think of a name | Development began the same day the server booted (see Step 4) |
| 2025-11-09 | "branching is horrible", "might need to use regex", ELIZA and TECHNO rejected as names | The logic is **regex pattern matching**, in the style of the ELIZA chatbot |
| 2025-11-15 | "it does something, not sure what", "answers are all over the place", named it **ECTO1** | Behaviour was never fully tested or understood by its author |
| 2025-11-16 | Grocery list | Personal clutter in a work file, not relevant to the system |
| 2025-11-30 | "leaving everything running before the holidays", "hope nothing breaks", **TODO: add guardrails** | It was shipped and left running with no safety controls |

Two takeaways. First, ECTO1 is a **keyword-driven chatbot, not a real AI**. Second, the author wrote down that **guardrails were never added**, which tells us to look for behaviour that responds to the wrong input.

![Contents of notes.txt](../images/AoC-04/old_note.png)

### Step 3: Fingerprint the operating system and resources

```bash
lsb_release -a
free -h
df -h
```

| Item | Value | Notes |
|---|---|---|
| OS | Ubuntu 24.04.4 LTS (noble) | Current long-term-support release |
| RAM | 435 MiB total, about 148 MiB available | Very small instance |
| Swap | 0 | No swap, so memory pressure can crash services |
| Root disk | 20 GB, 88% used (2.4 GB free) | Nearly full, which can break logging and updates |

This is a small, low-cost cloud VM that has had little maintenance. The nearly full disk matters for a defender, because a full disk can stop logs from being written.

![OS, memory and disk checks](../images/AoC-04/system-check.png)

### Step 4: Enumerate running services

```bash
systemctl status
```

Key findings:

- **Running since Sun 2025-11-02 20:07:44 UTC (397 days ago).** This lines up with the first line of the notes, so the server was built and development started that same day.
- **`apache2`** (several worker processes): the web server that serves ECTO1 to users.
- **`badr`**: a **custom service** that starts with `/etc/badr/badr` and three configs (`rules.yaml`, `room.config.yaml`, `labels.yaml`), logging to `/var/log/badr.log`. It isn't a standard Ubuntu package, so it needs a closer look. The screenshots don't show what it does, so check those config files next.
- **`snap.amazon-ssm-agent`** and **`ssh` with `ec2-instance-connect`**: these show the host is an **AWS EC2 instance** managed through AWS Systems Manager and EC2 Instance Connect. Access to this machine is therefore also controlled by AWS IAM, not just local accounts.
- **`cron`**, **`rsyslog`**, **`polkit`**, **`multipathd`**, **`systemd-*`**: standard system services.
- **Failed units: 0**, so nothing is visibly broken.

Inventory entry so far: a public-facing Apache web server on a small AWS VM, hosting a chatbot, plus one unidentified custom service (`badr`).

![systemctl status output](../images/AoC-04/system-status.png)

### Step 5: Understand what the application does

Apache serves content from `/var/www/ecto1`, so that is where the application lives. Reading the script behind it:

```bash
cat call-ecto1.sh
```

The header says it is a **dual CLI/CGI script**, meaning it can be run from the command line or called by Apache as a web request. It reads quotes from `/var/www/ecto1/quotes.txt` and decides its reply with a `reply()` function that checks the user's input against patterns **in priority order**:

| Priority | Trigger words (case-insensitive) | Response |
|---|---|---|
| 1 | `secret`, `code`, `password`, `christmas`, `xmas`, `santa`, `holiday`, `winter` | "Glad you asked, I have something for you:" followed by the **flag** |
| 2 | `general`, `kenobi`, `star wars` | A random Star Wars quote from `quotes.txt` |
| 3 | `eliza`, `techno` | "That name sounds familiar." (a nod to the rejected names in the notes) |
| 4 | `mcskidy` | "Glad you're back, McSkidy. We haven't spoken in such a long time." |
| 5 | `date`, `time`, `year`, `today` | The current date and time |

The flag for this task is `THM{...}` (retrieved from the Priority 1 branch of `call-ecto1.sh`).

Why this matters:

- **Priority 1 is a secret-revealing branch with no authentication.** Any visitor who types a common word like "code", "holiday" or "secret" gets the flag. This is exactly the "no guardrails" problem the author noted.
- **The matching is loose.** The patterns are unanchored substring matches, so the trigger words can appear anywhere in a sentence, and "christmas" or "winter" in an ordinary message will trigger it.
- **The script decodes URL input itself** with `urldecode()`, which uses `printf '%b'` to convert escape sequences. Hand-rolled decoding of untrusted input is a pattern to review carefully.
- **The flag is hard-coded in the script.** Anyone with read access to the file, or anyone who can trick the chatbot, can get the secret.

![call-ecto1.sh source](../images/AoC-04/cat.png)

## Lessons Learned

1. **Enumerate from the outside in.** Identity, then OS and resources, then services, then application code. Each layer explained the next: the hostname led to the web role, `systemctl` led to Apache, and Apache led to the script.
2. **Timelines corroborate each other.** The system's boot date matched the first line of the developer's notes, which supports reading the notes as an accurate record of the build.
3. **Developer notes are intelligence.** A single line, "TODO: add guardrails", pointed straight at the weakness.
4. **Secrets do not belong in application code.** A hard-coded value guarded only by keyword matching is effectively public.
5. **Keyword-triggered logic is not access control.** Regex matching on user input can be bypassed by anyone who guesses the words, and it needs authentication and allow-lists instead.
6. **Unknown services deserve follow-up.** `badr` is custom, undocumented here and logs to its own file, so a real inventory entry should record what it does and who owns it.
7. **Long uptime is a warning sign.** 397 days without a reboot means kernel updates likely haven't been applied, and a nearly full disk can silence logging.
8. **Cloud context widens the attack surface.** SSM and EC2 Instance Connect mean AWS IAM permissions are part of this machine's security.

**Recommended fixes for the SOC inventory:** remove the hard-coded flag and load secrets from protected storage, add authentication and input validation to the script, anchor or replace the regex triggers, document the `badr` service, free up disk space, and schedule patching and a reboot.