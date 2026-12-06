# Open House

## Brief

Something about that phishing email has been bothering McSkidy all morning. It wasn't a generic scam. Every single person in Wareville got one, and every single one was different.

Nobody broke into anything to learn all that, and McSkidy is fairly sure the bandits never had to. She thinks the town simply handed it over, one page and one post at a time, and nobody noticed.

### Goals

- Find pages a website did not intend you to visit.
- Read the hidden details stored inside a file.
- Follow a username to the person behind it.

### Clues Provided

The lab generates a target IP for the Town Notice Board.

## Walkthrough

### Step 1: Launch the lab and confirm the attacker machine

We launch the attacker lab machine (the TryHackMe AttackBox). The welcome banner reminds us where the tools live: `/root/Desktop/Tools` and `/opt/` for tools, and `/usr/share/wordlists` for wordlists.

![AttackBox welcome banner](../images/AoC-05/ubuntu-homescreen.png)

We can confirm the operating system with a `lsb_release -a` check in the terminal. It reports Ubuntu 24.04.5 LTS (noble).

```bash
lsb_release -a
```

![Machine Info](../images/AoC-05/ubuntu-cli.png)

### Step 2: Visit the Town Notice Board

We have been provided a notice board, so our first step is to visit the site at the target IP.

This site is the home of The Wareville Gazette. The front page runs several stories, and each one carries a **byline with the author's full name and job title**, for example "By Jamie Frostwood, Features Editor". The lead story, "Entire Town Reports Same Holiday Offer", describes the same kind of mass phishing email that started McSkidy's investigation.

![The Wareville Gazette](../images/AoC-05/The-Wareville-Gazette.png)

### Step 3: Map the people

Exploring the navigation, the **Our Team** page (`/staff.html`) lists everyone on the newsroom staff with their role and company email address.


Two things stand out. The page gives us **real names and roles**, and it reveals the company's **email format** (`first.last@gazette.thm`). With that, anyone can guess a valid address for any employee.

![Wareville Gazette Staff](../images/AoC-05/wareville-staff.png)

### Step 4: Check robots.txt for hidden pages

Our lab now guides us to review the `robots.txt` page to find out which pages belong to this site but aren't meant to be seen. The `robots.txt` file includes the following:

```
User-agent: *
Allow: /
Disallow: /archive/
```

`robots.txt` is a request to search engines not to index certain paths. It does not block anyone from visiting them. By listing `/archive/` here, the site has pointed us straight at the page it wanted to hide.

### Step 5: Explore the hidden /archive/ page

Browsing to `http://<target-ip>/archive/` brings up the **Contributor Archive**. The page describes itself as an "internal reference for the newsdesk" and says it is "not linked from the public site". Nothing on the page is protected: there is no login, and the only thing keeping it private is that no link points to it.

It lists each writer's **byline handle** next to a short personal bio:

| Handle | Details given |
|---|---|
| `mholloway` | Marguerite Holloway, editor since 2011, lives on the harbour road |
| `jfrostwood` | Jamie Frostwood, writing since 2019, features desk since 2023, covers the town council, harbour redevelopment and winter markets; "keen sea swimmer, reluctant cyclist" |
| `pdanniston` | Priya Danniston, harbour and fishing fleet, joined in 2022 |
| `amarchetti` | Ade Marchetti, business and local economy, compiles the annual circulation figures |

We previously learned the naming pattern for handles (**first initial + surname**) and picked up personal details such as hobbies and where one editor lives. The archive page also links to a **Filed documents** section containing the **Annual Report 2025 (PDF)**.


### Step 6: Download the report 

Opening the PDF shows a one-page annual report with circulation figures: 
![Saving the PDF with the viewer's Save button](../images/AoC-05/saving-the-file-correctly.png)

To inspect the file's hidden details, we need the **original file**. In Firefox's PDF viewer we use the **Save** button in the toolbar and not Print to PDF. Printing produces a brand-new file with fresh metadata that no longer describes the original document, so the evidence we are after would be lost. Saved correctly, the file keeps its original name, `WarevilleGazetteAnnualReport2025.pdf`.

### Step 7: Read the file's metadata

From the terminal, in the folder where the file was saved (`~/Downloads`), we run `exiftool` against the original PDF:

```bash
cd ~/Downloads
exiftool WarevilleGazetteAnnualReport2025.pdf
```

The output contains more than the visible page:

![exiftool output showing the Author field](../images/AoC-05/real-metadata.png)
> **Note:** The `ls` output in this screenshot shows more than one PDF in the folder. The extra copies (for example `Wareville-Report.pdf`) were created by printing or re-saving, which is why you should run `exiftool` on the file saved with the Save button.

The **Author** field holds `jfrostwood`, the same handle that appears in the contributor archive. 

![Contributor Archive with jfrostwood highlighted](../images/AoC-05/finding-jfrostwood.png)

That links an anonymous document to a named person, and it tells us the file was made in Microsoft Word on 14 November 2025.

  
>**FINAL NOTE FROM MCSKIDY:** Nobody in Wareville did anything reckless. The Gazette published a staff page, because newspapers do. Someone uploaded an old report without thinking about what was buried inside it. Someone else used the same username they have used since school. Every one of those decisions was perfectly reasonable on its own.
>
>Together, they wrote the email that emptied the town.
>
>"You can't patch this," she says. "There's no update that un-publishes a staff page."
>
>That is what makes OSINT different from the vulnerabilities covered later in the event. The only real defence is knowing what you are putting out in the first place, stripping the details out of files before publishing them, and treating anything posted online as out of your hands the moment it goes up.
>
>"Right." She stands up. "I know how they got in. Now let's find out who they are."

## Lessons Learned

1. **`robots.txt` is a map, not a lock.** It asks well-behaved crawlers to stay away, but it also lists the paths the owner would rather keep quiet. Sensitive content needs authentication, not a polite request.
2. **Unlinked is not private.** The archive page was "not linked from the public site", yet it was one `robots.txt` lookup away. Obscurity does not protect anything.
3. **Documents carry hidden data.** The PDF's metadata exposed the author's handle, the software used and the creation time. Strip metadata before publishing, for example by exporting a flattened copy or using Word's Document Inspector or `exiftool -all=`.
4. **Evidence handling matters.** Saving the original file preserves its metadata, while printing to PDF overwrites it. Always analyse the original, not a copy.
5. **Small facts add up.** A team page, bylines, an email format, a hobby, a street, and the date the subscriber portal changed hands are each harmless alone. Together they let an attacker write an email that feels personal to every single recipient, which is exactly what happened in Wareville.
6. **Consistent handles link identities.** The same username in the archive, in the file metadata and (likely) on other platforms lets anyone pivot from one to the next. Use different handles for work and personal accounts.
7. **Defender checklist:** review what is public on your own site before an attacker does, remove or protect internal pages, scrub document metadata, avoid publishing staff email patterns and personal details, and train staff to expect personalised phishing.
8. **How a file is saved decides whether its metadata survives.** Saving the PDF with the viewer's Save button keeps the original file, so `exiftool` shows `Author: jfrostwood`. Pressing `Ctrl+P` and printing to PDF makes the browser draw the page into a brand-new file. When we ran `exiftool` on a copy made that way, there was no Author field at all. Both files look identical on screen, but only one of them holds the evidence. For an investigator, that means a wrong save method can make you conclude a document has no hidden data when it does. For a defender, it shows that re-exporting a document through print can strip its metadata, though you should always check the result with `exiftool` rather than assume.

### Extra Work
I further reviewed the username `jfrostwood` with `Sherlock` and `osintsearch.org`
![Sherlock](../images/AoC-05/sherlock-results.png)

Unfortunately `osintsearch.org` is not available to users without a signup. 
![osintsearch](../images/AoC-05/osintsearch.png)