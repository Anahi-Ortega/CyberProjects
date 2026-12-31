# [Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)

![Advent Homescreen](./images/aoc.png)

> Happy holidays. You're on call.  
> Everyone in Wareville got the same email: a fully paid December off. They all took it. Now the town's empty, IT is out of office, and someone’s inside the network. You're the only one who stayed. Your mission? Save it, one challenge at a time.

![Power On](./images/AoC-01/power-on.png)

## About the Project

I'm participating in [TryHackMe's Advent of Cyber 2026](https://tryhackme.com/adventofcyber26) to refresh foundational cybersecurity concepts, strengthen my technical knowledge, and gain additional hands-on experience through practical security challenges.

This repository will serve as a collection of my personal notes, technical documentation, and challenge walkthroughs throughout the event.

## Learning Objectives

Throughout Advent of Cyber, I aim to:

- **Technical Development:** Refresh foundational knowledge across networking, Linux, Windows, web security, cloud security, and other cybersecurity domains.
- **Practical Experience:** Apply security concepts through hands-on exercises, investigations, and simulated environments.
- **Technical Documentation:** Develop structured documentation covering methodologies, tools, findings, and relevant security concepts.
- **Continuous Learning:** Explore unfamiliar technologies and security practices while strengthening existing knowledge.

## Challenge Index

The following table tracks my progress throughout Advent of Cyber 2026. Each challenge will include links to its corresponding walkthrough and technical notes as they become available.

| Day | Challenge | Walkthrough | Notes | Topics | Status |
|---|---|---|---|---|---|
| Warmup | Snow Trail | None | None | Hardware | ✅ |
| 01 | Who's Home? | [Walkthrough](./Walkthroughs/01-AoC-Whos-Home.md) | [Notes](./Notes/AoC-01.md) | Windows User Accounts | ✅ |
| 02 | Key Under the Mat | [Walkthrough](./Walkthroughs/02-Aoc-Key-Under-the-Mat.md) | [Notes](./Notes/AoC-02.md) | Password Security | ✅ |
| 03 | Gone Phishing | [Walkthrough](./Walkthroughs/03-AoC-Gone-Phishing.md) | [Notes](./Notes/AoC-03.md) | Phishing | ✅ |
| 04 | /home Alone | [Walkthrough](./Walkthroughs/04-AoC-home-Alone.md) | [Notes](./Notes/AoC-04.md) | Linux CLI | ✅ |
| 05 | Open House | [Walkthrough](./Walkthroughs/05-AoC-Open-House.md) | [Notes](./Notes/AoC-05.md) | OSINT | ✅ |
| 06 | hLLM Alone | [Walkthrough](./Walkthroughs/06-AoC-hLLM-Alone.md) | [Notes](./Notes/AoC-06.md) | AI - LLM Fundamentals | ✅ |
| 07 | Home (Page) Alone | [Walkthrough](./Walkthroughs/07-AoC-Home(Page)-Alone.md) | [Notes](./Notes/AoC-07.md) | Web Fundamentals | ✅ |
| 08 | Behind Every Door | [Walkthrough](./Walkthroughs/08-AoC-Behind-Every-Door.md) | [Notes](./Notes/AoC-08.md) | Web - Directory Brute Forcing | ✅ |
| 09 | Next Door Neighbour | [Walkthrough](./Walkthroughs/09-AoC-Next-Door-Neighbour.md) | [Notes](./Notes/AoC-09.md) | Web - IDOR | ✅ |
| 10 | Let Myself In | [Walkthrough](./Walkthroughs/10-AoC-Let-Myself-In.md) | [Notes](./Notes/AoC-10.md) | Web - SQL Injection | ✅ |
| 11 | Say the Magic Words | [Walkthrough](./Walkthroughs/11-AoC-Say-the-Magic-Words.md) | [Notes](./Notes/AoC-11.md) | AI - Prompt Injection | ✅ |
| 12 | Last Cookie Standing | [Walkthrough](./Walkthroughs/12-Last-Cookie-Standing.md) | [Notes](./Notes/AoC-12.md) | Web - Race Conditions | ✅ |
| 13 | Neighbourhood Watch | [Walkthrough](./Walkthroughs/13-AoC-Neighbourhood-Watch.md) | [Notes](./Notes/AoC-13.md) | SOC Fundamentals | ✅ |
| 14 | The Pickpocket | [Walkthrough](./Walkthroughs/14-AoC-The-Pickpocket.md) | [Notes](./Notes/AoC-14.md) | Malware Awareness | ✅ |
| 15 | Who Turned Out the Lights | [Walkthrough](./Walkthroughs/15-AoC-Who-Turned-Out-the-Lights.md) | [Notes](./Notes/AoC-15.md) | Network Traffic Analysis | ✅ |
| 16 | Footprints in the Snow | [Walkthrough](./Walkthroughs/16-AoC-Footprints-in-the-Snow.md) | [Notes](./Notes/AoC-16.md) | Log Analysis | ✅ |
| 17 | Unwrap the Evidence | [Walkthrough](./Walkthroughs/17-AoC-Unwrap-the-Evidence.md) | [Notes](./Notes/AoC-17.md) | Digital Forensics | ✅ |
| 18 | Homemade | [Walkthrough](./Walkthroughs/18-AoC-Homemade.md) | [Notes](./Notes/AoC-18.md) | Living Off the Land | ✅ |
| 19 | Battle Plan | [Walkthrough](./Walkthroughs/19-AoC-Battle-Plan.md) | [Notes](./Notes/AoC-19.md) | Offensive Fundamentals | ✅ |
| 20 | Casing the Joint | [Walkthrough](./Walkthroughs/20-AoC-Casing-the-Joint.md) | [Notes](./Notes/AoC-20.md) | Enumeration - Nmap | ✅ |
| 21 | Top of the Stairs |[Walkthrough](./Walkthroughs/21-AoC-Top-of-the-Stairs.md) | [Notes](./Notes/AoC-21.md) | Privilege Escalation | ✅ |
| 22 | Booby-Trapped Invite | - | [Notes](./Notes/AoC-22.md) | AI - Indirect Prompt Injection | ✅ |
| 23 | IAM Home Alone | [Walkthrough](./Walkthroughs/23-AoC-IAM-Home-Alone.md) | [Notes](./Notes/AoC-23.md) | Cloud - AWS | ✅ |
| Grand Finale | Merry Christmas, Ya Filthy Animal | - | [Notes](./Notes/AoC-24.md) | Capstone | ✅ |

### Status Legend

- ⬜ Not Released
- 🟡 In Progress
- ✅ Complete

## Repository Structure

The repository is organized into separate directories to distinguish between technical notes, challenge walkthroughs, and supporting materials.

```text
Advent-of-Cyber-2026/
│
├── images/
│   ├── AoC-01/
│   ├── AoC-02/
│   └── aoc.png
│
├── Notes/
│   ├── AoC-01.md
│   ├── AoC-02.md
│   └── ...
│
├── Walkthroughs/
│   ├── 01-AoC-Whos-Home.md
│   ├── 02-AoC-Key-Under-the-Mat.md
│   └── ...
│
└── README.md
```

| Directory | Description |
|---|---|
| `Notes/` | Informal notes covering concepts, terminology, commands, tools, and technologies encountered throughout each challenge. |
| `Walkthroughs/` | Step-by-step documentation of challenge methodologies, investigations, commands, and solutions. |
| `images/` | Supporting screenshots, diagrams, and visual references used throughout the documentation. |

## Tools & Technologies

| Category | Tools / Technologies |
|---|---|
| Operating Systems | [Windows](./Walkthroughs/01-AoC-Whos-Home.md), [Linux](./Walkthroughs/04-AoC-home-Alone.md), Linux |
| Networking | [DNS](./Walkthroughs/07-AoC-Home(Page)-Alone.md), [HTTP](./Walkthroughs/07-AoC-Home(Page)-Alone.md), Nmap, Wireshark |
| Web Security | [Directory Enumeration (Gobuster)](./Walkthroughs/08-AoC-Behind-Every-Door.md), [IDOR](./Walkthroughs/09-AoC-Next-Door-Neighbour.md), [SQL Injection](./Walkthroughs/10-AoC-Let-Myself-In.md), [Race Conditions](./Walkthroughs/12-Last-Cookie-Standing.md) |
| OSINT & Digital Forensics | [File Metadata Analysis (exiftool)](./Walkthroughs/05-AoC-Open-House.md), [Username Pivoting (Sherlock)](./Walkthroughs/05-AoC-Open-House.md) |
| Password Security | [MFA](./Walkthroughs/02-Aoc-Key-Under-the-Mat.md), [Credential Stuffing](./Walkthroughs/02-Aoc-Key-Under-the-Mat.md) |
| Social Engineering | [Phishing Analysis](./Walkthroughs/03-AoC-Gone-Phishing.md) |
| Scripting | [Python](./Walkthroughs/12-Last-Cookie-Standing.md) |
| Security Operations | [SIEM](./Walkthroughs/13-AoC-Neighbourhood-Watch.md), [Log Analysis](./Walkthroughs/13-AoC-Neighbourhood-Watch.md) |
| Cloud Security | [AWS](./Walkthroughs/23-AoC-IAM-Home-Alone.md) |
| AI Security | [Large Language Models (LLMs)](./Walkthroughs/06-AoC-hLLM-Alone.md), [Prompt Injection](./Walkthroughs/11-AoC-Say-the-Magic-Words.md) |

*Note: Technologies will be added as they are encountered and used throughout the challenges. Each linked entry points to a walkthrough where that tool or technique was actually used; a few (AWS, Nmap, Wireshark, Burp Suite) are listed in anticipation of later days in the calendar and are not yet linked.*

## Resources & References

- [TryHackMe - Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)


## Disclaimer

This repository is an independent educational project created to document my participation in TryHackMe's Advent of Cyber 2026.

All walkthroughs and notes represent my own learning experiences, interpretations, and documentation of the challenges. This repository is intended for educational purposes and should not be considered a replacement for official TryHackMe materials.