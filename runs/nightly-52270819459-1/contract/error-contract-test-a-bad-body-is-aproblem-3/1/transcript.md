# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 445 | `qa-b85ff3f9-ee54-40ba-a0db-555ba2fcf700` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-22da2a64-a5ce-4a24-9c5d-66ac7a35496d` |
| 3 | `POST /v1/auth/token` | 200 | 47 | `qa-5a239dc5-cbd1-4935-a553-95a8bcf4d0a1` |
| 4 | `POST /v1/conversations` | 201 | 48 | `qa-ffb4343a-2783-48b9-af0d-4bf62855b997` |
| 5 | `POST /v1/accounts` | 400 | 10 | `qa-13ea64a9-95f3-41dc-a9fe-273e81708e94` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-80eaa2fc-cc2d-497e-a765-cccce65877c6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-63731691-aec3-44f9-83b3-a18eaa7cfec1` |
| 8 | `POST /v1/auth/token` | 401 | 34 | `qa-dfb229b3-3d53-48a0-b640-86ed59cd0e1c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-db0df9a6-aa27-4881-adf6-e6d5946a9002` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-2c236b6a-6414-4850-a30c-a1847ef44906` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b85ff3f9-ee54-40ba-a0db-555ba2fcf700

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b85ff3f9-ee54-40ba-a0db-555ba2fcf700
Content-Type: application/json

--- request body ---
{"handle":"qa-f91d26e5f578","displayName":"QA f91d26e5f578","password":"****","region":"eu"}

--- response: 201 in 445 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b85ff3f9-ee54-40ba-a0db-555ba2fcf700
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Location: /v1/accounts/qa-f91d26e5f578
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c8e2dc3d-518d-46d3-911f-1b6dff916490","handle":"qa-f91d26e5f578","displayName":"QA f91d26e5f578","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.957019144Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-22da2a64-a5ce-4a24-9c5d-66ac7a35496d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22da2a64-a5ce-4a24-9c5d-66ac7a35496d
Content-Type: application/json

--- request body ---
{"handle":"qa-068c9313bee3","displayName":"QA 068c9313bee3","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-22da2a64-a5ce-4a24-9c5d-66ac7a35496d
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
Location: /v1/accounts/qa-068c9313bee3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d57fbd6a-95a5-4908-b9a0-109a4ad8910d","handle":"qa-068c9313bee3","displayName":"QA 068c9313bee3","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.341110361Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5a239dc5-cbd1-4935-a553-95a8bcf4d0a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a239dc5-cbd1-4935-a553-95a8bcf4d0a1
Content-Type: application/json

--- request body ---
{"handle":"qa-f91d26e5f578","password":"****"}

--- response: 200 in 47 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a239dc5-cbd1-4935-a553-95a8bcf4d0a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c8e2dc3d-518d-46d3-911f-1b6dff916490"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ffb4343a-2783-48b9-af0d-4bf62855b997

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffb4343a-2783-48b9-af0d-4bf62855b997
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-068c9313bee3","subject":"Error contract","message":"Hi"}

--- response: 201 in 48 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffb4343a-2783-48b9-af0d-4bf62855b997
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
Location: /v1/conversations/cnv_fb992feb-1006-4a16-8c41-79ba90561cec
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fb992feb-1006-4a16-8c41-79ba90561cec","subject":"Error contract","status":"open","region":"eu","participants":["qa-f91d26e5f578","qa-068c9313bee3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:23.550667838Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-13ea64a9-95f3-41dc-a9fe-273e81708e94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13ea64a9-95f3-41dc-a9fe-273e81708e94
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13ea64a9-95f3-41dc-a9fe-273e81708e94
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 10
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-13ea64a9-95f3-41dc-a9fe-273e81708e94"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-80eaa2fc-cc2d-497e-a765-cccce65877c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80eaa2fc-cc2d-497e-a765-cccce65877c6
Content-Type: application/json

--- request body ---
{"handle":"qa-068c9313bee3","password":"****"}

--- response: 200 in 36 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-80eaa2fc-cc2d-497e-a765-cccce65877c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d57fbd6a-95a5-4908-b9a0-109a4ad8910d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-63731691-aec3-44f9-83b3-a18eaa7cfec1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63731691-aec3-44f9-83b3-a18eaa7cfec1
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-63731691-aec3-44f9-83b3-a18eaa7cfec1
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
correlation: qa-dfb229b3-3d53-48a0-b640-86ed59cd0e1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfb229b3-3d53-48a0-b640-86ed59cd0e1c
Content-Type: application/json

--- request body ---
{"handle":"qa-068c9313bee3","password":"****"}

--- response: 401 in 34 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dfb229b3-3d53-48a0-b640-86ed59cd0e1c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dfb229b3-3d53-48a0-b640-86ed59cd0e1c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db0df9a6-aa27-4881-adf6-e6d5946a9002

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db0df9a6-aa27-4881-adf6-e6d5946a9002
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db0df9a6-aa27-4881-adf6-e6d5946a9002
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-2c236b6a-6414-4850-a30c-a1847ef44906

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c236b6a-6414-4850-a30c-a1847ef44906
Content-Type: application/json

--- request body ---
{"handle":"qa-f91d26e5f578","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c236b6a-6414-4850-a30c-a1847ef44906
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2c236b6a-6414-4850-a30c-a1847ef44906"}
```
