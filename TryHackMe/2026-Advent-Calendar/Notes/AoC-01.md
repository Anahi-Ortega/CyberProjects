# Who's Home?
## Welcome to AoC 2026!

Finally, if you complete every room in the event, you will earn a certificate of completion!

This year's Advent of Cyber featured creators include: NetworkChuck, David Ackerman, The Social Dork, Talking Sasquach, Bitten Tech, Cyber with Ben, Tech With Jono, UnixGuy, Cyber Ryan, Anu Sharma, Eva Benn, Nelia Feliz, Tae'lur Alexis, Roisin Coleman, Gwendolyn Vongkasemsiri, Brenda Leyva, Vicious Chxld, Isabella Rocha, Cybersecurity with G, Medusa, Cyber Sasha, Alisa Todorova, Beaded IT Dad, Meera Tamboli.

## How to use TryHackMe
The instructions will include a connection card. 

Please note that you can use your own attacker machine instead of the AttackBox. In that case, you will need to connect using OpenVPN.

Some tasks will allow you to connect to the lab machines attached using RDP, SSH, or VNC. This is always optional, and lab machines with this enabled will also be accessible via a split screen. In these cases, login credentials will be provided. We provide this as some users might prefer to connect directly. However, please note that some tasks will deliberately have this option disabled. If no credentials are given, direct connection is not possible.

### Setting the scene
McSkidy has taken back control of the Security Operations Center.  
For this challenge we will be assessing User Accounts. 

In Wareville they use ElfOS.

### Learning Objectves
- Understand what an operating system does and why it keeps track of user accounts.
- Tell the difference between standard user and administrator accounts, and explain how groups and built-in accounts fit in.
- Use Local Users and Groups and Event Viewer to review accounts, account creations and logins.
- Spot a suspicious account and disable it.

## Keys to the Workshop
### User Accounts
All accounts have a username, password, and access to files and resources. 

### Not All Accounts Are Equal
`Standard accounts` - can use apps and manage thier own files  
`Administrators` - master key to the system and can create, change, or disable other accounts

On windows, administrator and guest exist on every machine. You can disable inactive or potentially malicious accounts without deleting them. 

### Checking the Accounts
`Local Users and Groups` shows every accont on the machine.  
Open an account's `Properties` to see: 
- General: accoutn details
- Member of: which groups the account belongs to

`Event Viewer` is the machiens log which records important events as they happen with event IDs. Two are worth noting: 
- `4720`: a user account was created
- `4624`: an account successfully logged in

## The Uninvited Guest
**Your job is to find the account that shouldn't be there.**

### Notes

#### Account Creation
Audit Success	30/11/2026 10:05:22	ElfOS-Security-Auditing	4720	User Account Management
A user account was created.

>Subject:  
>	Account Name:		vihari
>
>**New Account:**  
>	Account Name:		buzz

Audit Success	29/11/2026 23:47:36	ElfOS-Security-Auditing	4720	User Account Management
A user account was created.

>Subject:  
>	Account Name:		Administrator
>
>**New Account:**  
>	Account Name:		betti_user


Audit Success	18/11/2026 11:20:14	ElfOS-Security-Auditing	4720	User Account Management
A user account was created.

>Subject:  
>	Account Name:		vihari
>
>**New Account:**  
>	Account Name:		holly


#### Logons
Audit Success	01/12/2026 03:12:47	ElfOS-Security-Auditing	4624	Logon  
>An account was successfully logged on.
>
>Logon Information:  
>	Logon Type:		10 (Remote)
>
>New Logon:  
>	Account Name:		**betti_user**

Audit Success	01/12/2026 02:00:03	ElfOS-Security-Auditing	4624	Logon  
>An account was successfully logged on.
>
>Logon Information:  
>	Logon Type:		5 (Service)
>
>New Logon:  
>	Account Name:		**svc_backup**

Audit Success	30/11/2026 22:15:31	ElfOS-Security-Auditing	4624	Logon  
>An account was successfully logged on.
>
>Logon Information:  
>	Logon Type:		10 (Remote)
>
>New Logon:  
>	Account Name:		**vihari**

## Questions
Who is the Employee of the Month? **Vihari**

Correct Answer
Who is the new intern? **Buzz**

What is the flag you receive after disabling the imposter's account? **THM{b3tt1_d4ngs_l0ck3d_0ut}**

## Extra Snoopinng 
Got some free time? Snoop around the workstation and you can find out how this malicious user got admin access in the first place. Spoiler: the root cause is related to passwords! 

### Notes
Where is the first place you look... the trash! 
