# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-583ab19c-77e1-4878-a519-6242e562e725` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-e264ff17-4573-40be-91e4-5a25d98e07d7` |
| 3 | `POST /v1/auth/token` | 200 | 13 | `qa-d707054e-96a8-4c92-ac1d-4465c9cd86cf` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-5502bb07-35b5-4a24-b0f9-9a4845872eb0` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 12 | `qa-f89d02c8-0782-407c-9f13-711f46647ded` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-219d7e09-2867-4541-aa81-bd70c8530b7b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-135d75f5-d2ae-4c5a-a23e-f3fb999e38c0` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-ff37f5e9-dfc1-48bc-8da1-47f936a8a3d3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-7d2e7807-f5c2-4ea6-b5c5-1d70004f7b64` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-6eb12e29-6c83-4b3c-b3a2-bc308a2fbadc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-583ab19c-77e1-4878-a519-6242e562e725

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-583ab19c-77e1-4878-a519-6242e562e725
Content-Type: application/json

--- request body ---
{"handle":"qa-0b787e84fbdb","displayName":"QA 0b787e84fbdb","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-583ab19c-77e1-4878-a519-6242e562e725
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 8
Location: /v1/accounts/qa-0b787e84fbdb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5b92ad61-e1f9-45fb-8089-c004485a8927","handle":"qa-0b787e84fbdb","displayName":"QA 0b787e84fbdb","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.678683902Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e264ff17-4573-40be-91e4-5a25d98e07d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e264ff17-4573-40be-91e4-5a25d98e07d7
Content-Type: application/json

--- request body ---
{"handle":"qa-9a925c6abcd9","displayName":"QA 9a925c6abcd9","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e264ff17-4573-40be-91e4-5a25d98e07d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 8
Location: /v1/accounts/qa-9a925c6abcd9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_78478a53-a002-4fca-b7fb-202c7cde9471","handle":"qa-9a925c6abcd9","displayName":"QA 9a925c6abcd9","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.697707205Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d707054e-96a8-4c92-ac1d-4465c9cd86cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d707054e-96a8-4c92-ac1d-4465c9cd86cf
Content-Type: application/json

--- request body ---
{"handle":"qa-0b787e84fbdb","password":"****"}

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d707054e-96a8-4c92-ac1d-4465c9cd86cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5b92ad61-e1f9-45fb-8089-c004485a8927"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5502bb07-35b5-4a24-b0f9-9a4845872eb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5502bb07-35b5-4a24-b0f9-9a4845872eb0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9a925c6abcd9","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5502bb07-35b5-4a24-b0f9-9a4845872eb0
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
Location: /v1/conversations/cnv_4f70133f-0c0c-4911-b337-67d854ee348f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4f70133f-0c0c-4911-b337-67d854ee348f","subject":"Error contract","status":"open","region":"eu","participants":["qa-0b787e84fbdb","qa-9a925c6abcd9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.741243298Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_4f70133f-0c0c-4911-b337-67d854ee348f/messages
correlation: qa-f89d02c8-0782-407c-9f13-711f46647ded

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f89d02c8-0782-407c-9f13-711f46647ded
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f89d02c8-0782-407c-9f13-711f46647ded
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_4f70133f-0c0c-4911-b337-67d854ee348f/messages","correlationId":"qa-f89d02c8-0782-407c-9f13-711f46647ded"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-219d7e09-2867-4541-aa81-bd70c8530b7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-219d7e09-2867-4541-aa81-bd70c8530b7b
Content-Type: application/json

--- request body ---
{"handle":"qa-9a925c6abcd9","password":"****"}

--- response: 200 in 34 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-219d7e09-2867-4541-aa81-bd70c8530b7b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_78478a53-a002-4fca-b7fb-202c7cde9471"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-135d75f5-d2ae-4c5a-a23e-f3fb999e38c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-135d75f5-d2ae-4c5a-a23e-f3fb999e38c0
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-135d75f5-d2ae-4c5a-a23e-f3fb999e38c0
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
correlation: qa-ff37f5e9-dfc1-48bc-8da1-47f936a8a3d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff37f5e9-dfc1-48bc-8da1-47f936a8a3d3
Content-Type: application/json

--- request body ---
{"handle":"qa-9a925c6abcd9","password":"****"}

--- response: 401 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff37f5e9-dfc1-48bc-8da1-47f936a8a3d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ff37f5e9-dfc1-48bc-8da1-47f936a8a3d3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7d2e7807-f5c2-4ea6-b5c5-1d70004f7b64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d2e7807-f5c2-4ea6-b5c5-1d70004f7b64
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7d2e7807-f5c2-4ea6-b5c5-1d70004f7b64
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
correlation: qa-6eb12e29-6c83-4b3c-b3a2-bc308a2fbadc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6eb12e29-6c83-4b3c-b3a2-bc308a2fbadc
Content-Type: application/json

--- request body ---
{"handle":"qa-0b787e84fbdb","password":"****"}

--- response: 401 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6eb12e29-6c83-4b3c-b3a2-bc308a2fbadc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6eb12e29-6c83-4b3c-b3a2-bc308a2fbadc"}
```
