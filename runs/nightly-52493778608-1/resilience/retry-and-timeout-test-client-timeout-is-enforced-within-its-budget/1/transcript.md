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
| 1 | `POST /v1/accounts` | 201 | 484 | `qa-7105e7db-1933-47aa-a690-51f6e0b2b99c` |
| 2 | `POST /v1/auth/token` | 200 | 41 | `qa-bc7cdf45-7323-4cb7-a7d7-a079e15fdd1f` |
| 3 | `GET /v1/accounts/me` | error | 835 | `qa-64885b79-bab2-486f-848d-8bbc3e0c338c` |
| 4 | `GET /v1/accounts/me` | error | 807 | `qa-43ef9af5-b50a-470a-a731-974273f59456` |
| 5 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-90a27a36-64db-49d6-af05-a49af50c9b41` |
| 6 | `POST /v1/auth/token` | 401 | 5 | `qa-79718cac-c13d-446b-918f-cff836776f7e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7105e7db-1933-47aa-a690-51f6e0b2b99c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7105e7db-1933-47aa-a690-51f6e0b2b99c
Content-Type: application/json

--- request body ---
{"handle":"qa-098f0bc8c505","displayName":"QA 098f0bc8c505","password":"****","region":"eu"}

--- response: 201 in 484 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7105e7db-1933-47aa-a690-51f6e0b2b99c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-098f0bc8c505
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ac8a67cb-9837-4221-a3fb-e7468c640aac","handle":"qa-098f0bc8c505","displayName":"QA 098f0bc8c505","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.276385664Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-bc7cdf45-7323-4cb7-a7d7-a079e15fdd1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc7cdf45-7323-4cb7-a7d7-a079e15fdd1f
Content-Type: application/json

--- request body ---
{"handle":"qa-098f0bc8c505","password":"****"}

--- response: 200 in 41 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc7cdf45-7323-4cb7-a7d7-a079e15fdd1f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ac8a67cb-9837-4221-a3fb-e7468c640aac"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-64885b79-bab2-486f-848d-8bbc3e0c338c

--- request headers ---
Accept: application/json
X-Fault-Key: 98d08eb8-cb97-4fee-a6de-0175ef7d4922
X-Fault: latency=4000
X-Correlation-Id: qa-64885b79-bab2-486f-848d-8bbc3e0c338c
Content-Type: application/json

--- response: none in 835 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-43ef9af5-b50a-470a-a731-974273f59456

--- request headers ---
Accept: application/json
X-Fault-Key: 98d08eb8-cb97-4fee-a6de-0175ef7d4922
X-Fault: latency=4000
X-Correlation-Id: qa-43ef9af5-b50a-470a-a731-974273f59456
Content-Type: application/json

--- response: none in 807 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-90a27a36-64db-49d6-af05-a49af50c9b41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90a27a36-64db-49d6-af05-a49af50c9b41
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-90a27a36-64db-49d6-af05-a49af50c9b41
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
correlation: qa-79718cac-c13d-446b-918f-cff836776f7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79718cac-c13d-446b-918f-cff836776f7e
Content-Type: application/json

--- request body ---
{"handle":"qa-098f0bc8c505","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-79718cac-c13d-446b-918f-cff836776f7e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-79718cac-c13d-446b-918f-cff836776f7e"}
```
