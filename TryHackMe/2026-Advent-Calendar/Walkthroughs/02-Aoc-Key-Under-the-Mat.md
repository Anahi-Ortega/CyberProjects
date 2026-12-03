# Key Under the Mat

## Brief

Elf Robin created PassSec, a game that walks you through how attackers exploit weak passwords and how defenders can protect against these attacks.

### Goals

After completing each mini-challenge, you will receive a flag to use when answering the challenge questions.

### Clues Provided

None outside of the educational content.

## Walkthrough

The three mini-games are presented through an interactive website where no external technical tools or techniques are required.

Throughout these mini-challenges, we explore specific password security concepts and test our understanding through interactive exercises.

### The Break-In

Identify which password characteristics make an account susceptible to attacks.

![Break-In 01](../images/AoC-02/The-Break-In-01.png)

![Break-In 02](../images/AoC-02/The-Break-In-02.png)

![Break-In 03](../images/AoC-02/The-Break-In-03.png)

We then review a list of 20 passwords to determine whether they possess the characteristics of strong passwords and are resistant to cracking attempts.

**Results:**  
![Score](../images/AoC-02/score.png)


**Flag:** `THM{Ch3ckl1st_B34ts_H4ck3rs}`

### The Stalker's Notebook

We practice OSINT techniques to develop password lists and guess fictional passwords using information gathered about potential targets.

![Stalker's Notebook 01](../images/AoC-02/Stalker-01.png)

![Stalker's Notebook 02](../images/AoC-02/Stalker-04.png)

![Stalker's Notebook 03](../images/AoC-02/Stalker-05.png)

![Stalker's Notebook 04](../images/AoC-02/Stalker-06.png)

![Stalker's Notebook 05](../images/AoC-02/Stalker-07.png)

**Results:** 2/3 Guessed correctly

**Flag:** `THM{Y0ur_P0st5_4r3_Clu35}`

### The Spare Key

We attempt credential stuffing against fictional websites using fictional credentials to demonstrate how attackers can exploit reused passwords to gain access to additional websites and resources.

![Spare Key 01](../images/AoC-02/Spare-Key-01.png)

We repeat the exercise against a website that has implemented multi-factor authentication (MFA) to demonstrate how this additional security measure helps protect against credential stuffing attacks.

![Spare Key 02](../images/AoC-02/Spare-Key-02.png)

**Results:** 2/4 of the websites that had no MFA requirements were susceptible to our credential stuffing attack. One additional website had MFA and while the password was correct, we were not able to enter the site due to the MFA requirement. 

**Flag:** `THM{MFA_St0ps_Br34ch3s}`

## Lessons Learned

Creating a strong password requires length, complexity, and uniqueness. Pairing strong passwords with multi-factor authentication (MFA) provides an additional layer of security and helps prevent unauthorized account access.

This challenge also demonstrated how seemingly harmless information shared publicly can be used in OSINT investigations to develop targeted password lists. Additionally, credential stuffing highlights the risks associated with reusing passwords across multiple websites and services.