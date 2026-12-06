# Open House
## Everybody Got the Same Email
**Learning Objectives**
- Understand what OSINT is and why attackers start there
- Find pages a website did not intend you to visit
- Read the hidden details stored inside a file
- Follow a username to the person behind it



## Looking Up Wareville
### Nothing Was Stolen

OSINT = Open Source Intelligence

### The Town Notice Board
http://10.67.139.171

Our team - lists everyone at the paper and their title.

Once you know the email scheme or structure `firstname.lastname@gazette.thm` and the names and details of all the employees you can make pretty convincing emails. 

While there is nothing inherently wrong with listing these employees, it is something for your workforce to be aware of and trained against. 

### The Page Nobody Linked To
Visiting http://10.67.139.171/robots.txt
We find: 
```
User-agent: *
Allow: /
Disallow: /archive/
```

This robot.txt signifies that search engines may index these sites and can go here. This is also used to deter AI scrapping today. 

The only page that is disallowed from this categorizing is the archive page. We can append that to the sites root and we have: http://10.67.139.171/archive/

Our visit to http://10.67.139.171/archive/ is unrestricted and we are able to review the contents just like any other page. 

### The Report That Talks Too Much
We find a number of additional names and additional filed documents on this page.

Every file has some metadata. We can use the `exiftool` to read this information.

### One Name, Everywhere
Most people reuse usernames so we can use tools like Sherlock and WhatsMyName to check these names against hundreds of sites at once. 

### Section Questions: 
What is the name of the file that tells search engines which pages to skip? **robots.txt**

Which username is stored in the report's metadata? **jfrostwood**

Which member of Gazette staff does that username belong to? **Jamie Frostwood**

"You can't patch this," she says. "There's no update that un-publishes a staff page."

## What the Town Gave Away

That is what makes OSINT different from the vulnerabilities covered later in the event. The only real defence is knowing what you are putting out in the first place, stripping the details out of files before publishing them, and treating anything posted online as out of your hands the moment it goes up.

## Debrief
Running exiftool on the downloaded report surfaced embedded document metadata, the key OSINT pivot for attributing a username.

Document metadata often reveals authors and software, enabling identity correlation from public artifacts.

Flow:
- Download the PDF from the unlinked archive page
- Run exiftool against the saved file

• Parse exiftool output with filters
Filter to relevant tags (e.g., exiftool -Author -Creator) to reduce noise and speed reading.