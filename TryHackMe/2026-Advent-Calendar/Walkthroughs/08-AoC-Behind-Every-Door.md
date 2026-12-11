# Behind Every Door

## Introduction

### Goals

Explore web directory enumeration and discover hidden directories and files on a web server using brute-force techniques.

### Clues Provided

The challenge focuses on discovering resources that may not be directly accessible through a website's navigation.

Directory enumeration can help identify hidden directories, configuration files, and other resources that may expose additional information about a web application.

## Walkthrough

We begin by accessing The Wareville Gazette website, which serves as our target for directory enumeration.

![Wareville Gazette](../images/AoC-08/wordlist.png)

To identify hidden directories and files, we use **Gobuster**, a directory enumeration tool that uses wordlists to discover resources hosted on a web server.

One particularly interesting discovery is `/admin`, which returns a `301` redirect to `/admin/`.

A `301` HTTP response indicates a permanent redirect. In this case, the server redirects requests to the version of the URL containing a trailing slash.

---

We navigate to the discovered administrative directory:

This reveals The Wareville Gazette's staff portal, confirming that directory enumeration successfully identified an additional application endpoint that was not immediately visible through the website's main navigation.

The staff portal remains behind authentication which requires us to take a second look for .env files. 

![Admin Portal](../images/AoC-08/admin.png)

Our second scan identifies `config.env`, which returns an HTTP `200` response. Environment configuration files can contain sensitive application information, making their exposure an important security consideration.

![Password Found](../images/AoC-08/password.png)

---

We enter the contents of this file into the Wareville Gazette's admin portal and gain entrance.

![Portal Entrance](../images/AoC-08/portal.png)

## Lessons Learned

This challenge introduced directory enumeration using Gobuster and demonstrated how wordlists can help uncover resources that aren't immediately visible through a website's navigation.

A few important takeaways:

- **Directory Enumeration:** Tools such as Gobuster automate the process of discovering directories and files hosted on a web server.
- **Wordlists:** The effectiveness of enumeration depends partly on the quality and coverage of the wordlist being used.
- **HTTP Status Codes:** Understanding response codes helps interpret enumeration results. For example, `200` indicates a successful response, `301` indicates a redirect, and `403` indicates that access is forbidden.
- **Sensitive Files:** Exposed configuration files, such as `.env` files, can potentially disclose sensitive application information and should be properly protected.

Overall, this challenge demonstrated how seemingly hidden web resources can be discovered through systematic enumeration and why properly restricting access to administrative endpoints and sensitive files is important for web application security.