# Last Cookie Standing
## Brief
At first, the attacks seemed random: hidden pages, broken access controls, suspicious login attempts, and unusual web requests. As more alerts arrive, however, a pattern begins to emerge. The GET Bandits are systematically working through Wareville’s web applications, testing them endpoint by endpoint.

However, the portal records reveal something unusual: a single report has generated multiple valid investigation tokens. Rather than bypassing security checks, the GET Bandits exploited a timing flaw in the backend's token-generation process.
### Goals 
- Identify the sensitive web request responsible for issuing an investigation token.
- Use a Python script to test an endpoint with concurrent requests and confirm vulnerable behaviour.

### Clues Provided
The Wareville Incident Review Portal is availble at `http://MACHINE_IP/`.

`/api/reports/12/issue-token` - directs the request to the token generation endpoint
`12` - the ID of the report processed
```
POST /api/reports/##/issue-token
```

## Walkthrough

## Lessons Learned
