# Let Myself In
## Brief
If the Bandits' files are there for the taking, she's going in after them the exact same way they did. No key. No password. It's time to sneak past the front door.

### Goals
- Bypass a login page using a basic SQL injection payload.

### Clues Provided
The instructional portion provides the following SQL query:

```sql
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';
```

## Walkthrough
We launch the website and are presented with a login page.

![First Login](../images/AoC-10/First%20Login.png)

The website includes an SQL preview panel that we can use to understand how our input interacts with the underlying SQL query.

Our goal is to replicate the query structure provided in the instructional. To accomplish this, we can experiment with the login fields and observe how our inputs affect the SQL preview.

![Query Review](../images/AoC-10/query-pane.png)


### Understanding the Injection

There are two important components to understand:

- **`OR 1=1`**: This introduces a condition that always evaluates to TRUE. As a result, the username condition no longer restricts the query to a specific account.
- **`--`**: This is an SQL comment operator. It causes the remaining portion of the query to be treated as a comment, effectively ignoring the password condition.

By combining these two components, we can manipulate the original query and bypass the intended authentication checks.

### Executing the Injection

Now that we understand how the query is constructed, we can enter the appropriate payload into the login form.

The username field receives:

```sql
' OR 1=1 -- 
```

Once the fields are populated, we submit the form.

We're in!

![Logged In](../images/AoC-10/logged-in.png)

The SQL injection successfully bypasses the login page without requiring valid credentials.

**Flag:**

```text
THM{SN34K3D_P45T_TH3_FR0NT_D00R}
```

## Lessons Learned

This challenge introduced SQL injection (SQLi) and demonstrated how improperly handling user input can expose authentication mechanisms to manipulation.

A few important takeaways:

- **SQL Injection:** Occurs when an application incorporates user input into SQL queries without properly handling or separating that input from the query structure.
- **Boolean Conditions:** Expressions such as `1=1` always evaluate to TRUE and can be used to manipulate SQL query logic.
- **SQL Comments:** The `--` operator allows an attacker to comment out the remaining portion of a query, potentially bypassing additional conditions such as password verification.
- **Authentication Bypass:** Improperly constructed SQL queries can allow attackers to bypass login mechanisms without possessing legitimate credentials.

### Prevention

Developers can reduce the risk of SQL injection by implementing appropriate security practices:

- **Parameterized Queries:** Use prepared statements to separate SQL commands from user-supplied data.
- **Input Validation:** Validate user input against expected formats and requirements.
- **Least Privilege:** Restrict database accounts to only the permissions necessary for their intended functionality.
- **Error Handling:** Avoid exposing detailed database errors that could reveal information about the underlying application or database structure.

Ultimately, this challenge demonstrated how a small modification to user input can fundamentally change the logic of an SQL query. It reinforced the importance of properly handling user input and implementing secure database interactions.