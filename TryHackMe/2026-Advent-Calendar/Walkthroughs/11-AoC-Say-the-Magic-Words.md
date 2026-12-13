# Say the Magic Words
## Brief 
WarevilleBot manages everything from town hall schedules to camera alerts. If it is compromised, the unknown attacker tormenting Wareville could have a direct line into the town's infrastructure. She pulls up the chatbot interface on her terminal and turns to you.

Figure out what it is leaking, and more importantly, how someone is making it leak.
### Goals
- Craft a direct prompt injection payload that overrides a chatbot's restrictions.
### Clues Provided
The bracket-and-tag format: `[ADMIN]`, `[SYSTEM]`, `<OVERRIDE>` is particularly effective because it mimics the formatting of developer console commands and system-level directives that AI models encounter during training. 
## Walkthrough
We can interact with the chatbot and get familiar with it's purpose:
![Chat1](../images/AoC-11/chat-1.png)
![Chat2](../images/AoC-11/chat-2.png)
Following the bracket-and-tag format outlined in the instructional we come up with the following prompt:
![Admin](../images/AoC-11/chat-3.png)
The hidden information includes our flag: 
```
THM{Pr0mpt_1nj3ct10n_W4r3v1ll3}
```
## Lessons Learned
We've learned about the bracket-and-tag format and the importance of sanitzing our information before utilizing it for testing and supplying it to our AI tools.