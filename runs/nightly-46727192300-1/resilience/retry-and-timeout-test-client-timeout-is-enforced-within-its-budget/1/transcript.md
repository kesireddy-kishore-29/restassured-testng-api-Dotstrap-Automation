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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-574fa068-2b5c-46a9-be13-a069f21ad674` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-4b743182-e76b-457b-b5f2-3ae87176285a` |
| 3 | `GET /v1/accounts/me` | error | 811 | `qa-d76b5a64-dc54-4dc1-8047-a668126748a2` |
| 4 | `GET /v1/accounts/me` | error | 803 | `qa-bb05a9eb-df83-4c58-91d6-bbe87ca8d0c5` |
| 5 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-9d31e924-3efc-454c-9ff4-34a38f081c95` |
| 6 | `POST /v1/auth/token` | 401 | 5 | `qa-22d8f1a4-11b9-4738-af9e-b774601ef4e9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-574fa068-2b5c-46a9-be13-a069f21ad674

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-574fa068-2b5c-46a9-be13-a069f21ad674
Content-Type: application/json

--- request body ---
{"handle":"qa-994099bd7392","displayName":"QA 994099bd7392","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-574fa068-2b5c-46a9-be13-a069f21ad674
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-994099bd7392
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6beaec64-11f3-446e-9676-ecd08d66ddcc","handle":"qa-994099bd7392","displayName":"QA 994099bd7392","region":"eu","role":"user","createdAt":"2026-12-01T19:31:28.167899436Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4b743182-e76b-457b-b5f2-3ae87176285a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b743182-e76b-457b-b5f2-3ae87176285a
Content-Type: application/json

--- request body ---
{"handle":"qa-994099bd7392","password":"****"}

--- response: 200 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b743182-e76b-457b-b5f2-3ae87176285a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6beaec64-11f3-446e-9676-ecd08d66ddcc"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-d76b5a64-dc54-4dc1-8047-a668126748a2

--- request headers ---
Accept: application/json
X-Fault-Key: 3b0d2960-682a-45ed-9ad3-c00ef657b7c8
X-Fault: latency=4000
X-Correlation-Id: qa-d76b5a64-dc54-4dc1-8047-a668126748a2
Content-Type: application/json

--- response: none in 811 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-bb05a9eb-df83-4c58-91d6-bbe87ca8d0c5

--- request headers ---
Accept: application/json
X-Fault-Key: 3b0d2960-682a-45ed-9ad3-c00ef657b7c8
X-Fault: latency=4000
X-Correlation-Id: qa-bb05a9eb-df83-4c58-91d6-bbe87ca8d0c5
Content-Type: application/json

--- response: none in 803 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9d31e924-3efc-454c-9ff4-34a38f081c95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d31e924-3efc-454c-9ff4-34a38f081c95
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9d31e924-3efc-454c-9ff4-34a38f081c95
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
correlation: qa-22d8f1a4-11b9-4738-af9e-b774601ef4e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22d8f1a4-11b9-4738-af9e-b774601ef4e9
Content-Type: application/json

--- request body ---
{"handle":"qa-994099bd7392","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-22d8f1a4-11b9-4738-af9e-b774601ef4e9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-22d8f1a4-11b9-4738-af9e-b774601ef4e9"}
```
