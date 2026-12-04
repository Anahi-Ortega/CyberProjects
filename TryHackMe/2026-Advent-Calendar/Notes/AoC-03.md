# Gone Phishing
## Home Alone in Wareville
McSkidy wakes up on December 1st, pours her coffee, and looks out of the window. Something is wrong. The street outside her house is empty. Not quiet-morning empty, but nobody-anywhere empty. No cars, no neighbors scraping frost off windshields, no lights in the houses across the road. The whole of Wareville looks like everyone packed up and left in the night.

Then her SOC hall starts screaming.

### A Deserted Town
McSkidy runs the security operations center for TBFC, whose headquarters sit on `wareville.thm`. 

### One Email, One Empty Town
Here is the part worth sitting with for a moment. This was not a break-in. Nobody smashed a firewall or cracked a password to empty Wareville. There was no clever piece of code that forced anyone out of their home. There was just a message, and a town full of ordinary people who trusted it.

That message was a phishing email, and phishing is the reason we are here. It is not a problem that only lands on giant corporations or important people. It arrives in the inboxes of regular people going about a normal day, and it works precisely because those people are busy, trusting, and human.

### Learning Objectives
Over the next few tasks, we will learn what phishing actually is, why it fools almost everyone it reaches, and how to spot it with nothing more than your own eyes. By the end, you will sit in McSkidy's chair and work the very inbox that emptied the town.

But first, one question. *How could a single email convince an entire town, every last resident, to pack up and leave? That is exactly where we begin in the next task.*

Click the You've won a prize! button at the top of this task. Does this email appear legitimate?
### Section Questions 

## Why Phishing Works

### Phishing Is Persuasion, Not Hacking
Phishing defeats a busy, trusting human. That makes phishing a form of social engineering, the art of manipulating people rather than machines. The attacker targets human judgemnt. 

### The Levers That Moved a Whole Town
The Wareville email utilized the three psychological levers: 
- Authority: claimed to come from the employer
- Tempting offer: a generaous and unexpected gift (or in warevilles case, a vacation) makes us want the message to be true
- Urgency: pressuring people to take quick action instead of pausing to check

### Why Scale No Longer Gives It Away
AI makes it easier to generate thousands of unique and personalized messages quickly. It has also erased the messy or broken english we may have identified previously. 

Campaigns follow this lifecycle: 
1) Pick the target - an org, team, or individual
2) Build the bait - craft the email and incorporate the 3 levers
3) Send it out - send from a lookalike account 
4) The hook - everyone interacts or the message's payload is delivered
5) The payoff - access to the network, credentials captured, or other goal achieved 

While there are tools and scanners that can help with email detection. Phishing emails crafted with the help of AI make it easier to get past these. These leaves humans as the last line of defense. 


### Section Questions: 
Phishing tricks a person into acting rather than breaking into software. What is the general category of attack this makes it? **social engineering**

The Wareville email pushes readers to act before the offer disappears. Which persuasion lever does that time pressure create? **urgency**

The Google and Facebook fraud reached the staff who paid the invoices, never the security teams. Phishing therefore targets ______ rather than machines?

**humans, people**

## Reading the Red Flags
### From Persuasion Levers to Red Flags
There are five red flags you can account for in phishing attempts: 
1) Real sender versus display name - check the real address behind a display name  
2) Lookalike domains - take a careful look at domains and ensure that characters are truly what they look like
3) Masked links - embedded links can take you anywhere, take a second to confirm where the link is sending you before clicking on it
4) Urgency and pressure - Real organizations rarely demand quick thinking and immediate response or action
5) Generic greetings - while not full proof, a generic greeting can signal that the message was sent to many people. a personalized message with your name is possible today with the help of AI

### Checking a Link Before You Click
The single most helpful habit is hovering over a link and reading the true domain before you ever visit the site. On a phone you can long press on a link to view the same information.

If this differs from what you expect, follow up, confirm through a second channel and refer to a trusted person.

### Section Questions: 
On a desktop, what action lets you preview a link's true destination without clicking it? **hover**


An email's display name reads TBFC HR, but the real address ends in @wareviIle.thm with a capital I (I) where the lowercase l (l) should be used instead. What kind of deceptive domain is this? **lookalike domain**


You get an unexpected, urgent request that claims to be from your employer. Before acting, you should confirm it through a separate, known-good route. What is this route called? **seccond channel**


## The Verdict 
Open the Wareville inbox linked at the top of this task. You will work through a stack of messages, each one landing in front of you the way it landed in front of every person who left.

Then make the call: real or phishing.

Some phishing arrives from a real, correct address, because the sender's own mailbox was stolen first, so an unexpected request still needs a second channel even when the sender and the link both check out. Judge the sender and the destination, not the mood.

Verify the source, verify the destination, then verify the request, and when anything fails that check, do not click. Report it and confirm through a second channel you already trust.

FLAG: THM{wareville_mcskidy_last_line_of_defense}

