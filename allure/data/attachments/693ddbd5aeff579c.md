# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-62af2ed9-b261-4236-b8f2-9815a9df86de` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-c83bfe4b-5197-4f83-af32-67c231db1baa` |
| 3 | `POST /v1/auth/token` | 200 | 54 | `qa-0011b7f2-eb77-4896-9bd7-548a872ed385` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-4708911c-3eb9-4aac-8f5d-771ec18b6ef6` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 37 | `qa-e9d84ac8-ca49-4cbb-9d13-9a4f84e34539` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-dc2e28a4-43b0-4520-8f95-1e0878bdf57c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-28109d9c-ef86-44e6-84d5-536c15f07e12` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-ec9d85c0-e243-4d27-a230-1941b131a7d6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-b13b0b5a-3175-4673-9c09-75e0ff1c415a` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-e7acd1de-c98c-4435-928a-dc3fa0a790f7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-62af2ed9-b261-4236-b8f2-9815a9df86de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62af2ed9-b261-4236-b8f2-9815a9df86de
Content-Type: application/json

--- request body ---
{"handle":"qa-86864a722466","displayName":"QA 86864a722466","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-62af2ed9-b261-4236-b8f2-9815a9df86de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 7
Location: /v1/accounts/qa-86864a722466
X-Served-Region: eu
Content-Length: 181

{"id":"acc_60cfc9ca-35f3-49c1-89f8-27ef2eea3802","handle":"qa-86864a722466","displayName":"QA 86864a722466","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.965038658Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c83bfe4b-5197-4f83-af32-67c231db1baa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c83bfe4b-5197-4f83-af32-67c231db1baa
Content-Type: application/json

--- request body ---
{"handle":"qa-58888731a766","displayName":"QA 58888731a766","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c83bfe4b-5197-4f83-af32-67c231db1baa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 7
Location: /v1/accounts/qa-58888731a766
X-Served-Region: eu
Content-Length: 181

{"id":"acc_14b1994b-758d-43b4-995a-dbfb14e50e17","handle":"qa-58888731a766","displayName":"QA 58888731a766","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.024404261Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0011b7f2-eb77-4896-9bd7-548a872ed385

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0011b7f2-eb77-4896-9bd7-548a872ed385
Content-Type: application/json

--- request body ---
{"handle":"qa-86864a722466","password":"****"}

--- response: 200 in 54 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-0011b7f2-eb77-4896-9bd7-548a872ed385
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_60cfc9ca-35f3-49c1-89f8-27ef2eea3802"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4708911c-3eb9-4aac-8f5d-771ec18b6ef6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4708911c-3eb9-4aac-8f5d-771ec18b6ef6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-58888731a766","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4708911c-3eb9-4aac-8f5d-771ec18b6ef6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/conversations/cnv_a34a2751-ada9-46ed-b07a-651a4fa4ca9f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a34a2751-ada9-46ed-b07a-651a4fa4ca9f","subject":"Error contract","status":"open","region":"eu","participants":["qa-86864a722466","qa-58888731a766"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.130746175Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_a34a2751-ada9-46ed-b07a-651a4fa4ca9f/messages
correlation: qa-e9d84ac8-ca49-4cbb-9d13-9a4f84e34539

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: c1a3952f-01d9-4c71-922c-5d6eae0f59ca
X-Correlation-Id: qa-e9d84ac8-ca49-4cbb-9d13-9a4f84e34539
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 37 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e9d84ac8-ca49-4cbb-9d13-9a4f84e34539
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_a34a2751-ada9-46ed-b07a-651a4fa4ca9f/messages","correlationId":"qa-e9d84ac8-ca49-4cbb-9d13-9a4f84e34539"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-dc2e28a4-43b0-4520-8f95-1e0878bdf57c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc2e28a4-43b0-4520-8f95-1e0878bdf57c
Content-Type: application/json

--- request body ---
{"handle":"qa-58888731a766","password":"****"}

--- response: 200 in 38 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc2e28a4-43b0-4520-8f95-1e0878bdf57c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_14b1994b-758d-43b4-995a-dbfb14e50e17"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-28109d9c-ef86-44e6-84d5-536c15f07e12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28109d9c-ef86-44e6-84d5-536c15f07e12
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-28109d9c-ef86-44e6-84d5-536c15f07e12
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-ec9d85c0-e243-4d27-a230-1941b131a7d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec9d85c0-e243-4d27-a230-1941b131a7d6
Content-Type: application/json

--- request body ---
{"handle":"qa-58888731a766","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ec9d85c0-e243-4d27-a230-1941b131a7d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ec9d85c0-e243-4d27-a230-1941b131a7d6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b13b0b5a-3175-4673-9c09-75e0ff1c415a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b13b0b5a-3175-4673-9c09-75e0ff1c415a
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b13b0b5a-3175-4673-9c09-75e0ff1c415a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-e7acd1de-c98c-4435-928a-dc3fa0a790f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7acd1de-c98c-4435-928a-dc3fa0a790f7
Content-Type: application/json

--- request body ---
{"handle":"qa-86864a722466","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7acd1de-c98c-4435-928a-dc3fa0a790f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e7acd1de-c98c-4435-928a-dc3fa0a790f7"}
```
