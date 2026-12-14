# Last Cookie Standing
## Introduction
At first, the attacks seemed random: hidden pages, broken access controls, suspicious login attempts, and unusual web requests. As more alerts arrive, however, a pattern begins to emerge. The GET Bandits are systematically working through Wareville’s web applications, testing them endpoint by endpoint.

Its AI-assisted incident reviewer classifies each report and recommends whether a temporary investigation token should be issued. Under normal conditions, each report should receive only one token.

Learning Objectives
By the end of this room, you will be able to:

- Explain how race conditions occur when concurrent requests access and modify the same backend state.
- Identify the sensitive web request responsible for issuing an investigation token.
- Use a Python script to test an endpoint with concurrent requests and confirm vulnerable behaviour.

## Race Conditions
### What Is a Race Condition?
Imagine two people request the same cookie at the same time. Each request first checks whether the cookie is still available, and because the system has not yet recorded the first claim, both checks return yes. The result is that both elves are told they have successfully claimed the same cookie, even though only one exists.

**Race condition:** - multiple requests interact with the same resource before the application finishes updating its state. 

The GET Bandits are not manipulating the AI-assisted reviewer. The classifier analyses the report and recommends whether an investigation token should be issued, but the backend controls token creation.

The race condition occurs because multiple requests can pass the initial check before the report is marked as processed, allowing more than one token to be generated.

### Exploring the Portal
The portal will display a suspicious report that the AI-assisted reviewer has classifies as high risk: 
```
```
The backend still determines whether a token can be created. Click Issue Investigation Token once. If the request is approved, the portal generates a temporary token, and the report status changes from:
```
Before: Token issued: No
After:  Token issued: Yes
```
If we request the token again, the backend rejects this second attempt to prevent duplicates when the requests are processed sequentially.

We will click reset lab to restore the report to its original state and verify that the token has been removed. 

Now we will see what happens when multiple requests arrive almost simultaneously.

### Finding the Sensitive Request 
Issue Investigation Token, the browser sends a request to the portal's backend. In simple terms, the request tells the server to perform the token-generation action:
```
POST /api/reports/12/issue-token
```
Breaking down this request: 
`POST` - lets the server know that we will be performing an action that may change application data
`/api/reports/12/issue-token` - directs the request to the token generation endpoint
`12` - the ID of the report processed

### Sending Concurrent Requests
We'll use the following Python script to test what happens when multiple requests reach the backend nearly simultaneously:
```
import concurrent.futures
import requests

URL = "http://MACHINE_IP/api/reports/12/issue-token"

def issue_token():
    response = requests.post(URL)
    return response.json()

with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
    results = list(executor.map(lambda _: issue_token(), range(10)))

for result in results:
    print(result)
```
In a correctly protected application, only one request should generate a token. In the vulnerable portal, multiple requests may succeed, allowing several valid investigation tokens to be created for the same report.
### What Happened
**Expected behaviour:**

The backend should allow only one request to generate an investigation token. Once the report is processed, any subsequent attempt should be rejected.

The application must preserve a simple rule: One report can have only one valid investigation token.

**Actual behaviour:**

During the concurrent test, multiple requests passed the initial validation before the report state was updated. As a result, the backend generated several valid investigation tokens for the same report.

This demonstrates a race condition in the backend's token-generation logic. The AI-assisted reviewer provided the recommendation as intended, but the application failed to enforce the one-token-per-report rule.
### How Do We Fix It?
Preventing this race condition requires the backend to enforce the token-generation rule safely, even when multiple requests arrive simultaneously.

Common mitigations include:

- Atomic operations: Handle validation and state changes as a single indivisible operation, preventing other requests from interfering between these steps.
- Database locking: Coordinate concurrent access to prevent multiple requests from processing the same report simultaneously.
- Transactions and uniqueness constraints: Maintain consistent database records and enforce the one-token-per-report rule.
- Idempotency controls: Ensure that repeated requests for the same logical operation do not generate additional tokens.
- Regardless of the mitigation used, the backend must guarantee that only one investigation token can be issued per report, even under concurrent requests.

### Section Questions
What type of vulnerability can happen when multiple requests interact with the same resource at nearly the same time? **Race Condition**



What makes a race condition possible when several requests reach the same resource before the backend updates its state? **Timing**

How many investigation tokens should one report generate? **One**

What HTTP method is used to issue the token? **POST**

Is the AI classifier the root cause of this vulnerability (yea/nay)? **Nay**

What flag is revealed after you generate multiple investigation tokens for the same report? **THM{one_token_too_many}**

## The Race is Over
McSkidy uncovered the GET Bandits' trick: a race condition in the portal's backend that allowed multiple investigation tokens to be issued for a single report.

Key takeaway: AI can recommend an action, but the backend must enforce security rules consistently, even when multiple requests arrive simultaneously.


### What's Next?
### Debrief
**WIN**
The learner ran a Python script that issued concurrent POSTs to the token endpoint, reproducing the race condition against the report.

Reproducing the timing window is the core step in demonstrating a race condition on a state-changing endpoint.

Flow:
- Wrote request.py with concurrent POSTs
- Ran script against the portal
- Received responses from the issue-token endpoint

**Improvement**
Two early runs of the concurrency script failed before the learner fixed the interpreter path. Confirming the runtime and dependencies first avoids this wasted cycle.

Flow:
- Run script with wrong interpreter
- Script fails with exit code 1
- Learner installed package and retried

**Action Points**
• Use a faster concurrency tool next time
  Turbo Intruder or an asyncio-based client gives precise control over request bursts and widens the collision window.
  
My recap: https://tryhackme.com/adventofcyber26/recap/shared?ref=ba6435f18ee6