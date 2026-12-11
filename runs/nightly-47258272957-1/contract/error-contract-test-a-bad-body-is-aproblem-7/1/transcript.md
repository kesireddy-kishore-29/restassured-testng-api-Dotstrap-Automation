# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[7]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 52 | `qa-e17ece82-76d8-41c1-b7ee-1b98b0dba1e4` |
| 2 | `POST /v1/accounts` | 201 | 73 | `qa-e5924a47-7755-4fd8-93fd-28f884a9c22a` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-71ed8b80-1330-44b7-98ef-30fe79c37eaa` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-a3771b90-5810-4e92-843b-ed405d035562` |
| 5 | `PATCH /v1/accounts/me` | 415 | 44 | `qa-860be55a-0cf5-4630-837e-14eb4520c983` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-be202265-42de-4f86-81f3-b3b3fb8f21f4` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-54fc2c29-db3b-4c34-9e05-2cd4e8b7b330` |
| 8 | `POST /v1/auth/token` | 401 | 50 | `qa-eda3421e-7898-4f81-82c7-a57646f4f646` |
| 9 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-946dd172-e1c0-4eac-8b78-8a002bace388` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-d8adb2aa-8504-4dbf-a642-05dce3db6b5e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e17ece82-76d8-41c1-b7ee-1b98b0dba1e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e17ece82-76d8-41c1-b7ee-1b98b0dba1e4
Content-Type: application/json

--- request body ---
{"handle":"qa-c4182e25a749","displayName":"QA c4182e25a749","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-e17ece82-76d8-41c1-b7ee-1b98b0dba1e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 7
Location: /v1/accounts/qa-c4182e25a749
X-Served-Region: eu
Content-Length: 181

{"id":"acc_debd454f-acb5-4df0-93c2-4d573aa13f8d","handle":"qa-c4182e25a749","displayName":"QA c4182e25a749","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.672758693Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e5924a47-7755-4fd8-93fd-28f884a9c22a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5924a47-7755-4fd8-93fd-28f884a9c22a
Content-Type: application/json

--- request body ---
{"handle":"qa-61f15f8af964","displayName":"QA 61f15f8af964","password":"****","region":"eu"}

--- response: 201 in 73 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5924a47-7755-4fd8-93fd-28f884a9c22a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 7
Location: /v1/accounts/qa-61f15f8af964
X-Served-Region: eu
Content-Length: 181

{"id":"acc_53b9cce0-0782-4b5d-bd6b-612930873d3a","handle":"qa-61f15f8af964","displayName":"QA 61f15f8af964","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.773734696Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-71ed8b80-1330-44b7-98ef-30fe79c37eaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71ed8b80-1330-44b7-98ef-30fe79c37eaa
Content-Type: application/json

--- request body ---
{"handle":"qa-c4182e25a749","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-71ed8b80-1330-44b7-98ef-30fe79c37eaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_debd454f-acb5-4df0-93c2-4d573aa13f8d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a3771b90-5810-4e92-843b-ed405d035562

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3771b90-5810-4e92-843b-ed405d035562
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-61f15f8af964","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3771b90-5810-4e92-843b-ed405d035562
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
Location: /v1/conversations/cnv_10bd26fe-e9b6-4875-85ff-a628fdb64845
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_10bd26fe-e9b6-4875-85ff-a628fdb64845","subject":"Error contract","status":"open","region":"eu","participants":["qa-c4182e25a749","qa-61f15f8af964"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:54.856590059Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-860be55a-0cf5-4630-837e-14eb4520c983

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-860be55a-0cf5-4630-837e-14eb4520c983
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-860be55a-0cf5-4630-837e-14eb4520c983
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
Content-Length: 255

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-860be55a-0cf5-4630-837e-14eb4520c983"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-be202265-42de-4f86-81f3-b3b3fb8f21f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be202265-42de-4f86-81f3-b3b3fb8f21f4
Content-Type: application/json

--- request body ---
{"handle":"qa-61f15f8af964","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-be202265-42de-4f86-81f3-b3b3fb8f21f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_53b9cce0-0782-4b5d-bd6b-612930873d3a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-54fc2c29-db3b-4c34-9e05-2cd4e8b7b330

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54fc2c29-db3b-4c34-9e05-2cd4e8b7b330
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-54fc2c29-db3b-4c34-9e05-2cd4e8b7b330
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
correlation: qa-eda3421e-7898-4f81-82c7-a57646f4f646

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eda3421e-7898-4f81-82c7-a57646f4f646
Content-Type: application/json

--- request body ---
{"handle":"qa-61f15f8af964","password":"****"}

--- response: 401 in 50 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eda3421e-7898-4f81-82c7-a57646f4f646
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eda3421e-7898-4f81-82c7-a57646f4f646"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-946dd172-e1c0-4eac-8b78-8a002bace388

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-946dd172-e1c0-4eac-8b78-8a002bace388
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-946dd172-e1c0-4eac-8b78-8a002bace388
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
correlation: qa-d8adb2aa-8504-4dbf-a642-05dce3db6b5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8adb2aa-8504-4dbf-a642-05dce3db6b5e
Content-Type: application/json

--- request body ---
{"handle":"qa-c4182e25a749","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8adb2aa-8504-4dbf-a642-05dce3db6b5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d8adb2aa-8504-4dbf-a642-05dce3db6b5e"}
```
