# Let Myself In
## Introduction
The Bandits' signature has surfaced again, this time against the Bank of Wareville Admin Portal: the same move they always open with, an authentication bypass that passes straight through the login page without a valid password. And they didn't just knock and leave. They got in, and they left a stash of their own files sitting on the dashboard behind that login.

McSkidy grins. If the Bandits' files are there for the taking, she's going in after them the exact same way they did. No key. No password. Time to sneak past the front door.
Learning Objectives
- Understand what an authentication bypass is and why login pages are prime targets
- Understand what SQL injection is and why it's dangerous
- Bypass a login using a basic SQL injection payload
- Understand how parameterised queries prevent SQL injection

## Breaking In
### What is an Authentication Bypass
A few of the classics:

- Default or weak credentials: leftover accounts like admin / admin that nobody ever got around to changing.
- Logic flaws: browsing straight to a page that forgets to check whether you logged in, or tampering with a value like isAdmin=false on its way to the server.
- Session and token tricks: guessing, replaying, or forging the cookie or token the app uses to remember who you are.
- SQL injection: feeding the login form input that rewrites the database query behind it, so the query approves you anyway. This is our focus today.

In this room, we'll put McSkidy's skills to work and run an SQL injection to walk past the Bank of Wareville's login, exactly the way the GET Bandits did. Learning their move from the inside is the best way to understand it, and to work out how to shut it down.

### What is SQL Injection?
Most web apps store their data (usernames, passwords, account balances) inside a database. To talk to that database, they use a language called SQL (Structured Query Language).

The trouble starts when the app trusts your input a little too much. If it doesn't sanitise what you type (clean and check your input so it can't be treated as code), you can smuggle your own SQL into those fields and rewrite what the query actually does. That's SQL injection
> I have studied SQL injection with [PortSwigger Academy](../../../PortSwigger-Academy/SQL)
Normally, the login asks the database for one specific thing, a row where the username and the password both match what was typed:
```
SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';
```
Our input rewrites it into this:
```
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';
```
Piece by piece, here's what we've done:

- `username = ''`: the opening `'` we typed closes off the username early, leaving it empty.
- `OR 1=1`: the important bit. `1=1` is always true (a tautology), and joining it with `OR` makes the whole condition true regardless of the username or password.
- `-- ' AND password = ''`: the `--` starts a SQL comment, so the database throws away everything after it, the password check included.

### Accessing Bank of Wareville's Admin Portal
Query Preview panel that shows the exact SQL query being built in real time as you type.

Type something ordinary into the username and password fields first, and watch where your input lands inside the query.

>Tip: That preview panel is your single best clue. Every time you change your input, watch how the query changes with it, and pay special attention to the quotes wrapped around your text.

### Picking the Lock
Keep these ideas in mind:

- Look closely at where your input sits inside the query. Those quotes around it are what you'll want to break out of.
- Remember what we learned about tautologies: a condition that is always true.
- SQL comments (--) are wonderfully handy for making the database ignore the rest of a query, such as a password check you'd rather it just skip.
### You're In!
The real prize is the intel waiting inside: the GET Bandits' Operation Files, a log of the endpoints the crew has been hitting across Wareville, from the Town Hall records to the TBFC portals. It's exactly the intel McSkidy needs to stay a step ahead and work out where they'll strike next.
### How the Bank Should Have Built It

Once you're in, the dashboard also lays out a side-by-side comparison of the vulnerable query and a safer one built with parameterised queries, a look at how this whole break-in could have been prevented.
Parameterised queries (also known as prepared statements) - user input is always treated as data, never as executable SQL code

### Wrapping Up
And just like that, McSkidy is inside. No password required. The Bank of Wareville left the front door unlocked, and a single well-placed quote was all it took to walk right in. Intel secured, she slips back to the SOC hall to plan her next move. The GET Bandits still have no idea who they're up against.


### Section Questions
What type of vulnerability allows an attacker to manipulate SQL queries through user input? **SQL Injection**

What is the flag displayed on the admin dashboard after successfully bypassing the login? **THM{SN34K3D_P45T_TH3_FR0NT_D00R}**


What type of SQL query defence treats user input as data rather than executable code? **parameterised queries**


In SQL, what is the name for the -- sequence that tells the database to ignore the rest of a line? **Comment**

