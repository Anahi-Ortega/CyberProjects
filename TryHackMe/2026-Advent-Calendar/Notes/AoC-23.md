# IAM Home Alone
## Introduction
"We finally know where he's hiding," Echo says, looking at the screen. "The Power Plant. That's his base of operations."

"Great, let's go!" McSkidy adds.

"Not so fast," says Echo, frowning at the screen. "The systems are in lockdown, and the controls are in a cloud account. It looks like Techo locked us out."

"Of course he did. But..." says McSkidy, tapping her chin. "...I think I have an old temp account somewhere. Maybe that could help."

Learning Objectives
- Enumerate IAM users, policies, and roles from the AWS Console
- Understand what IAM role assumption ("Switch Role") does and perform it
- Read objects out of an S3 bucket
- Use the Lambda console Test feature to run a function

To start the AWS environment, click the Cloud Details button at the top of the room, then click Generate Environment. When the environment is ready, use the Credentials tab to navigate to the AWS Console and log in. Ensure you are in the us-east-1 region.

Navigate to the AWS Console login form by using the link provided in the Credentials tab and fill in the form with the credentials.

## Enumeration 
"I am logged in!" McSkidy says. "Most likely, Techo ignored it as a service account. Now what?"

"Now we go on the offense," says Echo, smiling. "Before you touch anything, look around. Let's see what we can do and what we can leverage."

### Looking Around
We find and click on IAM > IAM users

Most of the accounts (including McSkidy's, Techo's, and Echo's) have no Groups or Policy attached.

> Theory: An IAM user is an identity in an AWS account, something a real person can sign in as. Every user can have permissions attached directly or through a group.

### Temporary Permissions
Starting with the temporary account, we open their permissions and expand the attached lab policy. `sts:AssumeRole` has two mentions: 
```
{
            "Action": [
                "sts:AssumeRole"
            ],
            "Resource": "arn:aws:iam::221482347989:role/PowerPlantAuditRole",
            "Effect": "Allow",
            "Sid": "AssumeRoleA"
        },
```
AND
```
{
            "Action": [
                "sts:AssumeRole"
            ],
            "Resource": "arn:aws:iam::221482347989:role/PowerPlantOpsRole",
            "Effect": "Allow",
            "Sid": "AssumeRoleB"
        }
```
"There," says Echo. "One real permission we might use: sts:AssumeRole and it is scoped to one role."

### Section Questions:
How many IAM users are there in total in this account? **6**

## Finding a Way 
"The policy states that I can assume some role. What actually is a role in this case?" McSkidy wonders.

"Different kind of identity," Echo says. "You do not log in directly, you become it, temporarily, if something already trusts you to."

> Theory: A role is an identity with its own permissions, but no password or login of its own. Instead, its trust policy lists exactly who is allowed to "become" it: a user, another role, or an AWS service. That's the key difference from a user: a role always has to be handed to you by something that trusts you.

### Tracking Down the Role 
We can now select IAM > Roles 

Here we search for the roles we found associated with the temp user and review the policy. 

Navigate to the Trust relationships tab and look at the trusted entities. This should match your temporary user.

"There you go!" Echo says. "You have permission to read a specific bucket and the appropriate trust."

### Section Question: 
What is the name of the first role you found? **PowerPlantAuditRole**

## Escalation
"Alright," says Echo. "Time to actually become it. Or better said, time to switch roles."

> Theory: Switch Role (the console version of sts:AssumeRole) temporarily swaps your active permissions for a role's, without logging out. Everything you do next happens as the role instead, until you switch back or the session expires.

### Becoming the Auditor
We switch the role by providing our Account ID and the PowerPlantAuditRole we found. 

"You're in. Now look for anything useful with your newfound role. Remember that you have S3 permissions now, so better start from there."

### Into the Vault
We have one bucket which includes four txt files. 

> Theory: The S3 service stores files as objects inside buckets. If a role's permissions allow it, you can open a bucket in the console the same way you'd browse a folder, and download or preview any object inside it.

In AWS lingo these are four objects in a bucket.

We download all four objects, review them and the first note that sticks out is the `ops-access.txt`: 
```
Ops role for PowerPlant systems: PowerPlantOpsRole
Assume it if you actually need to touch the controls.
```
We navigate back to the roles and find `PowerPlantOpsRole`. In the permissions we find: 
```
{
            "Action": [
                "lambda:GetFunction",
                "lambda:GetFunctionConfiguration",
                "lambda:InvokeFunction"
            ],
            "Resource": "arn:aws:lambda:us-east-1:221482347989:function:PowerPlantUnlock",
            "Effect": "Allow",
            "Sid": "ReadAndInvokeLabLambdaOnly"
        },
```
"Yes, this helps us move forward, you can actually run a Lambda function," adds Echo.

### Becoming Ops
We switch roles again and use the latest role discovered: `PowerPlantOpsRole`

### Section Questions: 
What is the access code you found inside the vault? **TechoWasHere99**

What is the name of the second role, the one found in the vault file? **PowerPlantOpsRole**

## Unlock
"Ha-HA, ops role can actually do something. And we found a password to work with," exclaims Echo.

We navigate to Lambda and select our `PowerPlantUnlock` function. 

>Theory: AWS Lambda runs a small piece of code on demand, without you managing a server. The console's Test form lets you run that code directly, feeding it whatever input you want and watching what it returns.

We can create a test event titled PowerPlantTest. 
The test fails and outputs if there is nothing passed within the event JSON: 
```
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
Now we try again with the following Event JSON: 
```
{
  "password":"TechoWasHere99"
}
```

The second set of results provide the following results: 
```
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

"That's it. We did it," McSkidy breathes. "We have unlocked everything."

### Section Question: 
What is the flag returned once the Power Plant is unlocked? **THM{th3_f1n4l_sh0wd0wn}**

## Epilogue
"We have regained full access to the Power Plant," Echo says, already heading for the door. "Quickly, he might still be inside."

McSkidy and Echo rush to the Power Plant, and enter...

What's Next?
Techo got in because his access was far bigger than it needed to be. Before the final showdown, or once the dust has settled, learn how to stop that from happening with these rooms:

