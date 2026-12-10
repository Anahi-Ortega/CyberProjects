# Next Door Neighbour
## Brief
Investigate the Wareville Gazette subscriber portal to identify potential insecure direct object references (IDOR) and understand how attackers can exploit improperly configured access controls.
### Goals
- Accessing another user's private information by modifying an identifier.


### Clues Provided

McSkidy's subscriber account
```
mcskidy:h0meAl0ne2026
```

## Walkthrough

### Accessing the Subscriber Portal

We begin by signing into the Wareville Gazette subscriber portal using McSkidy's account credentials.


After logging in, we are presented with our account information.

![McSkidy Login](../images/AoC-09/logged-in.png)

The URL contains the following structure:

```text
http://MACHINE_IP/account.php?user_id=[##]
```

In this case, `user_id` determines which subscriber account is displayed.

### Exploiting the IDOR Vulnerability

Since the application uses a numerical identifier to retrieve account information, we can manipulate that value to access other subscribers' accounts.
![User-4](../images/AoC-09/4.png)
![User-50](../images/AoC-09/50.png)
![User-99](../images/AoC-09/99.png)


By changing the identifier, we are able to retrieve different subscriber records without having to authenticate as those individual users.

This indicates that the application is not properly validating whether the authenticated user has permission to access the requested account.

### Accessing the Head of Security's Account

We continue working our way down through the available user IDs until reaching:

```text
user_id=1
```

![User-1](../images/AoC-09/security-account.png)

This account belongs to the Gazette's head of security.

By accessing the account, we discover private account notes containing a flag and additional information about the activity taking place in Wareville.

The flag is:

```text
THM{n3v3r_ch3ck3d_th3_t1ck3t}
```

This confirms that we successfully exploited an IDOR vulnerability to access another subscriber's private information.

## Lessons Learned

This challenge demonstrated how improperly implemented access controls can expose sensitive information belonging to other users, even when an application requires authentication.

A few important takeaways:

- **IDOR Vulnerabilities:** Applications must verify that users are authorized to access the specific records or resources they request.
- **URL Parameters:** Identifiers exposed in URL parameters can become targets for manipulation when applications fail to implement proper authorization checks.
- **Authentication vs. Authorization:** Successfully logging into an application does not automatically grant permission to access every resource.
- **Identifier Obfuscation:** Encoding or randomizing identifiers can make enumeration more difficult, but neither approach replaces proper authorization controls.
- **Server-Side Validation:** Authorization must be enforced by the server for every relevant request, regardless of what restrictions are implemented in the browser.

One particularly interesting takeaway is how easily a seemingly minor oversight can expose sensitive information. In this case, changing a single numerical value in a URL was enough to access another subscriber's private account notes.

The challenge reinforced the importance of implementing authorization checks at the individual resource level rather than assuming that authentication alone provides sufficient protection.