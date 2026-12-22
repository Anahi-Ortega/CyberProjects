# Footprints in the Snow
## Incident Detection
The GET Bandits have found a forgotten server connected to the town's network, and they are trying to break into it. McSkidy's SOC team detected hundreds of failed login attempts coming from an unknown machine, but before they could block the attacker, the system was compromised.

Inside the server is valuable information about the attackers' next move. The only way to uncover whether the threat actor successfully logged into the environment is to investigate the login attempts, understand how attackers break into systems, and recover the credentials they used.

Your mission is to help McSkidy investigate the compromised server, understand how brute-force attacks work, and learn how defenders detect and prevent them.

Learning Objectives
- Understand what SSH is and how remote authentication works
- Learn how attackers perform password brute-force attacks against SSH services
- Recognise brute-force activity inside authentication logs
- Understand how to defend SSH servers against password attacks


## Starting From the Basics
The GET Bandits attempted to connect remotely using SSH
SSH - Secure shell protocol, allows users to connect to another computer over a network

When someone connects through SSH, the server asks for proof of identity aka authentication. This can be provided with username and password. 

### How SSH Authentication Works

SSH checks both username and password before allowing entry. 

| Step | Description | 
|---|---|
| 1. Connection | A user connects to the SSH service running on a server | 
| 2. Username | The user provies the account name they want to access. |
| 3. Password | The user provides the password to prove they own the account. |
| 4. Verification | The SSH server checks whether the credentials are correct. | 
| 5. Access | A successful login creates a remote shell session |

Linux most basic SSH command: 
```bash
user@tryhackme:~$ ssh username@server_ip
username@server_ip password:

Welcome to Ubuntu Server

username@server:~$
```
Breaking this apart, we tell the SSH client which account to use and which server to contact. The server then asks for passwords and decides access. 

### Password Authentication vs Key Authentication 
SSH can use different modes to verify users. Most common is password authentication and SSH key authentication. 

**Password Authentication** - relies on a secret phrase that the user provides ***this is weak, passwords can be guessed and give attackers a chance to break in with repeated attempts***

**SSH Key Authentication** - the user proves their identity using a pair of cryptographic keys, a private and public key. The SSH client uses the private key stored on the user's machine, and the server checks whether it has the matching public key configured for that account. If the key pair is valid, access is granted without asking for a password. 

The private key stored on the users machine, cannont realistically be guessed
The public key is stored on the server

```
user@tryhackme:~$ ssh -i id_rsa.pem username@server_ip

Welcome to Ubuntu Server

username@server:~$
```
`-i {private_key.pem}` - option tells the SSH client which private key is in use

The primary difference is that the server requires the user to prove they possess the correct private key.

| Authentication Method | Strength | Weakness | 
|---|---|---|
| Password | Simple and easy to deploy | Can be guessed through brute-force attacks |
| SSH Keys | Strong cryptographic protection | Requires careful key management | 

### Why Attackers Target SSH 
Gives them a real account on the system. An SSH compromise provides a remote command line where attackers can explore files, steal information, install tools, and move deeper into a network.

### Connect to the Compromised Host
We connect to the host in task 1. 

### Section Questions 
What UID number do you see after running the id command on the compromised host? ** 1002**

## Threat Actor's Side
The GET Bandits were able to Brute Force the SSH connection.

### How SSH Brute-Force Attacks Work
During an SSH brute-force attack, the attacker needs three main pieces of information:

- The target server: The IP address or hostname running the SSH service
- The username: The account they want to access
- A list of possible passwords: A collection of common or stolen passwords to test

The attack follows a simple process:
| Step | Description | 
|---|---|
| 1. Find SSH | The attacker discovers a server with SSH exposed. |
| 2. Choose a username | The attacker identifies a possible account to target. |
| 3. Try passwords | Automated tools test many password combinations. |
| 4. Find a match | A successful password provides access to the account. |

### Manual Password Guessing 
Reapeating a brute force process by hand would take too long. Attackers use automated tools that can send many login attempts without manually typing every password.

### Automating the Attack with Hydra
Hydra - a fast login cracker that supports many network services, including `SSH`,`FTP`,`HTTP`, and more.

Security professionals also use Hydra for authorized penetration testing to identify weak passwords. 

Basic syntax for testing SSH credentials with Hydra: 
```
hydra -l username -P passwords.txt ssh://server_ip
```
Command breakdown:
|Option | Meaning |
|---|---|
| -l | Specifies the username to test |
| -P | Provides a file containing password guesses |
| ssh:// | The service being tested |
| server_ip | The target machine address |

### Walking Through an Example
```
attacker@machine:~$ hydra -l it-backup -P wordlist.txt ssh://10.81.116.39

Hydra v9.5 (c) 2023 by van Hauser/THC & David Maciejak - Please do not use in military or secret service organizations, or for illegal purposes (this is non-binding, these *** ignore laws and ethics anyway).

Hydra (https://github.com/vanhauser-thc/thc-hydra) starting at 2026-07-27 12:22:00
[DATA] max 16 tasks per 1 server, overall 16 tasks, 99 login tries (l:1/p:99), ~7 tries per task
[DATA] attacking ssh://10.81.116.39:22/
[22][ssh] host: 10.81.116.39   login: it-backup   password: Password321!
1 of 1 target successfully completed, 1 valid password found
```
The important line is the one reporting a valid login:  
`login: it-backup   password: Password321!`

The SSH service is secure but the password protecting the account was easy to guess

### Why Brute-Force Attacks Succeed
It succeeds when the account protection is weak enough for repeated guesses to eventually reveal the correct password.

The success of this attack depends on several factors:

- Password strength: Short and common passwords are much easier to guess
- Password reuse: A leaked password from another service may also work on SSH
- Available information: Knowing usernames or organisation details helps attackers narrow their guesses
- Automation: Tools like Hydra can perform thousands of login attempts much faster than a human

### Section Questions: 
Which tool do attackers regularly use for brute-force attacks? **Hydra**

## Ready to Detect
When someone attempts to connect to a Linux server through SSH, the system records authorizatin logs which contain information about successful logins, failed password attempts, invalide usernames, and other events related to user authentication. 

They do not stop an attacker but they provide evidence of what happened and can reveal suspicious behavior. 

### Understanding SSH Authentication Logs
SSH authentication events are stored in the `/var/log/auth.log` file. Administrators regularly review this file when investigating suspicious login activity. 

Each line provides important information about what happened during the login attempts:
| Log Entry | Meaning |
|---|---|
| `Failed password` | A login attempt was made, but the password was incorrect |  
| `invalid user` | The usrname does not exist on the system |
| `Accepted password` | A successful password login occured |

**Log Example:**
```
user@server:~$ cat /var/log/auth.log

2026-07-27T10:22:04 corp-srv sshd[2190]: Failed password for it-backup from 10.10.130.54 port 59811 ssh2
2026-07-27T10:22:04 corp-srv sshd[2198]: Failed password for it-backup from 10.10.130.54 port 59809 ssh2
2026-07-27T10:22:05 corp-srv sshd[2330]: Failed password for invalid user it-admin from 10.10.130.54 port 59854 ssh2
2026-07-27T10:22:06 corp-srv sshd[2190]: Accepted password for it-backup from 10.10.130.54 port 59811 ssh2
```

### Spotting Brute-Force Behavior
A handful of failed login attempts are not unusual, but hundreds in quick succession or close together are. 

During a brute-force attack, defenders usually notice patterns such as:
- The same IP address making many login attempts
- Repeated attempts against the same username
- Attempts against many different usernames
- A successful login after many failures

The important clue is the repeated attempts coming from the same source. The final successful login suggests the attacker eventually discovered valid credentials.

### Filtering Logs Effeciently 
A real `auth.log` can contain hundreds or thousands of lines. Instead of reading everything manually, we can use command line tools to search for useful information. 

The `grep` command searches through text and display only lines matching a specific keyword. 
Successful login example:
```
grep "Failed password" /var/log/auth.log
```
Failed login example: 
```
grep "Accepted password" /var/log/auth.log
```

Combining failed and successful login information helps investigators understand the complete story: who tried to access the system, how many attempts were made, and whether the attacker eventually succeeded.

### Section Questions: 
Was the server actually under a brute-force attack? (Answer Format: Yea/Nay) **Yea**


Which IP address was used for the brute-force attack? **192.168.130.54**


Which users were targeted by the brute-force attack? List them in alphabetical order. **it-admin, it-backup, it-support**


Which of the user accounts actually exists on the system? **it-support**


When was the active user's password first cracked during the brute-force attack? (Answer Format: YYYY-MM-DD HH:MM:SS) **2026-07-28 10:27:29**

### Debrief
Win
Located the failed and accepted SSH password entries in the rotated log, confirming the brute-force pattern and the successful login.

Confirming both failed attempts and the eventual success establishes that the account was compromised.

Flow:
- List rotated log files with ls
- Search auth.log.1 for failed password entries
- Search auth.log.1 for accepted password entries

Connected to the target over SSH and confirmed the active account identity before reviewing logs.

Establishing the correct session and identity context is required before trusting any log evidence.

Flow:
- Connect to the target with ssh analyst
- Confirm the session identity with id

Improvement

Several searches against /var/log/auth.log returned nothing, and the evidence was only found after switching to the rotated auth.log.1. Checking which log files exist first saves time.

Log investigations often span rotated files, and confirming the file set before searching avoids missed evidence.

Flow:
- Search the current auth.log and get no matches
- Run ls to see rotated log files
- Search auth.log.1 where the evidence is

Action points
• Use journalctl for SSH log queries
  On systemd hosts, query SSH entries with journalctl -u ssh and time filters for faster correlation.