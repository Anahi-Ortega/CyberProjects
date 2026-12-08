# Home(Page) Alone
## Introduction
Today, it's time to focus on the suspicious URL buried inside the email that sent Wareville on holiday.

## How a Web Page is Made
### The Bait behind the Holidays
The email that tricked Wareville into leaving the town for "holidays" serves the dual purpose: to leave the town undefended and McSkidy home alone, and lure the town into clicking the link, https://tbfc-holiday-2026.thm/confirm. The attackers already disabled access there, but McSkidy was quick enough to save the copy in the TBFC office. Let's find out how it works and what's inside!

## What the Browser Really Sees

We are going to use tools similar to developer tools within a browser.

We have access to three tabs. The view recipients would see (Web Viewer), code, (similar to the elements tab IRL) and the request(similar to the network tab IRL). 

**HTML** - HyperText Markup Language, defines the structure of web pages by wrapping content in tags
**CSS** - Cascading Style Sheet, defines the style of the HTML elements. You can have inline css, block, or an external style sheet
**JavaScript** - the core of complex websites, it enables animation, sounds, and functionality 

### Site Purpose
The attackers clearly want to gather as much confidential information about Wareville and TBFC as possible, preparing for the attack while McSkidy is home alone!

### Section Questions: 
What language defines the structure of web pages and uses tags like <p>? **HTML**

In the demo site (View Site → The Code — What the developer sees), what is the hex value of the page’s background (e.g., #AB2CD5)? **#fdf6e3**

What language can be used for web page animation and interactivity? ** JavaScript**

## GET Bandits and Their Site
### Meet the GET Bandits
McSkidy has heard about our attacking duo, green Echo and red Techno, and has even chatted with Echo. What's their goal now?
### Locating the Website
When you click on a URL, your browser does a lot of work, starting from DNS resolution. DNS is a protocol that translates human-readable domain names like tbfc-holiday-2026.thm into IP addresses like 10.10.87.42. Machines only understand IP addresses, so DNS resolution is very important - it happens every time you open any website.

### Requests and Responses 
Once your browser locates the IP address it connect to it. The website then finds the page on it's server and creates a respone: the HTML, CSS, and JavaScript for that page. The process looks something like this:  
1) You open the URL, such as https://tbfc-holiday-2026.thm/confirm
2) Your browser resolves tbfc-holiday-2026.thm to 10.10.87.42 IP
3) Your browser connects to the resolved IP address
4) Your browser gets the page from the URL: /confirm
5) Your browser requests the page via the HTTP protocol
6) The website responds to you with the web page content
### Digging Deeper Into HTTP
When anyone in Wareville opened the web page, their browser made an `HTTP GET` request to the phishing web server. Once they clicked "Claim My Gift", their browser made another request, a `POST`, sending their data to the same server. Request methods are a key part of HTTP that tell the server what you want to do, such as:  
- `GET`: Used when you simply open the page in a web browser  
- `POST`: Used when you log in, send a form, add a comment, etc.  
- `DELETE`: Used when you want to delete a comment, user, etc.  

And many other methods like `OPTIONS`, `PATCH`, `PUT`, `HEAD` etc.

### Wrapping Up
Today we covered just the basics, but you will surely come back to the web topics and HTTP topics many times.
### Section Questions 
What is the IP address of the malicious tbfc-holiday-2026.thm domain? **10.10.87.42**

What User-Agent header did the browser provide? **Mozilla/5.0**

And what status code did the web server return? **200**

