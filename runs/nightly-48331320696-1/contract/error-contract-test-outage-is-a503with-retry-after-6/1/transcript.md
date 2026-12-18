# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[6]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-5c0d29b5-e7bd-44bd-9e06-6d07fdae57cb` |
| 2 | `POST /v1/accounts` | 201 | 9 | `qa-7fc67523-370a-45fd-9fa2-09f5d93882de` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-ddac03ec-d39b-4441-93e9-f10bd7125d19` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-e915dc97-59ca-461b-8377-df3ec79b82f9` |
| 5 | `POST /v1/conversations` | 503 | 16 | `qa-e9c683de-b822-4c18-9664-06a4f90fa216` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-7f95209f-ee64-449e-ae95-84f15bfeecef` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-4c81e02a-22b1-4044-aedf-48e75cfe6225` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-0610edb9-ad15-40c5-93c9-0b85b8d101be` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-5ea40ee6-22b6-43c5-b49a-6703ba8ddc2f` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-9e248f2d-99e9-40d7-8583-778e3fe773cb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5c0d29b5-e7bd-44bd-9e06-6d07fdae57cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c0d29b5-e7bd-44bd-9e06-6d07fdae57cb
Content-Type: application/json

--- request body ---
{"handle":"qa-0d27e20e3601","displayName":"QA 0d27e20e3601","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c0d29b5-e7bd-44bd-9e06-6d07fdae57cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 8
Location: /v1/accounts/qa-0d27e20e3601
X-Served-Region: eu
Content-Length: 181

{"id":"acc_586f660e-1d5a-498e-9506-c86c303bcb4b","handle":"qa-0d27e20e3601","displayName":"QA 0d27e20e3601","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.303234143Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7fc67523-370a-45fd-9fa2-09f5d93882de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fc67523-370a-45fd-9fa2-09f5d93882de
Content-Type: application/json

--- request body ---
{"handle":"qa-bbc701a0b4ca","displayName":"QA bbc701a0b4ca","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fc67523-370a-45fd-9fa2-09f5d93882de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 8
Location: /v1/accounts/qa-bbc701a0b4ca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f5c8f351-77fe-44ac-900f-acaf8077c36b","handle":"qa-bbc701a0b4ca","displayName":"QA bbc701a0b4ca","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.329626044Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ddac03ec-d39b-4441-93e9-f10bd7125d19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddac03ec-d39b-4441-93e9-f10bd7125d19
Content-Type: application/json

--- request body ---
{"handle":"qa-0d27e20e3601","password":"****"}

--- response: 200 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddac03ec-d39b-4441-93e9-f10bd7125d19
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_586f660e-1d5a-498e-9506-c86c303bcb4b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e915dc97-59ca-461b-8377-df3ec79b82f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e915dc97-59ca-461b-8377-df3ec79b82f9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bbc701a0b4ca","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e915dc97-59ca-461b-8377-df3ec79b82f9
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
Location: /v1/conversations/cnv_042d5a8b-a338-4110-b9e5-113ad88aa257
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_042d5a8b-a338-4110-b9e5-113ad88aa257","subject":"Error contract","status":"open","region":"eu","participants":["qa-0d27e20e3601","qa-bbc701a0b4ca"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.383649406Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-e9c683de-b822-4c18-9664-06a4f90fa216

--- request headers ---
Accept: application/json
X-Fault-Key: 950a397a-495b-44bb-8500-85ae36cec963
X-Fault: unavailable-once
X-Correlation-Id: qa-e9c683de-b822-4c18-9664-06a4f90fa216
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0d27e20e3601","subject":"Probe","message":"Hi"}

--- response: 503 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e9c683de-b822-4c18-9664-06a4f90fa216
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-e9c683de-b822-4c18-9664-06a4f90fa216"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7f95209f-ee64-449e-ae95-84f15bfeecef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f95209f-ee64-449e-ae95-84f15bfeecef
Content-Type: application/json

--- request body ---
{"handle":"qa-bbc701a0b4ca","password":"****"}

--- response: 200 in 28 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f95209f-ee64-449e-ae95-84f15bfeecef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f5c8f351-77fe-44ac-900f-acaf8077c36b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4c81e02a-22b1-4044-aedf-48e75cfe6225

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c81e02a-22b1-4044-aedf-48e75cfe6225
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4c81e02a-22b1-4044-aedf-48e75cfe6225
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
correlation: qa-0610edb9-ad15-40c5-93c9-0b85b8d101be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0610edb9-ad15-40c5-93c9-0b85b8d101be
Content-Type: application/json

--- request body ---
{"handle":"qa-bbc701a0b4ca","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0610edb9-ad15-40c5-93c9-0b85b8d101be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0610edb9-ad15-40c5-93c9-0b85b8d101be"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5ea40ee6-22b6-43c5-b49a-6703ba8ddc2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ea40ee6-22b6-43c5-b49a-6703ba8ddc2f
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5ea40ee6-22b6-43c5-b49a-6703ba8ddc2f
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
correlation: qa-9e248f2d-99e9-40d7-8583-778e3fe773cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e248f2d-99e9-40d7-8583-778e3fe773cb
Content-Type: application/json

--- request body ---
{"handle":"qa-0d27e20e3601","password":"****"}

--- response: 401 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e248f2d-99e9-40d7-8583-778e3fe773cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9e248f2d-99e9-40d7-8583-778e3fe773cb"}
```
