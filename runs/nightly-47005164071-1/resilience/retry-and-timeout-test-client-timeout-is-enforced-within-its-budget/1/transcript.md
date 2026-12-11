# Transcript: A slow server cannot hang the client

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#clientTimeoutIsEnforcedWithinItsBudget` |
| Features | FEAT-RES-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-19109d87-f6c8-49d1-9aea-075272d31d62` |
| 2 | `POST /v1/auth/token` | 200 | 23 | `qa-de68983e-299b-451e-8fe4-94ea128fcdc3` |
| 3 | `GET /v1/accounts/me` | error | 816 | `qa-24c96703-e8ed-4a52-9074-a20779466dcd` |
| 4 | `GET /v1/accounts/me` | error | 804 | `qa-9230bb3a-cf92-44ac-8161-b69ee044f24b` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-c3fcc4fa-0899-4350-a7cb-3a6efcbf4db1` |
| 6 | `POST /v1/auth/token` | 401 | 4 | `qa-52bbe446-52ef-47f3-a28e-b276aeab435b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-19109d87-f6c8-49d1-9aea-075272d31d62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19109d87-f6c8-49d1-9aea-075272d31d62
Content-Type: application/json

--- request body ---
{"handle":"qa-bd1a50172d08","displayName":"QA bd1a50172d08","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-19109d87-f6c8-49d1-9aea-075272d31d62
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-bd1a50172d08
X-Served-Region: eu
Content-Length: 181

{"id":"acc_33e5d61c-0535-4711-9295-645b8f34ef63","handle":"qa-bd1a50172d08","displayName":"QA bd1a50172d08","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.925971550Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-de68983e-299b-451e-8fe4-94ea128fcdc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de68983e-299b-451e-8fe4-94ea128fcdc3
Content-Type: application/json

--- request body ---
{"handle":"qa-bd1a50172d08","password":"****"}

--- response: 200 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-de68983e-299b-451e-8fe4-94ea128fcdc3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_33e5d61c-0535-4711-9295-645b8f34ef63"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-24c96703-e8ed-4a52-9074-a20779466dcd

--- request headers ---
Accept: application/json
X-Fault-Key: f6f75f51-0469-45d5-bb84-c0bcc6739960
X-Fault: latency=4000
X-Correlation-Id: qa-24c96703-e8ed-4a52-9074-a20779466dcd
Content-Type: application/json

--- response: none in 816 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-9230bb3a-cf92-44ac-8161-b69ee044f24b

--- request headers ---
Accept: application/json
X-Fault-Key: f6f75f51-0469-45d5-bb84-c0bcc6739960
X-Fault: latency=4000
X-Correlation-Id: qa-9230bb3a-cf92-44ac-8161-b69ee044f24b
Content-Type: application/json

--- response: none in 804 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c3fcc4fa-0899-4350-a7cb-3a6efcbf4db1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3fcc4fa-0899-4350-a7cb-3a6efcbf4db1
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c3fcc4fa-0899-4350-a7cb-3a6efcbf4db1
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-52bbe446-52ef-47f3-a28e-b276aeab435b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52bbe446-52ef-47f3-a28e-b276aeab435b
Content-Type: application/json

--- request body ---
{"handle":"qa-bd1a50172d08","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-52bbe446-52ef-47f3-a28e-b276aeab435b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-52bbe446-52ef-47f3-a28e-b276aeab435b"}
```
