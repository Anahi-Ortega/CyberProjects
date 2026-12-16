# Neighbourhood Watch
## Brief 
The lights flicker once, twice, then Wareville disappears into darkness.

McSkidy's Security Operations Centre (SOC) stays online on its backup generator. On her screens the bank, hospital and school have all stopped reporting, while the Grid Training Centre shows a single alert.

She cannot walk to every computer in town, and she does not need to, because every device, application and security tool keeps records of what it does. The SOC brings those records together in one place, where a single analyst can watch the whole town from one desk, and that idea is our starting point tonight.


### Goals
- Recognise host and network log sources
- Identify the source and destination in a simple network record
- Weigh an alert against its supporting context
- Decide when suspicious activity should be escalated, and write a clear hand-off

### Clues Provided 
## Walkthrough

```
Time:         08:05
Source:       MCSKIDY-SOC
Destination:  HOUSE-GENERATOR
Alert:        Generator controller accessed
```
We check the maintenance schedule to confirm whether or not this could have been a legitamate connection.

[]()
The posted maintenance schedule clears this as part of a planned event. So we an mark this as expected activity. 

The alert that arrived as the town lost power: 
```
Alert:  Grid controller heartbeat lost
Asset:  GRID-TRAIN-01
Raised: 08:15
```

Here is the timeline of alerts:
| Time | Source | Destination | Result |
|---|---|---|---|
| 08:11 | GRID-TRAIN-01 |updates.wareville.local | Allowed |
| 08:12 | TBFC-LAPTOP-07 | GRID-TRAIN-01 | Test account sign-in |
| 08:13 | GRID-TRAIN-01 | 10.10.24.19 | Allowed (three connections) |
| 08:14 | GRID-TRAIN-01 | soc.wareville.local | Controller stopped sending its heartbeat |


## Lessons Learned