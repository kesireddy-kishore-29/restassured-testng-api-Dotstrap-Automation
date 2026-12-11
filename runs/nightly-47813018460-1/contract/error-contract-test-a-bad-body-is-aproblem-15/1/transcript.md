# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[15]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 80 | `qa-73d5d0d9-c92e-4c7c-83b7-9d32a4444feb` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-1b74b9ff-2d2f-4236-a2c1-4c7376b4ca2b` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-a9bf62fd-e54e-4563-9689-56deed2c825c` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-cab18d8b-bdd3-40aa-b538-db0c92ba1633` |
| 5 | `POST /v1/credits/purchases` | 400 | 19 | `qa-119caa05-a2bc-4ef0-a840-afb43d67fc5d` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-ed95b72d-0482-46b4-ab9c-2611ca1fea11` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-7897f3de-b914-4d3f-affc-8fbe69214f9e` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-625aa060-f3f5-4e15-a53c-f782a5205ea9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-006cc7e4-a58e-412c-9a3d-0e66b3b009f6` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-1edf4cd7-af6d-4e10-8551-71ef1e4a80d5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-73d5d0d9-c92e-4c7c-83b7-9d32a4444feb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73d5d0d9-c92e-4c7c-83b7-9d32a4444feb
Content-Type: application/json

--- request body ---
{"handle":"qa-c3da1a354300","displayName":"QA c3da1a354300","password":"****","region":"eu"}

--- response: 201 in 80 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-73d5d0d9-c92e-4c7c-83b7-9d32a4444feb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 6
Location: /v1/accounts/qa-c3da1a354300
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a153d0f4-e38a-4968-87ba-b5becb9a40dc","handle":"qa-c3da1a354300","displayName":"QA c3da1a354300","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.511853660Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1b74b9ff-2d2f-4236-a2c1-4c7376b4ca2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b74b9ff-2d2f-4236-a2c1-4c7376b4ca2b
Content-Type: application/json

--- request body ---
{"handle":"qa-19b19f93fd7a","displayName":"QA 19b19f93fd7a","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b74b9ff-2d2f-4236-a2c1-4c7376b4ca2b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 6
Location: /v1/accounts/qa-19b19f93fd7a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e58fdafc-b01f-4974-b080-883b4cf07ad7","handle":"qa-19b19f93fd7a","displayName":"QA 19b19f93fd7a","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.592312644Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a9bf62fd-e54e-4563-9689-56deed2c825c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9bf62fd-e54e-4563-9689-56deed2c825c
Content-Type: application/json

--- request body ---
{"handle":"qa-c3da1a354300","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9bf62fd-e54e-4563-9689-56deed2c825c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a153d0f4-e38a-4968-87ba-b5becb9a40dc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cab18d8b-bdd3-40aa-b538-db0c92ba1633

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cab18d8b-bdd3-40aa-b538-db0c92ba1633
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-19b19f93fd7a","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-cab18d8b-bdd3-40aa-b538-db0c92ba1633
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
Location: /v1/conversations/cnv_5480e6b6-99c3-494d-af78-015d129c5c36
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5480e6b6-99c3-494d-af78-015d129c5c36","subject":"Error contract","status":"open","region":"eu","participants":["qa-c3da1a354300","qa-19b19f93fd7a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:52.648518364Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-119caa05-a2bc-4ef0-a840-afb43d67fc5d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-418b1278c6564ec79e217846fec95c0e
X-Correlation-Id: qa-119caa05-a2bc-4ef0-a840-afb43d67fc5d
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-119caa05-a2bc-4ef0-a840-afb43d67fc5d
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
Content-Length: 262

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-119caa05-a2bc-4ef0-a840-afb43d67fc5d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ed95b72d-0482-46b4-ab9c-2611ca1fea11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed95b72d-0482-46b4-ab9c-2611ca1fea11
Content-Type: application/json

--- request body ---
{"handle":"qa-19b19f93fd7a","password":"****"}

--- response: 200 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed95b72d-0482-46b4-ab9c-2611ca1fea11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e58fdafc-b01f-4974-b080-883b4cf07ad7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7897f3de-b914-4d3f-affc-8fbe69214f9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7897f3de-b914-4d3f-affc-8fbe69214f9e
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7897f3de-b914-4d3f-affc-8fbe69214f9e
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
correlation: qa-625aa060-f3f5-4e15-a53c-f782a5205ea9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-625aa060-f3f5-4e15-a53c-f782a5205ea9
Content-Type: application/json

--- request body ---
{"handle":"qa-19b19f93fd7a","password":"****"}

--- response: 401 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-625aa060-f3f5-4e15-a53c-f782a5205ea9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-625aa060-f3f5-4e15-a53c-f782a5205ea9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-006cc7e4-a58e-412c-9a3d-0e66b3b009f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-006cc7e4-a58e-412c-9a3d-0e66b3b009f6
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-006cc7e4-a58e-412c-9a3d-0e66b3b009f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-1edf4cd7-af6d-4e10-8551-71ef1e4a80d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1edf4cd7-af6d-4e10-8551-71ef1e4a80d5
Content-Type: application/json

--- request body ---
{"handle":"qa-c3da1a354300","password":"****"}

--- response: 401 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1edf4cd7-af6d-4e10-8551-71ef1e4a80d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1edf4cd7-af6d-4e10-8551-71ef1e4a80d5"}
```
