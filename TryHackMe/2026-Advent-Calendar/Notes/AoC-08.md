# Behind Every Door
## Introduction
Echo and Techo don't kick down doors; they click around websites until they find the one door nobody remembered to lock.

Their next target looks like it's The Wareville Gazette, the town's local newspaper site. Before the bandits get there first, McSkidy wants to check the Gazette's website herself and see what's hiding behind the homepage.

Learning Objectives
By the end of today, you'll be able to:
- Explain what a "hidden" web page or folder actually is
- Understand what directory brute-forcing means
- Use a real brute-forcing tool to discover hidden pages on a website
- Find an exposed configuration file and use it to log into an admin panel

http://MACHINE_IP/

## What Is a Hidden Folder, Really?
The homepage you see is just one file. Click "About Us" or "Contact," and you're really just opening a different folder on the same web server, the same way you'd open a different folder on your own computer.

### Not Every Folder Has a Sign on the Door
Imagine a school with hundreds of rooms. Most doors have a sign: "Library," "Cafeteria," "Gym." Somewhere in the building there's also a staff-only supply closet with no sign at all, because staff assume nobody but them would ever try that door. The room is still there. It still opens if you turn the handle. Nobody just labelled it for visitors.

Websites have supply closets too: an admin login page, a folder of backup files, a settings file a developer forgot to delete. None of these are linked anywhere on the homepage, but the address still works if you type it in directly, the same way that closet door still opens if you try the handle.

### So How Do You Find a Door With No Sign?
This is the trick the GET Bandits use, and it has a name: directory brute-forcing. Instead of guessing one folder name at a time, you use a tool that automatically tries thousands of common names in seconds and tells you which ones exist.

### Not All Guess Is The Same
This is a dictionary attack: trying the guesses most likely to work first, based on a list of realistic names. This is the kind of brute-forcing Gobuster does with a wordlist.

There's also a slower, more stubborn method called pure brute-force. Picture a bike lock with a 4-digit combination. Instead of guessing likely codes, you try every single combination in order: 0000, 0001, 0002, all the way to 9999. It takes far longer, but it's guaranteed to work eventually, even if the real code was never on anyone's list of "likely" numbers.

Pure brute force is best utilized if a dictionary attack comes back empty.

### Section Questions: 
What do we call it when a tool automatically tries thousands of possible folder or file names on a website to find ones the developer didn't link publicly? **Directory Brute-Forcing**

## Brute-Forcing the Wareville Gazette
### Meet Your Tool: Gobuster
You need two things: 
- Target website
- Wordlist

### Running the Search 
```
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt
```
Breaking down the command: 

`gobuster dir` - search for hidden folders and files  
`-u http://MACHINE_IP` - here's the website to check  
`-w /usr/share/wordlists/dirb/common.txt` - here's the list of names to try  

### Reading the Results
Status codes to remember for today: 
`200` - Found it, and it's open; this is a real page you can visit  
`301` - Found it, but it redirects somewhere else; still worth a look  
`403` - Found it, but it's locked. Interesting, but not somewhere we can get into today  
>For today we are going to focus on the folder that returns a working page

### Login Page Needs a Password
Now we will search for file, not folders
```
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt -x env
```
`w -x env` - try every name on the list with .env stuck on the end 

Files like `config.env` or `backup.env` this are small settings files that many websites use behind the scenes to store things like database logins and admin passwords, so the website's own code can read them automatically. 

### How Real Companies Protect Against This
The GET Bandits only got this far because a hidden page existed and nobody protected it. Real companies avoid this by:

- Never relying on a page being "hidden" as protection. If it exists, assume someone will eventually find it.
- Putting a proper login in front of anything sensitive, like an admin panel, so finding the page isn't the same as getting in.
- Removing leftover config and backup files once they're no longer needed, instead of leaving them sitting in a public folder.
- Watch for this kind of scanning activity, since a real directory brute-force creates a recognisable pattern of rapid requests that a defender like McSkidy can spot.

Final
What is the path of the hidden admin panel that Gobuster discovered? **/admin**

What is the admin password disclosed in the config.env file? **Gazette2026!**

What is the flag value after logging in to the admin panel's dashboard? **THM{WEBSITE_HACKED001}**


## Debrief
Win: Config file credentials recovered from exposed env file!
Extension-aware enumeration exposed /config.env, and the leaked credentials were used to authenticate to the admin panel.

Exposed configuration files are a common route to valid credentials, and this chain shows the full path from discovery to access.

Flow:
- Scanned with -x env extension
- Found /config.env returning 200
- Logged into /admin with recovered credentials
Action Pints
• Add extension scanning to standard enumeration
  Include -x with relevant extensions such as env, bak, or config in every directory scan to surface leaked configuration files.

  
Liked today's task? Check out the Enumeration & Brute Force  room to practice enumeration in a similar but different environment!