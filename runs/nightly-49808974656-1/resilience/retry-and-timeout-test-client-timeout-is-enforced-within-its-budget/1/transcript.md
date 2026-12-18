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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-38aab6f6-47e5-4b6a-a564-9fcfa4d25082` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-b81bb44f-b923-4f92-978f-5520e15b1c20` |
| 3 | `GET /v1/accounts/me` | error | 808 | `qa-e9fdd5a1-96e4-4e38-b7a6-f6e11317ebcb` |
| 4 | `GET /v1/accounts/me` | error | 805 | `qa-87d86d84-0988-40ef-bfca-28bf11766ac7` |
| 5 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-977ad3be-135d-43c0-9bcc-cd03df86ecac` |
| 6 | `POST /v1/auth/token` | 401 | 8 | `qa-aaa132df-ca21-4d90-a43f-af970a94ab16` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-38aab6f6-47e5-4b6a-a564-9fcfa4d25082

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38aab6f6-47e5-4b6a-a564-9fcfa4d25082
Content-Type: application/json

--- request body ---
{"handle":"qa-d56510034c4a","displayName":"QA d56510034c4a","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-38aab6f6-47e5-4b6a-a564-9fcfa4d25082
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
Location: /v1/accounts/qa-d56510034c4a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_078f7e95-fa47-4a36-8302-0d411de89a9f","handle":"qa-d56510034c4a","displayName":"QA d56510034c4a","region":"eu","role":"user","createdAt":"2026-12-16T13:34:41.618786581Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b81bb44f-b923-4f92-978f-5520e15b1c20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b81bb44f-b923-4f92-978f-5520e15b1c20
Content-Type: application/json

--- request body ---
{"handle":"qa-d56510034c4a","password":"****"}

--- response: 200 in 16 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b81bb44f-b923-4f92-978f-5520e15b1c20
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_078f7e95-fa47-4a36-8302-0d411de89a9f"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-e9fdd5a1-96e4-4e38-b7a6-f6e11317ebcb

--- request headers ---
Accept: application/json
X-Fault-Key: 0a0077db-d8e4-4705-8dab-f9cd636a1e39
X-Fault: latency=4000
X-Correlation-Id: qa-e9fdd5a1-96e4-4e38-b7a6-f6e11317ebcb
Content-Type: application/json

--- response: none in 808 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-87d86d84-0988-40ef-bfca-28bf11766ac7

--- request headers ---
Accept: application/json
X-Fault-Key: 0a0077db-d8e4-4705-8dab-f9cd636a1e39
X-Fault: latency=4000
X-Correlation-Id: qa-87d86d84-0988-40ef-bfca-28bf11766ac7
Content-Type: application/json

--- response: none in 805 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-977ad3be-135d-43c0-9bcc-cd03df86ecac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-977ad3be-135d-43c0-9bcc-cd03df86ecac
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-977ad3be-135d-43c0-9bcc-cd03df86ecac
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
correlation: qa-aaa132df-ca21-4d90-a43f-af970a94ab16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aaa132df-ca21-4d90-a43f-af970a94ab16
Content-Type: application/json

--- request body ---
{"handle":"qa-d56510034c4a","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aaa132df-ca21-4d90-a43f-af970a94ab16
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aaa132df-ca21-4d90-a43f-af970a94ab16"}
```
