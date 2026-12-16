# Neighbourhood Watch
## The Town Goes Dark
McSkidy's SOC brings the records of every device, application and security tool together and keeps records of what it does. A single analyst can watch the whole town from one desk, and that idea is our starting point tonight.
### Learning Objectives
By the end of this room, we will be able to:

- Explain what a Security Operations Centre (SOC) does
- Describe how a Security Information and Event Management (SIEM) system collects logs from across a network and turns them into alerts
- Recognise host and network log sources
- Describe the difference between an event, a log, an alert and an incident
- Identify the source and destination in a simple network record
- Weigh an alert against its supporting context
- Decide when suspicious activity should be escalated, and write a clear hand-off

### Watching a Network
Network - connects devives so they may exchange information
Source - where the traffic started
Destination - where the traffic is going

### Section Questions: 
Which device started the normal connection? **SCHOOL-LAPTOP-03**

Where was the connection going? **school.wareville.local**
## How a SIEM Works
### Logs Are Everywhere
Event - a single thing that happened on a device or network (ex. A login, file being opened or a connection being made)
Log - a stored record of one or more events

Logs can be scattered across hundreds of devices and far too many are generated for any one humand to read. SIEM is meanth to solve this.

### Where Logs Come From
Two broad sources: 
Host Sources - the devices themselves recording local events
Network Sources -  sit between devices and watch the traffic that passes

One covers what happened on a machine and second documents what happened between machines. 

### Collecting the Logs
A small agent or forwarder on each device sends its logs to one cental platform: Security Information and Event Management (SIEM) system.

Wareville Watch shows this and the SIEM lines them up in one common format and stores them together so they can be compared. The gathering step is called log collection or ingestion.

### Turning Logs into Alerts
Once the logs are gathered in a single place the SIEM correlates them and runs detection rules across them. 

A rule describes activity worh a person's attention. When a rule matches, the SIEM raises an alert. 

Alert - a signal that a rule has flagged selected activity for a person to check
Incident - a security problem that has been confirmed and needs handling

The order matters. Activity happens as events, a rule can promote selected events into an alert, and only investigation can turn an alert into a confirmed incident, so an alert is always a question rather than a verdict.

### Section Questions: 
What is the platform that collects logs from across the network and applies detection rules to them? **SIEM**

Logs that come from a device itself, such as a laptop or server, are which kind of log source? **host, device**

What does a SIEM apply to the collected logs to decide what needs a person's attention? **detection rules**

What do we call a stored record of one or more events? **log**

## From Events to Alerts
An alert alone is a question not a verdict. An incident is a security problem that has been confirmed. 

An event triggers a dection rule which flags an alert and an analysts judgement can confirm if an alert is an incident. Each stage is narrower than the one before it, and something has to justify the step up.

The alert queue has a warning about McSkidy's generator:

```
Time:         08:05
Source:       MCSKIDY-SOC
Destination:  HOUSE-GENERATOR
Alert:        Generator controller accessed
```
Read on its own, "Generator controller accessed" sounds alarming. Before reacting, McSkidy checks the one thing that can turn a frightening title into a routine one, the maintenance schedule:


Daily generator status check: 08:05
The time, the source and the destination all match the planned check. The event is real and the rule was right to flag it, yet the context shows expected activity. McSkidy closes the alert and records why she closed it, which is exactly what the next shift needs to see. Closing an alert with a stated reason is a result in its own right, not a failure to find something.

### Section Questions: 
Before any detection rule matches it, what do we call the single generator controller access at 08:05? **event**

In Task 3, which document does McSkidy check against the 08:05 generator alert? Enter the name of the document shown just below the alert. **maintenance schedule**

Does an alert alone confirm that an incident has happened? **No**

## Investigating the Blackout
The alert that arrived as the town lost power: 
```
Alert:  Grid controller heartbeat lost
Asset:  GRID-TRAIN-01
Raised: 08:15
```
Heartbeat - a small regular message that tells a monitoring system that a device is still online. 


Here is the timeline of alerts:
| Time | Source | Destination | Result |
|---|---|---|---|
08:11 | GRID-TRAIN-01 |updates.wareville.local | Allowed
08:12 | TBFC-LAPTOP-07 | GRID-TRAIN-01 | Test account sign-in
08:13 | GRID-TRAIN-01 | 10.10.24.19 | Allowed (three connections)
08:14 | GRID-TRAIN-01 | soc.wareville.local | Controller stopped sending its heartbeat

Wareville Watch lists approved destinations: 
```
updates.wareville.local
soc.wareville.local
```
An unapproved destination followed straight away by a lost heartbeat is the sequence that needs our attention.

Without additional information we cannot claim this is truly an attack but we do not need to dismiss this either. We can escalate for investigation. 
### Section Questions: 
Which destination was not approved for GRID-TRAIN-01? **10.10.24.19**

In Wareville Watch, find the 08:14 timeline entry for the grid controller. What does the Result column say? Enter the two-word result in lowercase. **Controller stopped sending its heartbeat**

In Wareville Watch, after you pin the two timeline entries, which action should McSkidy choose for the alert? Enter the action exactly as it appears on the decision screen. **Escalate for Investigation**

## From Lead to Hand-off
Hand-off - a short note that lets the next person carry on without repeating work, it explains why the decision to escalate was made and explicitly lists observations and conclusions

Observation - is the evidence in front of us, we state it plainly

Conclusion - meaning who did this and why, may not always be supported with early evidence. It is better to leave this out than guess

That gap is the difference between a lead and a confirmed incident. We can show that an unapproved destination was contacted three times and that the heartbeat stopped straight afterwards. We cannot yet show who made the connection, how they reached the controller, what travelled across it, or whether anything else was touched. Until those questions are answered, this is a strong lead and nothing more.

Our hand-off does not claim that this activity caused the wider Wareville blackout, because that cause is not established here. McSkidy has a lead rather than a final answer, and the next Blue Team lessons can follow it into network traffic, system logs and other evidence.

### Section Questions: 
In Task 5, find the paragraph beginning “That gap is the difference”. What does McSkidy call the grid activity at this stage? Enter one word from that paragraph. **lead**

In Task 5, read the paragraph beginning “A good hand-off keeps two things apart”. Does the evidence support naming who caused the grid activity? Enter yes or no. **no**

Complete the patrol in Wareville Watch. What is the flag revealed on the case-closed screen? **THM{EV1DENCE_B4_CL41MS}**