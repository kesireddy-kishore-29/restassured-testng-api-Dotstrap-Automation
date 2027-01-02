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
| 1 | `POST /v1/accounts` | 201 | 432 | `qa-6303052d-2434-457c-b9b6-7312c02fb535` |
| 2 | `POST /v1/auth/token` | 200 | 42 | `qa-77fd12e7-c4d4-4926-8207-5670f394af3c` |
| 3 | `GET /v1/accounts/me` | error | 819 | `qa-70bc11ce-2150-4297-aefe-a316b351d219` |
| 4 | `GET /v1/accounts/me` | error | 818 | `qa-4c827ce1-de35-49ea-8546-9d1cbca7a160` |
| 5 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-1178245f-f3d5-4717-a4ac-7ba45beaff90` |
| 6 | `POST /v1/auth/token` | 401 | 6 | `qa-fc004b51-a98a-4283-b43a-6571076bfa90` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6303052d-2434-457c-b9b6-7312c02fb535

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6303052d-2434-457c-b9b6-7312c02fb535
Content-Type: application/json

--- request body ---
{"handle":"qa-a8e99717d24a","displayName":"QA a8e99717d24a","password":"****","region":"eu"}

--- response: 201 in 432 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-6303052d-2434-457c-b9b6-7312c02fb535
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
Location: /v1/accounts/qa-a8e99717d24a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e5f1f0c2-ae72-4e8a-a385-3e4b95140845","handle":"qa-a8e99717d24a","displayName":"QA a8e99717d24a","region":"eu","role":"user","createdAt":"2026-12-27T08:59:10.823603395Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-77fd12e7-c4d4-4926-8207-5670f394af3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77fd12e7-c4d4-4926-8207-5670f394af3c
Content-Type: application/json

--- request body ---
{"handle":"qa-a8e99717d24a","password":"****"}

--- response: 200 in 42 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-77fd12e7-c4d4-4926-8207-5670f394af3c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e5f1f0c2-ae72-4e8a-a385-3e4b95140845"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-70bc11ce-2150-4297-aefe-a316b351d219

--- request headers ---
Accept: application/json
X-Fault-Key: 5ad9c13f-5a47-440b-bc06-4ac51a430d4e
X-Fault: latency=4000
X-Correlation-Id: qa-70bc11ce-2150-4297-aefe-a316b351d219
Content-Type: application/json

--- response: none in 819 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-4c827ce1-de35-49ea-8546-9d1cbca7a160

--- request headers ---
Accept: application/json
X-Fault-Key: 5ad9c13f-5a47-440b-bc06-4ac51a430d4e
X-Fault: latency=4000
X-Correlation-Id: qa-4c827ce1-de35-49ea-8546-9d1cbca7a160
Content-Type: application/json

--- response: none in 818 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1178245f-f3d5-4717-a4ac-7ba45beaff90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1178245f-f3d5-4717-a4ac-7ba45beaff90
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1178245f-f3d5-4717-a4ac-7ba45beaff90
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
correlation: qa-fc004b51-a98a-4283-b43a-6571076bfa90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc004b51-a98a-4283-b43a-6571076bfa90
Content-Type: application/json

--- request body ---
{"handle":"qa-a8e99717d24a","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc004b51-a98a-4283-b43a-6571076bfa90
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fc004b51-a98a-4283-b43a-6571076bfa90"}
```
