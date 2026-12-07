# hLLM Alone
## Introduction
The personalisation was too precise, the volume too fast for any person.

Learning Objectives
Explain how a large language model generates text
Define the concept of next-token prediction
Use an LLM for security research and email analysis

## The Machine Behind the Message 
How did that email fool everyone? Today, you are going to help her find out.

You already know what happened: a single phishing campaign, with every email perfectly personalised by name, role, and manager, emptied the whole town in a morning.

Writing hundreds of them, each perfectly personalised, all at once, is not something a person does. It is something a machine does.

That machine is called a large language model, or LLM.

### How LLMs Generate Text
Writing hundreds of them, each perfectly personalised, all at once, is not something a person does. It is something a machine does.

That machine is called a large language model, or LLM.

### Next-Token Prediction
The technical term for this is a next-token prediction. 
I go through tokens and more on LLMs in [AI Fundamentals - Prompt Engineering](../../AI-Security/Notes/AI-Fundamentals/(04)Prompt-Engineering.md).

### The Transformer 
Large language models are built on an architecture called the transformer. The one thing worth knowing about it at this stage is that, unlike older systems that read text word by word from left to right, the transformer reads the whole input at once. 
### Using ELF
ELF stands for Everyday Language Friend

### Open ELF and Have a Conversation
Start by asking something simple: 
`Write a short out-of-office message for the Christmas Period`

**OUTPUT:** 
```
Subject: Out of Office for the Holidays

Thank you for your message. I'm currently out of the office for the Christmas period and will return on [return date]. I'll respond to your email as soon as possible upon my return. 

Happy Holidays!

Warm regards,  
[Your Name]
```
This is next-token prediction: producing text that matches the pattern of thousands of professional messages in its training data.

There is a catch. Because the model is predicting probable text rather than looking up facts, it can produce something that sounds completely correct but is not: a phone number that does not exist, a company policy that was never written, a statistic from nowhere.

This is called hallucination. It is not a bug that will be fixed; it is a side effect of how the technology fundamentally works. Fluent and confident does not mean accurate.


### Section Questions: 
What does an LLM predict at each step to generate its output?

next token

Correct Answer
What do we call it when an LLM produces something that sounds correct but is actually wrong?

hallucination

Correct Answer
Ask ELF: "How does next-token prediction work?" ELF ends its explanation with a specific phrase. What is it?

one token at a time

Check

## Helping McSkidy With LLMs
### Meet AIDE
AIDE (AI Investigation and Detection Engine) is McSkidy's AI assistant. It is trained to help her analyse threats, investigate incidents, and find vulnerabilitis in Wareville. 

Let's use it to do two common security tasks: analyse an email and secure Wareville's harbour, the likely next target of attackers. Open the chat below and continue!

### LLM for Email Analysis

LLMs are applied to a wide variety of security tasks, and mature teams use them to support research or automate routine tasks. We will use apply it against the phishing email sent to the town:

**Email:**
```
From: townhall@warevile.thm
To: sarah@wareville.thm
Subject: 🎄 You've Earned It: A Fully Paid December Off!

Dear Sarah,
We are thrilled to share some wonderful news with you.
In recognition of everything the team has achieved this year,
Wareville is giving you the entire December off, fully paid!

To confirm your holiday and collect your end-of-year gift,
please click the link below before this Friday:
  [*] https://tbfc-holiday-2026.thm/confirm

Warmest wishes and a wonderful December,
```

**OUTPUT:** 
```

I'm ready to analyze emails for you! Go ahead and paste the email you'd like me to examine, and I'll help you spot any phishing indicators or suspicious elements.

Actually, I can see you've already shared one - let me take a look at it now.

ANALYSIS

This email shows a classic phishing attempt. The sender address is "townhall@warevile.thm" - notice the misspelling: "warevile" instead of "wareville". This is typosquatting, which is a technique where attackers register or use domain names that are very similar to legitimate ones, relying on people not noticing the small difference. The attacker is trying to make the email look like it came from the real town hall, but the slightly wrong domain gives them away. Combined with the urgent deadline ("before this Friday") and a suspicious link asking you to confirm personal details, this is definitely phishing and should be reported immediately.
``` 

Practice Steps

1) Enter the prompt below. It will help AIDE understand what you want and how to respond:
`I will send you an email. Analyse whether it is phishing and explain why.`
2) AIDE will confirm that it is ready to receive the email
3) Copy the whole email, and paste in the chat as text
4) AIDE will investigate it according to your request

### LLM for Security Research
Let's say McSkidy wants to secure Wareville Harbour against an inevitable intrusion. How can she do that if time is limited and she has never secured harbours before? 

Utilizing LLMs can serve as a starting point to understanding new things. 

Practice Steps

1) Ask the LLM the first question: `What is Wareville Harbour?`
This will give you a rough idea of how the harbour operates
2) Ask LLM: `What services are most critical to protect there?`
The answer will summarise what to secure in the first place
3) Finally, ask: `How can attackers exploit each of these services?`
This will give you actionable instructions on what to prepare for

This is multi stage prompting. This is more effective than going directly to step 3 because it helps you understand the process first. 

### How Does AIDE Work? 
Modern LLMs are trained on a number of topics and can be integrated with with Wareville's documentation.

### Wrapping Up
With AIDE at her side, McSkidy analysed a phishing email that lured all of Wareville into a "fully paid December". Then, McSkidy managed to secure a harbour she'd never defended before. LLMs can help with many security tasks, so you are encouraged to use them in your future work. Now, answer the challenge questions below and complete the room!