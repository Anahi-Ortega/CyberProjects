# Last Cookie Standing
## Brief
At first, the attacks seemed random: hidden pages, broken access controls, suspicious login attempts, and unusual web requests. As more alerts arrive, however, a pattern begins to emerge. The GET Bandits are systematically working through Wareville's web applications, testing them endpoint by endpoint.

However, the portal records reveal something unusual: a single report has generated multiple valid investigation tokens. Rather than bypassing security checks, the GET Bandits exploited a timing flaw in the backend's token-generation process.

### Goals
- Identify the sensitive web request responsible for issuing an investigation token.
- Use a Python script to test an endpoint with concurrent requests and confirm vulnerable behaviour.

### Clues Provided
The Wareville Incident Review Portal is available at `http://MACHINE_IP/`.

`/api/reports/12/issue-token` - directs the request to the token generation endpoint  
`12` - the ID of the report processed

```
POST /api/reports/##/issue-token
```

The following python script: 
```python
import concurrent.futures
import requests 

URL = "http://MACHINE_IP/api/reports/12/issue-token" # defines the endpoint

def issue_token():
    response = requests.post(URL) # defines the requests as POST requests
    return response.json()

with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
    results = list(executor.map(lambda _: issue_token(), range(10))) # fires ten requests

for result in results:
    print(result)
```
## Walkthrough
### Step 1: Explore the portal and issue a token normally
The portal displays a report that the AI-assisted reviewer has classified as high risk.

![Poratl first look](../images/AoC-12/portal.png)
Clicking **Issue Investigation Token** sends a single request. If it is approved, the portal generates a temporary token, and the report status changes:

```
Before: Token issued: No
After:  Token issued: Yes
```
![Token request](../images/AoC-12/token.png)

Requesting a token again is rejected, since the backend correctly prevents a duplicate when requests arrive one at a time, in sequence.

Clicking **Reset Lab** restores the report to its original state, so we can confirm the token has been removed before testing further.

### Step 2: Identify the sensitive request
Watching the network traffic while clicking **Issue Investigation Token** shows the browser sending:

```
POST /api/reports/12/issue-token
```

Breaking this down:

- **`POST`** tells the server we are performing an action that may change application data, rather than just reading something.
- **`/api/reports/12/issue-token`** directs the request to the token-generation endpoint.
- **`12`** is the ID of the report being processed.

This is the single request responsible for issuing a token, and the one we need to send concurrently to test for a race condition.

### Step 3: Send concurrent requests
Sequential requests behaved correctly, so the next step is to see what happens when several requests reach the backend at nearly the same time. 

We create the following Python script in our machine: 
![Python script](../images/AoC-12/script.png)

> To create the file we follow these steps:   
> `touch request.py` - this creates the python file called request. You can use any name you prefer simply replace request with the name you choose.  
> ` vim request.py` - this opens our terminal based text editor. To begin typing in vim we must press `i`, we can then paste the the script we are provided or type our script manually. Once the script is written you will press `Esc` and `:wq` to write (or save your edits) and quit/close the editor.

And run the script from our terminal: 
```
python request.py
```

The concurrent test, multiple requests passed the initial validation before the report's state was updated. 

![Request script in use](../images/AoC-12/script-token-reproduced.png)

As a result, the backend generated several valid investigation tokens for the same report.

This confirms a race condition in the backend's token-generation logic. The AI-assisted reviewer worked as intended; the flaw is entirely in how the backend enforces (or fails to enforce) its own rule under concurrent load.

### Step 4: Capture the proof
Running the script against the report and reviewing the responses shows more than one successful token issuance for report `12`, which is the vulnerable behaviour we set out to confirm. 

The portal reveals a flag once multiple tokens have been generated for the same report, which confirms the exploit:
![Flag-Revealed](../images/AoC-12/flag-toke.png)


## Lessons Learned
1. **A race condition is a timing bug, not a logic bypass.** The GET Bandits didn't defeat any security check directly; they exploited the gap between the check and the update.
2. **"Check, then act" is unsafe under concurrency.** Any flow that reads state, decides something, and then writes new state needs to treat that sequence as one atomic unit, or a second request can slip through the gap.
3. **An AI recommendation is not an enforcement mechanism.** The classifier did its job correctly. Recommending an action and safely executing that action are two different responsibilities, and only the backend can guarantee the second one.
4. **Sequential testing alone will hide this class of bug.** Clicking a button once, or testing requests one at a time, looked completely correct. The flaw only appeared once concurrent requests were sent deliberately.
5. **State-changing endpoints deserve extra scrutiny.** `POST`, `PUT`, `PATCH`, and `DELETE` requests change data, which makes them the ones worth testing for race conditions; a `GET` request that only reads data is far less likely to be affected.
6. **Defenders should watch for the fix, not just the exploit.** Atomic operations, database-level locking, uniqueness constraints, and idempotency controls all accomplish the same goal: making sure concurrent requests can't both "win."
7. **Faster tooling widens the window.** A basic threaded script was enough to prove the vulnerability here, but tools built specifically for timing attacks (such as Turbo Intruder or an asyncio-based client) give finer control over request bursts and can catch race conditions with a narrower window.