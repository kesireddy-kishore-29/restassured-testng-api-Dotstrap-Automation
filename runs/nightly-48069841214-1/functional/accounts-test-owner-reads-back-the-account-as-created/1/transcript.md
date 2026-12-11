# Transcript: The owner reads back exactly what was created

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#ownerReadsBackTheAccountAsCreated` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 348 | `qa-369f1f17-45ae-4e46-b6ff-f29cbd7e707b` |
| 2 | `POST /v1/auth/token` | 200 | 42 | `qa-de8c84e1-a6c6-4df7-8a99-c8fe3f947a0a` |
| 3 | `GET /v1/accounts/me` | 200 | 32 | `qa-56bd946a-4a57-410c-a3ee-cd7068d66e35` |
| 4 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-72789b23-da08-409f-a91b-03402a7c4b7b` |
| 5 | `POST /v1/auth/token` | 401 | 18 | `qa-0fd36be2-b041-420d-a63e-c1151c64ecf1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-369f1f17-45ae-4e46-b6ff-f29cbd7e707b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-369f1f17-45ae-4e46-b6ff-f29cbd7e707b
Content-Type: application/json

--- request body ---
{"handle":"qa-94a22926e2ee","displayName":"QA 94a22926e2ee","password":"****","region":"in"}

--- response: 201 in 348 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-369f1f17-45ae-4e46-b6ff-f29cbd7e707b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-94a22926e2ee
X-Served-Region: in
Content-Length: 181

{"id":"acc_7c64e5b0-de73-4c01-bc4e-e8746949184e","handle":"qa-94a22926e2ee","displayName":"QA 94a22926e2ee","region":"in","role":"user","createdAt":"2026-12-08T13:25:12.422044080Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-de8c84e1-a6c6-4df7-8a99-c8fe3f947a0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de8c84e1-a6c6-4df7-8a99-c8fe3f947a0a
Content-Type: application/json

--- request body ---
{"handle":"qa-94a22926e2ee","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-de8c84e1-a6c6-4df7-8a99-c8fe3f947a0a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7c64e5b0-de73-4c01-bc4e-e8746949184e"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-56bd946a-4a57-410c-a3ee-cd7068d66e35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56bd946a-4a57-410c-a3ee-cd7068d66e35
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-56bd946a-4a57-410c-a3ee-cd7068d66e35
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
Content-Length: 181

{"id":"acc_7c64e5b0-de73-4c01-bc4e-e8746949184e","handle":"qa-94a22926e2ee","displayName":"QA 94a22926e2ee","region":"in","role":"user","createdAt":"2026-12-08T13:25:12.422044080Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-72789b23-da08-409f-a91b-03402a7c4b7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72789b23-da08-409f-a91b-03402a7c4b7b
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-72789b23-da08-409f-a91b-03402a7c4b7b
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
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-0fd36be2-b041-420d-a63e-c1151c64ecf1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fd36be2-b041-420d-a63e-c1151c64ecf1
Content-Type: application/json

--- request body ---
{"handle":"qa-94a22926e2ee","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0fd36be2-b041-420d-a63e-c1151c64ecf1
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0fd36be2-b041-420d-a63e-c1151c64ecf1"}
```
