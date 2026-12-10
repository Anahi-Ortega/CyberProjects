# Next Door Neighbour
## The Portal Has Been Busy
McSkidy knows who she's dealing with now. The web focus, the way they work through a site endpoint by endpoint, the sheer cheek of it. The GET Bandits.

Which means the next question is how much damage they have already done, and the Gazette's subscriber portal is where she is most worried. Thousands of Wareville residents have accounts on it, with their names, addresses and payment details sitting inside. She still has her own subscriber login, so rather than wait to find out what the bandits managed, she is going to log in as herself and try the first thing they would have tried.

Learning Objectives
- Understand what an IDOR is and why it happens
- Spot a number in a web address that you are allowed to change
- Read another user's private data by changing it
- Understand why hiding the number does not fix anything

## One Number Away
### The Coat Check
When you use a coat check (or valet) they give you a number and know exactly what hook to find your coat on. 

Imagine someone never checking your name and ID match on the ticket and they had you the coat on the ticket without a second thought. You didn't sneak in or past anyone, you politely asked for something that wasn't yours. 

Websites do this all the time. 
**Insecure Direct Object Reference (IDOR)** - when websites put your data in numbered slots and include that in the web address and a site does not validate that the number belongs to you

### Your Own Account First
Sign in with McSkidy's account.
```
mcskidy:h0meAl0ne2026
```

The web address ends in: 
```
http://MACHINE_IP/account.php?user_id=[##]

```
Everything before the ? says which page you want; everything after it tells that page what to show.
parameter - a name and a value joined by = as an instruction

### Changing One Numner
Change the number and see another set of data

### How Far Does It Go
Work your way down to user_id=1. That account belongs to the Gazette's own head of security, and their account notes contain a flag, along with something they wrote about what has been happening in Wareville that the bandits would rather nobody read.

### So Why Did That Work
Two different checks need to happen when you ask a website for something, and they answer two different questions. Authentication asks "who are you?" and you answer it by logging in. Authorisation asks "are you allowed to have this specific thing?" and the site has to answer that one itself, every single time.

### Section Notes
What is the name of the parameter in the address bar that decides which account is displayed? **user_id**


What flag is stored in the head of security's account notes? **THM{n3v3r_ch3ck3d_th3_t1ck3t}**

## Hiding the Number Is Not a Fix
When a developer finds out their site has an IDOR, the tempting fix is to make the number harder to read. It does not work, and it is worth knowing why.

The first attempt is usually to disguise it. Instead of user_id=54, the site sends user_id=NTQ=, which certainly looks like it means something
> NTQ= is just the number 54 written in Base64

Instead of counting 1, 2, 3, the site gives every account a long random identifier, so there is no next number to guess. This genuinely helps, and it is worth doing. However, it is still not a fix. If an attacker gets hold of a valid identifier some other way, from a shared link or a forwarded email, the site will hand over that account just as happily as before. Guessing got harder. Asking did not.

The only thing that actually closes an IDOR is the site checking, every single time, that the account you are asking for is yours before it sends anything back. The check has to happen on the server, where you cannot touch it, because anything the browser is trusted to enforce can simply be ignored.

## Debrief

**WIN: Head of security account accessed via IDOR**
Changing user_id to 1 exposed another subscriber's private account notes, confirming an IDOR in the portal.

Demonstrates that the server does not check whether the logged-in user is authorised to view the requested record.

Flow:
- Logged in as mcskidy
- Changed user_id parameter through several values
- Requested user_id=1 and reached the head of security account

**Action points**
• Try low-numbered IDs first
  Prioritise low-numbered identifiers such as 1 when enumerating, since privileged or early accounts are often stored there.