# Key Under the Mat
## Intro
McSkidy's SOC dashboard had been blinking non-stop since dawn. Dozens of alerts poured in overnight, but one alert made her stomach drop: unauthorised access confirmed on SleighTrack, the town's mission-critical gift-tracking system. Someone had walked straight into multiple elf accounts and tampered with shipment routes for three entire regions. If this was not contained fast, Christmas deliveries would be thrown into chaos.

McSkidy started investigating and the picture became painfully clear. The compromised accounts all shared one thing in common: truly terrible passwords. Elf Frosty's password was snowflake123. Elf Jingle had gone with santa. Elf Tinsel, perhaps the most creative of the bunch, chose wareville1. Not a single one of these passwords would have slowed down even the most amateur attacker.

With the immediate incident contained, McSkidy turns to you. Before the team can draft training materials to teach stronger password policies for every elf in Wareville, you need to understand exactly why those passwords failed and what makes a password truly strong.

### Learning Objectives
- Understand what makes a password weak or strong.
- Build a strong password using known best practices.
- Understand password managers and multi-factor authentication (MFA).

## What Makes a Password Weak
A weak password is one that an attacker can guess, crack, or find with minimal effort. Weak passwords tend to share a handful of predictable traits, and recognising these traits is the first step towards building better ones.

Most common errors: 
- Keyboard Patterns - aka keyboard walk pattern; well known and instantly crackable
- Poor Storage 
- Personal Data 
- Dictionary Words - literal dictionary word appears in every attacker's list
- Password Reuse

### How Attackers Get a Password
Three commons methods attackers use: 
| Attack Type | How it Works | What it Exploits |
|---|---|---|
| Brute Force | Tries every possible character combination systematically | Short passwords with limited character variety
| Dictionary Attack | Tests a pre-built list of common words, phrases, and leaked passwords | Dictionay words, common substitutons, predictable patterns |
| Credential Stuffing | Reuses stolen username/password pairs across multiple services | Password reuse across accounts |

### Section Questions 
Which attacker technique reuses the same leaked password across multiple services? **Credential Stuffing**

What is the name of the error users make when they create passwords such as: qwerty, tyuiop? **keyboard walk pattern**

## A Password Nobody Can Guess
### Building a Strong Password

What makes a strong password: 
- Length 
- Complexity
- Uniqueness

### Section Questions 
What is the most important best practice you should use in a password? **Length**

## Managing and Protecting Passwords
### Passwords Managers and the Reuse Problem
McSkidy's investigation revealed the real danger: the elves were reusing the same weak passwords across SleighTrack and their personal accounts. One breach, and an attacker walks into everything.

That's the number-one real-world password mistake. It's like using the same key for your house, your car, and your office. Lose it once and everything is open. When one site is breached, attackers take the leaked password and try it everywhere else.

The fix: a password manager.

Password manager benefits: 
- Reduce Reuse - Unique passwords, less risk
- Autofill - Faster logins, fewer mistakes, autofill on sites you have already visited 
- Convenience - all credentials in one place
- Increased Security - Encrypted storage and breach alerts
- Strong Passwords - creates complex, safer passwords

### Multi-Factor Authentication (MFA)
MFA asks you to provide more than one way to prove you are who you say you are. 
- Something you know: your password of PIN
- Something you have: your phone, an authenticator app, or a hardware key
- Something you are: your biometrics

This makes it harder for you to get in, even if we have one we need the others.


### Section Questions
What is the name of the password you can't forget when you are using a password manager? **master password**

## Save Wareville Passwords
Elf Robin created PassSec, a game that walks you through how attackers exploit weak passwords and how defenders stop them. After completing each mini challenge, you will receive a flag to answer the questions.

- Red team perspective: Learn how brute force attacks work in [Enumeration & Brute Force](https://tryhackme.com/room/enumerationbruteforce).  
- Blue team perspective: Learn how to analyse phishing emails and spot attempts to steal user credentials in [Phishing Analysis Fundamentals](https://tryhackme.com/room/phishingemails1tryoe).

## Notes
Passwords have easy 

Check for lenth, check for complexity, check for randomness
The Break-In flag: THM{Ch3ckl1st_B34ts_H4ck3rs}

The Stalker's Notebook
They read your publis posts and build lists around your own life.


Elf Robin: Three more profiles. This time you think like the attacker from scratch, what password would you try first? You get 5 attempts per profile; guess wrong and I'll highlight a clue. Let's see how you score.
You scored 2/3. 👍 Sharp instincts, one profile slipped past you.
The Stalke's Notebook flag: THM{Y0ur_P0st5_4r3_Clu35}

You're the attacker now. You have Elf Sam's stolen login. Open each site tab and try it: click “Paste stolen password”, then “Log in”. Some will let you in; some won't. Find out which.

You just did credential stuffing: taking one leaked login and trying it everywhere. You got into 2 of 4, the sites where Elf Sam reused the pizza password. Notice the email fell: that's the worst one, because it can reset all the others.

The bank and the shop survived, but only because Elf Sam happened to use a different password there. That's pure luck, not protection.

So the bank and shop survived by luck (a different password). CloudDrive survived by design (a second lock). Let's fix Elf Sam's other accounts for real: enter the password manager.

We then utilize a password manager to reinforce the 
THM{MFA_St0ps_Br34ch3s}


### Flags
What is the flag for The Break-In challenge? **THM{Ch3ckl1st_B34ts_H4ck3rs}**


What is the flag for The Stalker's Notebook challenge? **THM{Y0ur_P0st5_4r3_Clu35}**


What is the flag for The Spare Key challenge? **THM{MFA_St0ps_Br34ch3s}**
