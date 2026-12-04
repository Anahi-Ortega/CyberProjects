# The Brochure
## Briefing
Before you ever set foot on the property, you decide to do a little homework on the Byte Lotus Hotel. The brochure's hero photo carries an unmistakable AI fingerprint, and the account behind it leads somewhere the hotel never intended you to look.

Follow the trail, uncover the hidden connection, and find what was left behind.
### Goals
- Analyze the provided image for embedded clues.
- Apply fundamental OSINT techniques to trace the findings.
- Locate the hidden social media account.
- Submit the flag.
### Clues Provided
**@0xMia** · posted 40 min after room unlock  
>"okay the resort's new brochure photo is giving... suspiciously perfect 🤖 something about it feels off, not gonna say more #HackerHolidays"

![The Brochure](../images/081f3e36-thebrochure/thebrochure.png)

## Notes
The brochure has a note `Find us on Instagram or not` and a date `Mon Jul 27`
Idea is that there is an instagram with a picture on the day of July 27th. May need to check when that lands on a Monday. 

^That was this year, 2026. 

Also the name `VERA` is in bold so may try that as well. 

## Walkthrough

The brochure provided has a number of highlighted and boldened words. The goals include finding a social media account and the brochure mentions Instagram specifically.

If you do not have an instagram account you will need to create one. 

From Instagram's search bar we look up the key terms provided within the brochure such as `VERA`. 

Through the profiles tab we found the account titled `veratheconcierge`.
![Instagram Account](../images/081f3e36-thebrochure/instagram.jpeg)

This account has three images of text. The mix of capital, lowercase, and symbols suggest an `MD5 hash` that needs to be converted into `base64`. 

We can conevrt this via a kali linux terminal with the following command:
```
echo -n "VEhNe1YzckBzX2FDQzB1bnRfaDRzX2IzM25fZjB1bmQhfQ==" | base64 -d
```
This command outputs the flag: 

**Flag:**THM{V3r@s_aCC0unt_h4s_b33n_f0und!}


## Lessons Learned

### Trial and errors
I tried looking up other accounts like the official tryhackme account and even reviewed accounts they were following for any posts related to the July 27th date. 
These searches came up with nothing but persistent searching on relevant terms allowed me to find the VERA account. 

Once the account was found I thought an individual image would have a single clue but it took all three images coming together for me to find the complete flag. Typing individual images and correctly was good practice. 
![Terminal](../images/081f3e36-thebrochure/command.png)