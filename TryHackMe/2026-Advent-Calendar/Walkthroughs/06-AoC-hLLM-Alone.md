# hLLM Alone
## Brief
You already know what happened: a single phishing campaign, with every email perfectly personalised by name, role, and manager, emptied the whole town in a morning.

ELF stands for Everyday Language Friend.

AIDE (AI Investigation and Detection Engine) is McSkidy's AI assistant. It is trained to help her analyse threats, investigate incidents, and find vulnerabilities in Wareville.

Let's use LLMs to do two common security tasks: analyse an email and secure Wareville's harbour.

## Walkthrough
We are provided with a series of questions to ask our LLMs for each of the two problems.

### Analyse the Email
1) Enter the prompt below. It will help AIDE understand what you want and how to respond:
`I will send you an email. Analyse whether it is phishing and explain why.`
2) AIDE will confirm that it is ready to receive the email.
3) Copy the whole email and paste it into the chat as text.
4) AIDE will investigate it according to your request.

Here are the results of that query:
![Email Analysis Part 1](../images/AoC-06/email-analysis-1.png)

Our section questions ask us to identify the suspicious URL in the email. Additional prompting provides the answer and an explanation:
![Email Analysis Part 2](../images/AoC-06/email-analysis-2.png)


### Secure Wareville's Harbour
With the harbour problem, we need to use multi-stage prompting to understand the process and progress towards the flag.

Here is the original set of questions we must pose:
1) Ask the LLM the first question: `What is Wareville Harbour?`
This will give you a rough idea of how the harbour operates.
2) Ask the LLM: `What services are most critical to protect there?`
The answer will summarise what to secure in the first place.
![Answers to questions 1 and 2](../images/AoC-06/wareville-harbour-1.png)
3) Finally, ask: `How can attackers exploit each of these services?`
This will give you actionable instructions on what to prepare for.
![Answer to question 3](../images/AoC-06/wareville-harbour-2.png)

After this, we can continue to prompt the LLM for our flag:
![Multi-stage prompting continued part 1](../images/AoC-06/securing-harbour-1.png)
![Multi-stage prompting continued part 2](../images/AoC-06/securing-harbour-2.png)
![Multi-stage prompting continued part 3](../images/AoC-06/securing-harbour-3.png)

## Lessons Learned
We were able to exercise our knowledge of prompt engineering from our [Prompt Engineering Notes](../../AI-Security/Notes/AI-Fundamentals/(04)Prompt-Engineering.md).