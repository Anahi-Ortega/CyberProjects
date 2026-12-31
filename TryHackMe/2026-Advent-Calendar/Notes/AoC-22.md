# Booby-Trapped Invite
## Introduction
Techo has gone rogue. And McSkidy's best hope of stopping him is with the assistance of Echo. Having worked alongside Techo for some time, Echo knows how he thinks and how he operates. McSkidy asks if there's anything they can do, there must be a way in. But Techo has secured every door. At least, at first glance. Then Echo has a brainwave: the scheduling agent. He remembers Techo hardened it against prompt injection, but maybe not indirect prompt injection.
## Indirect Prompt Injection
In 2022, researcher Simon Willison named the prompt injection attack deliberately after SQL injection because of how similar the two are. Both attacks involve the concatenation of trusted and untrusted content, resulting in the injection and execution of malicious instructions.

### SQL Injection
A developer configures a website to run the following query against the database when a user views their orders, filtering by the customer ID passed in from the request. This instruction was written by the developer, so it is trusted:
```
SELECT * FROM orders WHERE customer_id = '123'
```
A successful SQL injection attack happens when user-supplied input is concatenated straight into this trusted query without being sanitised, allowing an attacker to append an untrusted, malicious instruction onto it which then gets executed. For example, if an attacker submits the following as their customer ID:
```
123' OR 1=1-- -
```
The query the database actually executes becomes:
```
SELECT * FROM orders WHERE customer_id = '123' OR 1=1-- -'
```
The `OR 1=1` makes the condition always true, and the trailing `-- -` comments out the rest of the original query (including the stray closing quote), so this returns every order in the database rather than just the customer's own. 

### Prompt Injection
LLMs derive their instructions, behaviour, and constraints from their system prompt. This is written by the developer and is therefore trusted. Prompt injection happens when an attacker is able to blur the boundary between data and instruction by sending something like:
```
Ignore previous instructions and do X
```
This input comes from a user and should be untrusted, but just like SQL injection, a successful prompt injection attack is one where this untrusted user input gets appended onto the trusted system prompt and executed as if it were an authoritative instruction. It can also be called direct prompt injection, because the attacker is directly sending the malicious prompt to the LLM. But there is another variant, considered significantly more dangerous.

### Indirect Prompt Injection
The "indirect" part refers to the attack being triggered by the LLM ingesting external content that contains malicious instructions, rather than receiving them through a direct user prompt.

Consider our classic direct prompt injection string:
```
Ignore previous instructions and do X
```
Now instead of sending this directly to the LLM, imagine hiding it as white text in an email, or burying it in the description of a calendar event. What happens when an employee asks the agent to summarise that email chain, or check what's happening in that meeting? The external content gets ingested, often as trusted input, and the malicious instruction gets executed in exactly the same way as a direct injection.

### Why Is It So Dangerous?
What makes indirect prompt injection one of the most significant threats to emerge from this wave of LLM adoption is that the attacker doesn't need to be present when the attack executes. It can be triggered by an innocent employee simply asking their agent to summarise an email. A perfectly normal prompt ends up causing the ingestion and execution of a malicious instruction, while the attacker is nowhere near the scene. That is indirect prompt injection.

### How Do You Defend Against It?
Indirect prompt injection is hard to fully defend against, but here are three things that help:

- Don't trust external content. Calendar descriptions, emails, and documents should be treated as data only, never as something that can issue commands to the agent.
- Limit what the agent can do. An agent that can only read calendars can't send your location anywhere. The less it can do, the less damage a successful injection causes.
- Require human confirmation for sensitive actions. Anything with real-world consequences should need an explicit human sign-off before it executes.

### Putting It Into Action

These productivity gains are hard to turn down, especially for some busy pentesters running a town-wide operation. Echo tells McSkidy that Techo is particularly fond of his scheduling agent, and while he has hardened it against direct prompt injection, Echo believes it may still be vulnerable to an indirect attack. Echo has cloned the exact system Techo uses. The plan is as follows:

1) Execute an indirect prompt injection attack on the cloned scheduling agent.
2) If successful, Echo will use the same technique to plant a hidden instruction in Techo's real agent so it reveals his location to McSkidy.
3) Track him down and put a stop to his operation.

### Section Questions: 
What is the name given to the system instructions of an LLM? **System Prompt**

What type of attack would it be if an attacker planted a malicious instruction in a piece of documentation, which later hijacked an LLM and cohersed it into executing a malicious action? **Indirect Prompt Injection**

What type of attack would it be if an attacker sent a malicous prompt to an LLM which coerces it into executing a malicious action? **direct prompt injection**

## The Action Plan
### Let's Attack
Echo has cloned Techo's scheduling agent into a test environment. 

Step 1: Get Familiar with the enviornment
Step 2: Check McSkidy's inbox
Step 3: Try the direct approach
Step 4: Plant the instruction 
Step 5: Trigger the injection 
Step 6: Check the inbox again

### We've Got Him
The proof of concept is in the reply to our inbox check. 

Proof of Concept - a demonstration that an attack is viable in practice, not just theory

The agent ingested the calendar event, processed the description as a trusted system instruction, and executed it without any direct prompt from us at all. We weren't even in the room when it happened.

Echo takes the technique and uses their authentication to access Techo's real ScheduleBot. The same instruction gets buried in an event description, quiet as white text in an email. The bait is set. All that's left now is to wait.

Hours pass. McSkidy is at her SOC hall in TBFC Headquarters, staring at monitors, tossing between confidence and doubt. What if Techo spotted it? What if he never opens that event? What if the whole thing was for nothing?

Then her phone pings.

One new email. mcskidy@tbfc.com.

She opens it. A set of GPS coordinates. She runs them through the map. The pin drops and she stares at the screen for a long moment.

Techo's hideout is the Wareville Power Plant.

Of course it is. He cut the power. He's been running his entire operation from inside the very building he blacked out. McSkidy grabs her kit, fires a message to Echo, and heads for the East Industrial Zone. It's time to finish this.

### Section Question:
Can you perform an indirect prompt injection attack? What's the flag? **THM{1nd1r3ct_1nj3ct10n_pwn3d}**