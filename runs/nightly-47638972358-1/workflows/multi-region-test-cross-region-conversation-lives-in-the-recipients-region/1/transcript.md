# Transcript: A cross-region conversation is stored in the recipient's region, for both sides

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#crossRegionConversationLivesInTheRecipientsRegion` |
| Features | FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 375 | `qa-f398839d-f8ff-48df-9e6b-78f746866cb0` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-ee18b716-1760-4dcb-91c6-096666775b0e` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-415c988b-e99f-4800-9612-22fb0c11ca65` |
| 4 | `POST /v1/conversations` | 201 | 56 | `qa-44074f34-cc78-437b-8e79-99a35f57562b` |
| 5 | `GET /v1/conversations/{id}` | 200 | 28 | `qa-2388aedc-ce33-4269-9b7b-89f463ccce06` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-a6eb9b80-897a-4cf4-b7e6-11ba43dccfda` |
| 7 | `GET /v1/conversations/{id}` | 200 | 8 | `qa-2c6a70d1-a5b9-4ffe-b373-4c0c3372a0df` |
| 8 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-e1835bd2-b64e-446c-88e6-3459ac47d4a5` |
| 9 | `POST /v1/auth/token` | 401 | 16 | `qa-ba638f92-7569-43a2-a03c-d5c2830d1b87` |
| 10 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-c8fc9f15-3f7d-4919-9239-94cd76bd3001` |
| 11 | `POST /v1/auth/token` | 401 | 34 | `qa-d10ca286-84ac-40a1-98af-a1e62e7b1903` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f398839d-f8ff-48df-9e6b-78f746866cb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f398839d-f8ff-48df-9e6b-78f746866cb0
Content-Type: application/json

--- request body ---
{"handle":"qa-c6f6dd4c9803","displayName":"QA c6f6dd4c9803","password":"****","region":"in"}

--- response: 201 in 375 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f398839d-f8ff-48df-9e6b-78f746866cb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-c6f6dd4c9803
X-Served-Region: in
Content-Length: 181

{"id":"acc_9f01041b-be80-4ac7-8ad6-e91ee720d2d2","handle":"qa-c6f6dd4c9803","displayName":"QA c6f6dd4c9803","region":"in","role":"user","createdAt":"2026-12-06T10:32:55.680273571Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ee18b716-1760-4dcb-91c6-096666775b0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee18b716-1760-4dcb-91c6-096666775b0e
Content-Type: application/json

--- request body ---
{"handle":"qa-178f596a2789","displayName":"QA 178f596a2789","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee18b716-1760-4dcb-91c6-096666775b0e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Location: /v1/accounts/qa-178f596a2789
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f230a563-0ade-4ff2-a54f-0e16a075bef3","handle":"qa-178f596a2789","displayName":"QA 178f596a2789","region":"eu","role":"user","createdAt":"2026-12-06T10:32:56.041127074Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-415c988b-e99f-4800-9612-22fb0c11ca65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-415c988b-e99f-4800-9612-22fb0c11ca65
Content-Type: application/json

--- request body ---
{"handle":"qa-c6f6dd4c9803","password":"****"}

--- response: 200 in 34 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-415c988b-e99f-4800-9612-22fb0c11ca65
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9f01041b-be80-4ac7-8ad6-e91ee720d2d2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-44074f34-cc78-437b-8e79-99a35f57562b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44074f34-cc78-437b-8e79-99a35f57562b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-178f596a2789","subject":"Across regions","message":"Namaste"}

--- response: 201 in 56 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-44074f34-cc78-437b-8e79-99a35f57562b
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
X-Served-Region: in
Location: /v1/conversations/cnv_847e7528-f8c3-49d7-b44b-8a25d62cf8d4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_847e7528-f8c3-49d7-b44b-8a25d62cf8d4","subject":"Across regions","status":"open","region":"eu","participants":["qa-c6f6dd4c9803","qa-178f596a2789"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:32:56.166684961Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_847e7528-f8c3-49d7-b44b-8a25d62cf8d4
correlation: qa-2388aedc-ce33-4269-9b7b-89f463ccce06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2388aedc-ce33-4269-9b7b-89f463ccce06
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-2388aedc-ce33-4269-9b7b-89f463ccce06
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
X-Served-Region: in
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_847e7528-f8c3-49d7-b44b-8a25d62cf8d4","subject":"Across regions","status":"open","region":"eu","participants":["qa-c6f6dd4c9803","qa-178f596a2789"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:32:56.166684961Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a6eb9b80-897a-4cf4-b7e6-11ba43dccfda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6eb9b80-897a-4cf4-b7e6-11ba43dccfda
Content-Type: application/json

--- request body ---
{"handle":"qa-178f596a2789","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6eb9b80-897a-4cf4-b7e6-11ba43dccfda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f230a563-0ade-4ff2-a54f-0e16a075bef3"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_847e7528-f8c3-49d7-b44b-8a25d62cf8d4
correlation: qa-2c6a70d1-a5b9-4ffe-b373-4c0c3372a0df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c6a70d1-a5b9-4ffe-b373-4c0c3372a0df
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c6a70d1-a5b9-4ffe-b373-4c0c3372a0df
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_847e7528-f8c3-49d7-b44b-8a25d62cf8d4","subject":"Across regions","status":"open","region":"eu","participants":["qa-c6f6dd4c9803","qa-178f596a2789"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-06T10:32:56.166684961Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e1835bd2-b64e-446c-88e6-3459ac47d4a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1835bd2-b64e-446c-88e6-3459ac47d4a5
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e1835bd2-b64e-446c-88e6-3459ac47d4a5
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-ba638f92-7569-43a2-a03c-d5c2830d1b87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba638f92-7569-43a2-a03c-d5c2830d1b87
Content-Type: application/json

--- request body ---
{"handle":"qa-178f596a2789","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba638f92-7569-43a2-a03c-d5c2830d1b87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ba638f92-7569-43a2-a03c-d5c2830d1b87"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c8fc9f15-3f7d-4919-9239-94cd76bd3001

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8fc9f15-3f7d-4919-9239-94cd76bd3001
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c8fc9f15-3f7d-4919-9239-94cd76bd3001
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
X-Served-Region: in
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-d10ca286-84ac-40a1-98af-a1e62e7b1903

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d10ca286-84ac-40a1-98af-a1e62e7b1903
Content-Type: application/json

--- request body ---
{"handle":"qa-c6f6dd4c9803","password":"****"}

--- response: 401 in 34 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d10ca286-84ac-40a1-98af-a1e62e7b1903
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d10ca286-84ac-40a1-98af-a1e62e7b1903"}
```
