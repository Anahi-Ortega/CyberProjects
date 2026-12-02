# Who's Home?

## The Brief

### Goals

Your job is to find the account that shouldn't be there.

### Clues Provided

The workstation runs ElfOS, which works just like Windows and uses the same Event IDs.

Two Event IDs are worth noting:

- `4720`: A user account was created.
- `4624`: An account successfully logged in.

## Walkthrough

We launch the machine through TryHackMe and are logged in using McSkidy's admin account. The machine's home screen includes shortcuts to `Local Users and Groups` and `Event Viewer`.

We can open `Local Users and Groups` to review which users currently have administrative access.

![Admin Access](../images/AoC-01/admins.png)

```
Members:
Administrator
betti_user
McSkidy_Admin
vihari
```

We now want to double-check whether any of these administrative users accessed the system overnight, which is when our systems were attacked. To investigate this, we need to review the `Event Viewer` logs and look for Event ID `4624`, which signifies a successful login.

The `Event Viewer` shows us three logins on the night of the attack.

![Logged Log Ins](../images/AoC-01/logged-logon.png)

Here are the details of those logons:

```
Audit Success    01/12/2026 03:12:47    ElfOS-Security-Auditing    4624    Logon
An account was successfully logged on.

Logon Information:
    Logon Type:        10 (Remote)

New Logon:
    Account Name:      betti_user


Audit Success    01/12/2026 02:00:03    ElfOS-Security-Auditing    4624    Logon
An account was successfully logged on.

Logon Information:
    Logon Type:        5 (Service)

New Logon:
    Account Name:      svc_backup


Audit Success    30/11/2026 22:15:31    ElfOS-Security-Auditing    4624    Logon
An account was successfully logged on.

Logon Information:
    Logon Type:        10 (Remote)

New Logon:
    Account Name:      vihari
```

This leaves us with three leads that we need to investigate.

We can interact with the other shortcuts on the machine's home screen to look for clues that might provide additional context or explain legitimate reasons for after-hours activity.

Our first clue is in the email inbox, where we find confirmation that vihari's late-night activity was expected.

![Vihari Alibi](../images/AoC-01/vihari-alibi.png)

We then find confirmation that the `svc_backup` activity taking place at 2:00 AM was also expected.

![svc Alibi](../images/AoC-01/svc-alibi.png)

We can take one last look at the `Event Viewer` and use Event ID `4720` to determine when the `betti_user` account was created.

We discover that this account was created after hours on the night of the attack, further suggesting malicious intent.

![Betti Created](../images/AoC-01/event-2.png)

Now that we have identified the suspected malicious user, we should disable their account to prevent any additional access attempts using that account.

![Disable Betti](../images/AoC-01/disable-betti.png)

After disabling the correct account, we are presented with the flag for this challenge.

## Lessons Learned

This was a fun refresher on using Event Viewer and reviewing access controls within Windows (or ElfOS). This lab also presented and explained the difference in `4720` and  `4624` event IDs. 

Additional images are available within [/images/AoC-01](../images/AoC-01/).