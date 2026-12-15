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
