# /home Alone

`pwd` - print working directory  
`ls` - lists directory contnets  
`ls -l` - gives a more detials view   
`ls -a` - includes hidden files  
`whoami` - tells you whish user is logged in  
`hostname` - lists the machine name  
`uptime` - tells you how long a system has been running  
`cat <filename>` - concatenate prints the entire content of the file  
`cat <filename> | less` - less you scroll through the file  
`lsb_release -a` - prints details about the specific linux distribution   
`free -h` - show ram in a human readable way  
`df -h` - shows disk space in a human readable way  
`systemctl status` - shows you which services are running in the background  
`systemctl status <service>` - shows you a specific service if it is running in the background  
`cd` - change directory  

Mission Debrief provided by TryHackMe: 
```
You traced the running web application to its source and read the script that holds the embedded secret, completing the core objective.

Working from the service to its web root and source is a core on-host investigation skill.

Flow:
- Navigated from /var/www to ecto1 app directory
- Listed files and read call-ecto1.sh

You queried overall service state to identify the running web service before investigating it.

Confirming active services first narrows where to investigate on a server.

Flow:
- Checked overall systemd status
- Used results to guide web directory search

Two mistyped commands failed before the correct lsb_release was run. Slow down and check spelling before pressing Enter.

Typos in live shells cost time and can mask real errors during incident triage.

Flow:
- Mistyped commands returned errors
- Correct lsb_release -a command followed

• Use less search to jump to key lines
  Open files directly to a search, for example less +/THM{ call-ecto1.sh, to reach secrets faster.
```