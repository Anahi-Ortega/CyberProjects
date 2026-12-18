# Neighbourhood Watch
## Brief
The lights flicker once, twice, then Wareville disappears into darkness.

McSkidy's Security Operations Centre (SOC) stays online on its backup generator. On her screens the bank, hospital and school have all stopped reporting, while the Grid Training Centre shows a single alert.

She cannot walk to every computer in town, and she does not need to, because every device, application and security tool keeps records of what it does. The SOC brings those records together in one place, where a single analyst can watch the whole town from one desk, and that idea is our starting point tonight.

### Goals
- Identify the source and destination in a simple network record.
- Weigh an alert against its supporting context.
- Decide when suspicious activity should be escalated, and write a clear hand-off.

### Clues Provided
Wareville Watch lists approved destinations for GRID-TRAIN-01:

```
updates.wareville.local
soc.wareville.local
```

Maintenance schedule: daily generator status check at 08:05.

## Walkthrough
### Step 1: Begin the patrol
Wareville Watch opens on the SOC briefing, showing records streaming into the SIEM in real time.

![Briefing screen](../images/AoC-13/records.png)

### Step 2: Read a normal event
Before the investigation starts, Wareville Watch shows a baseline record to establish source and destination:

```
Time:        08:02
Source:      SCHOOL-LAPTOP-03
Destination: school.wareville.local
Action:      Allowed
```

The source is where the connection started; the destination is where it was going.

![Reading a normal event](../images/AoC-13/Events.png)

### Step 3: Review the generator alert
```
Time:         08:05
Source:       MCSKIDY-SOC
Destination:  HOUSE-GENERATOR
Alert:        Generator controller accessed
```

We check the maintenance schedule to confirm whether this could have been a legitimate connection. The posted schedule shows a daily generator status check at 08:05, which matches the time, source, and destination exactly. We close this alert as **expected activity**.

![Checking the generator alert against the schedule](../images/AoC-13/expected.png)

### Step 4: Investigate the blackout alert
The alert that arrived as the town lost power:

```
Alert:  Grid controller heartbeat lost
Asset:  GRID-TRAIN-01
Raised: 08:15
```

Here is the timeline of events on GRID-TRAIN-01:

| Time | Source | Destination | Result |
|---|---|---|---|
| 08:11 | GRID-TRAIN-01 | updates.wareville.local | Allowed |
| 08:12 | TBFC-LAPTOP-07 | GRID-TRAIN-01 | Test account sign-in |
| 08:13 | GRID-TRAIN-01 | 10.10.24.19 | Allowed (three connections) |
| 08:14 | GRID-TRAIN-01 | soc.wareville.local | Controller stopped sending its heartbeat |

The 08:12 test account sign-in isn't inherently irregular on a day with planned maintenance, but it doesn't tell us who was behind that laptop, so we look at the surrounding rows for context. The 08:11 connection went to the approved `updates.wareville.local`. The 08:13 connection, repeated three times, went to `10.10.24.19`, which is not on the approved destinations list. The heartbeat stopped at 08:14, immediately after.

![Investigating the blackout timeline](../images/AoC-13/blackout.png)

### Step 5: Pin the evidence and escalate
The unapproved destination at 08:13 and the lost heartbeat at 08:14 are the two entries that justify attention. We pin both and select **Escalate for Investigation**.

![Pinning evidence and escalating](../images/AoC-13/escalate.png)

None of the current evidence confirms who did this, how it was done, or whether anything was taken. It is a strong lead, not a confirmed incident, so escalation rather than a declared attack is the correct call.

### Step 6: Build the hand-off
| Field | Value |
|---|---|
| Affected asset | GRID-TRAIN-01 |
| Useful observation | It contacted an unapproved destination three times before its heartbeat stopped |
| Next action | Escalate for further investigation |

**Escalation note (Case W-1315):** GRID-TRAIN-01 contacted an unapproved destination three times before its heartbeat stopped. Escalate the alert for further investigation.

![Building the analyst hand-off](../images/AoC-13/handoff.png)

### Step 7: Complete the case
Submitting the hand-off closes the case. The SIEM had collected 2,481 records; narrowing that down to 4 events worth reading, 2 worth pinning, and 1 alert worth escalating reveals the flag (see your notes for the exact value).

![Case closed](../images/AoC-13/completed.png)

## Lessons Learned

1. **An alert is a question, not a verdict.** The generator alert and the blackout alert looked similarly serious on paper; only checking each one's context (the maintenance schedule vs. the approved destinations list) told us which was routine and which needed escalation.
2. **Context resolves most alerts without escalation.** A rule firing correctly isn't the same as something being wrong — the generator access was real and the rule was right to flag it, but the schedule showed it was expected.
3. **A pattern, not a single event, makes the case.** No individual row in the GRID-TRAIN-01 timeline proved anything by itself. It was the combination — an unapproved destination contacted repeatedly, immediately followed by the heartbeat stopping — that justified escalation.
4. **A hand-off separates observation from conclusion.** We could state plainly what happened (an unapproved connection, then a lost heartbeat) without claiming who did it or why. Leaving the unknown parts out is more honest than guessing.
5. **A lead is not an incident.** Until the cause is established, escalating for investigation is the correct action, not declaring a confirmed attack.