# Home(Page) Alone

## Brief

Today, it's time to focus on the suspicious URL buried inside the email that sent Wareville on holiday.

The email served a dual purpose: to leave the town undefended with McSkidy home alone, and to lure everyone into clicking the link `https://tbfc-holiday-2026.thm/confirm`. The attackers have already disabled access to the live site, but McSkidy was quick enough to save a copy in the TBFC office. Now we can find out how it works and what's inside.

### Goals

- Understand how a web page is built from HTML, CSS and JavaScript.
- See a page the way the browser sees it, and compare that with what the victim sees.
- Follow what happens when a URL is opened, from DNS resolution to the HTTP request and response.
- Recognise the main HTTP request methods and what each one is used for.
- Work out what the phishing page is designed to collect.

### Clues Provided

- The phishing link from the email: `https://tbfc-holiday-2026.thm/confirm`
- The attackers' site is offline, but McSkidy saved a copy that we can inspect in the lab.
- The lab gives us tools similar to a browser's developer tools, through three tabs:

| Lab tab | What it shows | Real browser equivalent |
|---|---|---|
| Web Viewer | The page as the recipient would see it | The normal page view |
| The Code | The page source (what the developer sees) | The Elements / Inspector tab |
| The Request | The request sent and the response received | The Network tab |
![Welcome on Launch](../images/AoC-07/welcome.png)

## Walkthrough

### Step 1: Open the saved copy of the phishing site

We launch the lab and open the preserved copy of the page from the email. The Web Viewer shows exactly what a victim in Wareville saw when they clicked the link.

![Web View](../images/AoC-07/site.png)

### Step 2: Inspect the code behind the page

Switching to **The Code** tab shows the source that the browser works from, instead of the finished page. This is the same information a real browser exposes through its developer tools, and anyone can read it. Looking through it, we can find the page's styling, including the background colour value, and see which language handles which job.

![Code Tab](../images/AoC-07/code.png)

### Step 3: Understand what the site is for

The page is not a real holiday confirmation. The attackers want to gather as much confidential information about Wareville and TBFC as possible, which prepares them for the attack while McSkidy is home alone.

### Step 4: Follow the URL to an IP

When someone clicks a link, the browser translates the human-readable domain name, `tbfc-holiday-2026.thm`, into the IP addresses `10.10.87.42`.


### Step 5: Read the HTTP request and response

Switching to **The Request** tab shows the traffic behind the page. When anyone in Wareville opened the phishing page, their browser made an HTTP `GET` request to the attackers' server. When they clicked **Claim My Gift**, the browser made a second request, a `POST`, which sent their data to the same server.

From the request details, we can read off the three values the room asks for: the server's IP address, the `User-Agent` header the browser sent, and the status code the server returned.

![Request Tab](../images/AoC-07/request.png)

### Section answers
In liue of a flag,the room has us answer a series of questions from two sections. 

**How a web page is made**

| Question | Answer |
|---|---|
| What language defines the structure of web pages and uses tags like `<p>`? | HTML |
| In the demo site (View Site → The Code), what is the hex value of the page's background? | `#fdf6e3` |
| What language can be used for web page animation and interactivity? | JavaScript |

**Wrapping up**

| Question | Answer |
|---|---|
| What is the IP address of the malicious `tbfc-holiday-2026.thm` domain? | `10.10.87.42` |
| What `User-Agent` header did the browser provide? | `Mozilla/5.0` |
| What status code did the web server return? | `200` |

## Lessons Learned

1. **Preserved copies make safe analysis possible.** Saving a copy of the page let McSkidy study it after the attackers took it down, without anyone having to visit the live site.
2. **What you see is not all there is.** The visible page can look harmless while the code behind it does something else. Reading the source is a basic investigation skill.
3. **Domains hide the real destination.** DNS turns a friendly name into an IP address, so a name like `tbfc-holiday-2026.thm` can look official while pointing at an attacker's server. Check the domain, and not just how the link looks.
4. **`GET` and `POST` tell the story.** Spotting `POST` requests to an unfamiliar server is a strong sign that data is being collected.
5. **Request details are evidence.** The IP address, `User-Agent` and status code (`200` means the server answered successfully) help identify the attacker's infrastructure and confirm that the page was live and responding.
