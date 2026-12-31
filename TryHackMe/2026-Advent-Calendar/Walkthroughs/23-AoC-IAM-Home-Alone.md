# IAM Home Alone
## Brief

Techo has locked the Power Plant's controls behind an AWS account. McSkidy has an old temporary account that still has access, so the plan is to use it to enumerate what's available, assume our way into more privileged roles, and unlock the plant's systems.

### Goals

- Enumerate IAM users, policies, and roles from the AWS Console.
- Read objects out of an S3 bucket.
- Use the Lambda console Test feature to run a function.

### Clues Provided

We are provided the AWS login and password.

## Walkthrough

### Step 1: Log in to the AWS Console

We generate the environment from the room's Cloud Details panel and use the Credentials tab to reach the AWS Console login form, confirming we're in the `us-east-1` region before signing in with the provided credentials.

![AWS Login](../images/AoC-23/AWS%20login.png)

### Step 2: Enumerate IAM users

Navigating to **IAM > Users**, we find six IAM users in total, including McSkidy's, Techo's, and Echo's. Most have no Groups or Policy attached directly.

![Users](../images/AoC-23/users.png)

### Step 3: Review the temp account's permissions

Opening the temporary account's attached policy, we find a single usable permission: `sts:AssumeRole`, scoped to two specific roles:

```json
{
    "Action": ["sts:AssumeRole"],
    "Resource": "arn:aws:iam::221482347989:role/PowerPlantAuditRole",
    "Effect": "Allow",
    "Sid": "AssumeRoleA"
},
{
    "Action": ["sts:AssumeRole"],
    "Resource": "arn:aws:iam::221482347989:role/PowerPlantOpsRole",
    "Effect": "Allow",
    "Sid": "AssumeRoleB"
}
```

![Temp User Policy](../images/AoC-23/temp.png)

### Step 4: Track down the first role

Under **IAM > Roles**, we locate `PowerPlantAuditRole` and check its **Trust relationships** tab. The trusted entity matches our temporary user, confirming we're allowed to assume it.

![Trust Relationships](../images/AoC-23/trust-relationship.png)

The roles access also tells us it has access to an s3 bucket. 

![Bucket Access](../images/AoC-23/buckets.png)

### Step 5: Switch to PowerPlantAuditRole

Using Switch Role, we provide the Account ID and `PowerPlantAuditRole`. Our active permissions now include S3 access.

![Switch User to PowerPlantAuditRole](../images/AoC-23/role-switching.png)

### Step 6: Read the S3 bucket

We find one bucket containing four text objects, download all four, and review them. 

![Objects](../images/AoC-23/bucket-contents.png)

One stands out, `ops-access.txt`:

```
Ops role for PowerPlant systems: PowerPlantOpsRole
Assume it if you actually need to touch the controls.
```

We take note of the contents of another: 

![Password.txt object](../images/AoC-23/password-object.png)

### Step 7: Inspect the second role

Back in **IAM > Roles**, `PowerPlantOpsRole`'s permissions show:

```json
{
    "Action": [
        "lambda:GetFunction",
        "lambda:GetFunctionConfiguration",
        "lambda:InvokeFunction"
    ],
    "Resource": "arn:aws:lambda:us-east-1:221482347989:function:PowerPlantUnlock",
    "Effect": "Allow",
    "Sid": "ReadAndInvokeLabLambdaOnly"
}
```

This role can read and invoke a specific Lambda function: `PowerPlantUnlock`.

### Step 8: Switch to PowerPlantOpsRole

We switch roles again, this time to `PowerPlantOpsRole`, which replaces our active permissions with its Lambda access.

![Switching Roles to PowerPlantOpsRole](../images/AoC-23/switching-roles-again.png)

### Step 9: Test the Lambda function without a password

In **Lambda**, we open `PowerPlantUnlock` and create a test event named `PowerPlantTest`. 

![Creating Test Event](../images/AoC-23/test.png)

Run with an empty event JSON, it fails:

```json
{
  "status": "ACCESS DENIED",
  "message": "Invalid or missing access code. PowerPlant systems remain locked.",
  "components": [
    "[ ] Reactor Core - LOCKED",
    "[ ] Cooling System - LOCKED",
    "[ ] Turbine Control - LOCKED",
    "[ ] Main Gate - LOCKED",
    "[ ] Security Doors - LOCKED"
  ]
}
```

### Step 10: Supply the access code from the vault

The access code recovered from the S3 bucket's files was `TechoWasHere99`. Running the function again with:

```json
{
  "password": "TechoWasHere99"
}
```

returns:

```json
{
  "status": "ACCESS GRANTED",
  "components": [
    "[X] Reactor Core - UNLOCKED",
    "[X] Cooling System - UNLOCKED",
    "[X] Turbine Control - UNLOCKED",
    "[X] Main Gate - UNLOCKED",
    "[X] Security Doors - UNLOCKED"
  ],
  "flag": "THM{th3_f1n4l_sh0wd0wn}"
}
```

The Power Plant is unlocked.

![Power Plant Unlocked](../images/AoC-23/test-results-2.png)

## Lessons Learned

1. **A user with almost no direct permissions can still be dangerous.** The temp account held no policies of its own beyond `sts:AssumeRole`, but that single permission was the entire chain needed to reach two roles, an S3 bucket, and a Lambda function.
2. **Roles are handed to you, not held by you.** Unlike a user, a role has no login of its own; a trust policy decides exactly who can assume it. Checking the Trust relationships tab is what confirmed the temp account was actually allowed to become `PowerPlantAuditRole`.
3. **Least-privilege scoping failed here, and that was the whole vulnerability.** The AssumeRole permission was scoped to two specific roles rather than `*`, but those two roles together still formed a complete path from a near-permission-less account to full operational control. Scoping a permission narrowly doesn't help if the narrow targets still chain into everything.
4. **Object storage can leak the next credential.** The S3 bucket wasn't holding plant data; it was holding a plaintext note pointing to the next role and, separately, the password that role needed. Treat any readable bucket as a potential source of secrets, not just files.
5. **Role chaining is a privilege-escalation path, not just a convenience feature.** Each `Switch Role` step looked like a small, reasonable action on its own (audit access, then ops access), but stringing them together is exactly how an attacker — or in this case, two curious defenders — walks from minimal access to full control.
6. **A Lambda function with no authentication isn't actually unauthenticated; its invoking identity is the check.** `PowerPlantUnlock` didn't verify who was calling it beyond IAM permissions, so the real gate was entirely the password string inside the event JSON. Anyone able to invoke the function and holding that one string could unlock the plant.