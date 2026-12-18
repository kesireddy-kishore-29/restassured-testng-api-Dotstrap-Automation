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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-5a77b613-9ca5-42b3-913c-ad61e8ca4dbd` |
| 2 | `POST /v1/auth/token` | 200 | 19 | `qa-d4e2f0ba-9455-47be-90ee-f28f4bd5e3bb` |
| 3 | `GET /v1/accounts/me` | 200 | 7 | `qa-5f2cc75f-6194-451a-9c7a-3bf355ccfa49` |
| 4 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-e9347b4a-0593-496f-8cb0-6a6debc5dea0` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-3522229a-6d27-49b1-b220-bc1d01b3232b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5a77b613-9ca5-42b3-913c-ad61e8ca4dbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a77b613-9ca5-42b3-913c-ad61e8ca4dbd
Content-Type: application/json

--- request body ---
{"handle":"qa-40edaa4a0da7","displayName":"QA 40edaa4a0da7","password":"****","region":"in"}

--- response: 201 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a77b613-9ca5-42b3-913c-ad61e8ca4dbd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Location: /v1/accounts/qa-40edaa4a0da7
X-Served-Region: in
Content-Length: 181

{"id":"acc_4699994a-c803-4fe8-afed-0d1b2e6a86d5","handle":"qa-40edaa4a0da7","displayName":"QA 40edaa4a0da7","region":"in","role":"user","createdAt":"2026-12-14T17:40:27.939099426Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d4e2f0ba-9455-47be-90ee-f28f4bd5e3bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4e2f0ba-9455-47be-90ee-f28f4bd5e3bb
Content-Type: application/json

--- request body ---
{"handle":"qa-40edaa4a0da7","password":"****"}

--- response: 200 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4e2f0ba-9455-47be-90ee-f28f4bd5e3bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4699994a-c803-4fe8-afed-0d1b2e6a86d5"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-5f2cc75f-6194-451a-9c7a-3bf355ccfa49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f2cc75f-6194-451a-9c7a-3bf355ccfa49
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f2cc75f-6194-451a-9c7a-3bf355ccfa49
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

{"id":"acc_4699994a-c803-4fe8-afed-0d1b2e6a86d5","handle":"qa-40edaa4a0da7","displayName":"QA 40edaa4a0da7","region":"in","role":"user","createdAt":"2026-12-14T17:40:27.939099426Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e9347b4a-0593-496f-8cb0-6a6debc5dea0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9347b4a-0593-496f-8cb0-6a6debc5dea0
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e9347b4a-0593-496f-8cb0-6a6debc5dea0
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
correlation: qa-3522229a-6d27-49b1-b220-bc1d01b3232b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3522229a-6d27-49b1-b220-bc1d01b3232b
Content-Type: application/json

--- request body ---
{"handle":"qa-40edaa4a0da7","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3522229a-6d27-49b1-b220-bc1d01b3232b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3522229a-6d27-49b1-b220-bc1d01b3232b"}
```
