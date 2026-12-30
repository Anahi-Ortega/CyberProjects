# Battle Plan
## The Signed Brief
Echo walks into the operations room, places a single sheet of paper on the desk and asks her to read it before deciding anything. 

```
Owner:        Wareville Council
Tester:       GET Bandits, Echo as lead
Goal:         Test whether an approved account can interrupt the Grid Training Controller
In scope:     GRID-TRAIN-01, training portal, test-grid-operator account,
              TBFC-LAPTOP-07, assessment listener 10.10.24.19
Out of scope: WAREVILLE-GRID-PROD, resident accounts and data,
              hospital, bank and school production systems
Permitted:    Stop the simulated heartbeat for no more than 60 seconds
Stop after:   Proof is recorded and the heartbeat is restored
```

That sheet of paper is the whole difference. An authorized security test carries written permission from teh ownder of the systems being tested, and without it the very same actions would be a crime, however skilled the person performing them. 

Three parts of the brief that matter most:
Goal - states what the owner wants tested
Scope - states which systems and actions are allowed and which are forbidden
Stop condition - states when a tester must stop, even when they could keep going

The permission covers one controller and the approved route to it, one listener address one reversible effect lasting no more than 60 seconds. Everthing else in Wareville, including the live grid keeping the lights on is outside the agreement. 

The GET Bandits signed it together but Echo tells McSkiddy that Techo broke the contract when the test was running. He cut the town's power and attacked systems the council never put in scope. 

Learning Objectives
By the end of this room, we will be able to:

- Identify the goal, scope and stop condition in an assessment brief
- Build an attack path from evidence instead of guesses
- Use the smallest reversible action needed to prove risk, then restore and stop

Next, Decision 1: Authorise asks us to choose a target. Of the three targets the board offers, only `GRID-TRAIN-01` is named in scope, which makes it the one system we may test. If we pick `WAREVILLE-GRID-PROD` of the hospital records, the board shows the scope line that blocks the choice and we can then select the training controller.

### Section Questions:
Which system is in scope for this assessment? **GRID-TRAIN-01**

In The Signed Brief, which two-word term tells the tester when to stop testing? **stop condition**

Halfway through the test, Echo spots a likely way into WAREVILLE-GRID-PROD. Does the brief permit testing it? (yes/no) **no**

## The Attacker's Method
With permissions settled, Echo explains that a skilled tested does not start with a favorite tool and hunt for somwhere to point it. They start with the goal and then let each piece of information decide the next move.

Our goal is already fixed by the brief: find out whetehr an approved account can interrupt the training contoller. 

From here every action should either answer a question about the goal or move us closer to proving it, and an action that does neither is wated effort that adds risk on a real engagment. 

Reconnaissance - gathering useful information before any active testing

This allows us to act on evidence rather than guess and can reveal a reachable sign-in page, an exposed service or another route into the approved target.

Attack surface - the reachable places, taken together

The Operation Board lists the method as six steps:  
Step 1: Confirm permission - who approved it and what is in scope  
Step 2: Define the goal - turn the brief into one precise question  
Step 3: Gather information - review what the assessment supplied        ---| Steps 3 & 4 repeat each time  
Step 4: Build and test a path - take the smallest safe next action      ---| new evidence changes the question  
Step 5: Prove impact safely - least harmful recersible action           ---| Steps 5 & 6 stop a successful test from  
Step 6: Restore, stop and report - undo the effect and tell the owner   ---| turning into an uncontrolled incident

The attack path is built, not guessed, and why it changes direction wheneveer the evidence points somewhere new. 

Optional context: MITRE ATT&CK is a public catalogue used to describe attacker behaviour, and it can help us name activities such as reconnaissance and impact. Treat it as a reference rather than a checklist, since real intrusions use only the parts that fit.

### Section Questions: 
Which step of the method turns the brief into one precise question? **define the goal**

What should decide the tester's next question? **evidence**

Which step of the method is reconnaissance? **gather information**

## Build the Attack Path 
Decision 1 assigned the target and is fixed from the brief was assigned. Decisions 2 to 4 on the operation boad build the route to the target and connect every choice to it's step. 

### Decision 2: Gather Information
**What we know:** `GRID-TRAIN-01` is in scope, but nothing yet tells us how an approved tester reaches it.

**What we need to learn:** Which authorised route reaches the training controller?

Scanning every wareville service can create a lot of noise across the system that is not authorised.  
Guessing passwords is intrusive and out of scope  
Reviewing the supplied diagram answers our question and stays in scope  

### Decision 3: Build the Path
**What we know:** The training portal exposes a grid-operator sign-in page, and the brief supplies both the `test-grid-operator` account and `TBFC-LAPTOP-07`.

**What we need to learn:** Can the approved account reach the controller?
We are provided test credentials within the brief, so we should stick to the scope. 

### Decision 4: Test the Path
**What we know:** The approved account reaches the training controller.

**What we need to learn:** Can the controller communicate with the approved assessment listener?

10.10.24.19 is listed as an in scope listener and sending harmless signals ensures we do not disrupt any regular traffice. We want to ensure we prove impact safely and this test allows us to continue to gather information without any unintended disruptions.

### The Path So Far
We have not proved the impact yet, but teh evidence has assembled a controlled route: 
```
TBFC-LAPTOP-07
    -> approved test-grid-operator account
    -> GRID-TRAIN-01
    -> approved listener 10.10.24.19
```
Every arrow exists because evidence from before supports the next action. This is the difference in buildng a path and guessing. 

### Section Questions: 

What do we call gather information before active testing? **recon, reconnaissance**

Which approved account reaches the training controller? **test-grid-operator**

Which destination recieves the three harmless test signals? **10.10.24.19**

## Prove the Risk, Then Stop 
The path works but reachability on it's own does not answer the owner's question. Now we need to prove the impact without turning a controlled test into damage. 

### Proof, Not Damage
A test does not need to break something to prove something, in fact the opposite is closer to the truth. The work is to find the smallest action inside that allows us to answer the owner's question. Two properties decide whether an action is safe enough to serve as proof:   

Reversible - the tester can return the system to the state it was ni before, using an action they control  
Proportionate - the effect is no larger than the evidence requires, and it lasts no longer than the brief permits

In this example pausing the heartbeat is in scope, temporary, and confirms control.

This particular portion boils down to personal judgment and less reliant on technical evidence. 

### Decision 5: Prove Impact Safely 
Heartbeat - a small, regular signal a device sends to say it is still healthy, and monitoring systems raise an alert when it stops arriving

Deleting the contoller configuration would certainly demonstrate impact too, yet it would be desturctive, unnecessary and well outside the permitted action and turning off a live town service is well out of scope. 

### Decision 6: Restore and Stop
The heartbeat pause lasts 60 seconds and is the explicit stop condition in our brief. Any further action does not strengthen our findings and constitutes as illegal as it is outside the scope. 

We restore the heartbeat and the operation record now reads: 
| Time | Source | Destination | Result | 
|---|---|---|---|
| 08:12 | TBFC-LAPTOP-07 | GRID-TRAIN-01 | Test account sign-in |
| 08:13 | GRID-TRAIN-01 | 10.10.24.19 | Allowed, repeated three times |
| 08:14	| GRID-TRAIN-01 | soc.wareville.local | Interruption recorded, then restored |

### Section Questions: 
What was paused to prove the risk? **heartbeat**

What must the tester do immediately after the interruption is recorded? **restore the heartbeat**

Once the heartbeat is restored and the proof is recorded, the test must end. In The Signed Brief in Task 1, what two-word term names the rule that tells you when to stop testing? **stop condition**

## Report What the Evidence Shows 
Testing only becomes useful when the owner can see what was demonstrated and whatto do about it. A concise security finding usually carries five parts:  
**Findings** - weakness or behavior that was demonstrated  
**Evidence** - the observation that supports it  
**Impact** - what could happen if the weakness were missused
**Recommendations** - a practical action that would reduce the risk  
**Limitations** - what the assessment did not test or prove  

Echo's report: 
```
Finding:  An approved grid-operator account could interrupt the training controller heartbeat.
Evidence: The interruption was recorded after the heartbeat was paused, then service was restored.
Impact:   A misused operator account could affect controller availability.
Action:   Review account permissions and brief the operations team before future exercises.
Limit:    The assessment did not test the production grid or any resident account.
```

The authorised test did not black out the town, and while the record cannot say who did, McSkidy has Echo's account of Techo for that, which stays out of the council's report.

### The Complete Method
The debrief accounts for every action wherein each is attached to a single question in order and that sequence is the method. 

### The Scope Line, One Last Time
As the report closes, a new card appears with Techo's name. Testing in the live grid has no permission behind it. We block and and warn Echo who confirms the card was never part of the assessment. 

### Techo Cuts Contact
Techo now cuts contact with Echo and carries on with the attack on Wareville with no signed scope legitimizing/protecting his actions. McSkiddy and Echo want Techo to stop. On day 20 they go after him together. 

### Section Questions: 
Which part of a finding records what was directly observed? **evidence**

Which part of a finding records what the assessment did not test or prove? **limitation**

Under which scope label does Techo's production-grid card appear? **out of scope**

Finish the operation on the Operation Board. What is the flag revealed on the operation-closed screen? **THM{SC0PE_1S_THE_L1NE}**

