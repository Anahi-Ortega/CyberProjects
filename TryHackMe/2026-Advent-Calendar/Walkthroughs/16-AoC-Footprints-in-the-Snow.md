# Footprints in the Snow

## Brief

McSkidy now has access to the compromised server logs. She needs to determine exactly what happened: where the attack came from, which account was targeted, and whether the GET Bandits successfully logged in.

Open the authentication logs and investigate the SSH activity in the `/var/log/auth.log.1` file. Look for repeated failed attempts, identify suspicious IP addresses, and find the successful login that reveals whether the attackers reached the system.

### Goals

- Recognise brute-force activity inside authentication logs.

### Clues Provided

We need to investigate `auth.log.1` in `/var/log`.

## Walkthrough

### Step 1: Connect to the compromised host

We launch the vulnerable machine, open a terminal, and SSH into the affected device:

```bash
ssh analyst@MACHINE_IP
```

When prompted, we type `yes` to accept the host key and enter the password.

![SSH into machine](../images/AoC-16/ssh-in.png)

### Step 2: Review the authentication log

Once connected, we navigate to the log directory:

```bash
cd /var/log
```

With `auth.log.1` in place, we pull the two lines that matter most:

```bash
grep "Accepted password" /var/log/auth.log.1

grep "Failed password" /var/log/auth.log.1
```

![grep output](../images/AoC-16/brute-proof.png)

The ratio of failed attempts to successful logins is alarming on its own, but two other details confirm it: every attempt comes from a single IP address, `192.168.130.54`, and the failed attempts run into the hundreds. Together, these are the signature of a brute-force attack.

### Step 3: Identify the targeted usernames

```bash
grep "invalid user" /var/log/auth.log.1
```

This shows two more usernames tested against the server, `it-admin` and `it-backup`, neither of which exists on the system. Combined with the valid account seen in the accepted and failed password entries, `it-support`, that gives three usernames in total targeted by the attack, only one of which is real.

### Step 4: Confirm the compromise

Reviewing the `Accepted password` line from Step 2 against the matching `Failed password` entries for `it-support` shows the exact moment the brute force succeeded: the password guesses eventually landed on the correct one, and the attacker was granted a shell on the server.

## Lessons Learned

1. **Hundreds of failed logins from one IP is the signature, not a coincidence.** No single failed login is suspicious, but the volume, the repetition, and the single source together are what mark this as an attack rather than a user who mistyped a password.
2. **Invalid users are still useful evidence.** `it-admin` and `it-backup` never existed on the system, but seeing them tested tells us the attacker was guessing at usernames as well as passwords, not just targeting one known account.
3. **A successful login after many failures is the critical line.** It's the one entry that turns "an attack was attempted" into "the attack succeeded," and it's worth confirming explicitly rather than assuming from the failure count alone.
4. **Password authentication is only as strong as the password behind it.** The server itself wasn't misconfigured; the account was compromised because its password was guessable, which is the exact weakness SSH key authentication is designed to remove.