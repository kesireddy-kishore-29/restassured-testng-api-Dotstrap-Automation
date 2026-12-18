# Transcript: A new display name is stored and returned

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#displayNameChangeIsPersisted` |
| Features | FEAT-ACCT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 359 | `qa-fe90f1ea-1b4d-4d4d-bcc8-a402c5a61ea9` |
| 2 | `POST /v1/auth/token` | 200 | 38 | `qa-94d2faba-d48c-49c0-9160-6bc2195a1412` |
| 3 | `PATCH /v1/accounts/me` | 200 | 40 | `qa-baab2c4a-493b-4996-a338-583b4a4f5c4e` |
| 4 | `GET /v1/accounts/me` | 200 | 18 | `qa-a12d8a69-92eb-42f1-bb34-69d86be1061f` |
| 5 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-27630133-c330-4eae-a996-a21653d200e6` |
| 6 | `POST /v1/auth/token` | 401 | 20 | `qa-2f090f0b-7eec-41b8-8a19-9aad7e394d79` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fe90f1ea-1b4d-4d4d-bcc8-a402c5a61ea9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe90f1ea-1b4d-4d4d-bcc8-a402c5a61ea9
Content-Type: application/json

--- request body ---
{"handle":"qa-fda3954aa00d","displayName":"QA fda3954aa00d","password":"****","region":"eu"}

--- response: 201 in 359 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe90f1ea-1b4d-4d4d-bcc8-a402c5a61ea9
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
Location: /v1/accounts/qa-fda3954aa00d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7730dd2-5910-48b3-b2c3-c2122c2c466b","handle":"qa-fda3954aa00d","displayName":"QA fda3954aa00d","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.479302793Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-94d2faba-d48c-49c0-9160-6bc2195a1412

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94d2faba-d48c-49c0-9160-6bc2195a1412
Content-Type: application/json

--- request body ---
{"handle":"qa-fda3954aa00d","password":"****"}

--- response: 200 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-94d2faba-d48c-49c0-9160-6bc2195a1412
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a7730dd2-5910-48b3-b2c3-c2122c2c466b"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-baab2c4a-493b-4996-a338-583b4a4f5c4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-baab2c4a-493b-4996-a338-583b4a4f5c4e
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 40 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-baab2c4a-493b-4996-a338-583b4a4f5c4e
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
Content-Length: 179

{"id":"acc_a7730dd2-5910-48b3-b2c3-c2122c2c466b","handle":"qa-fda3954aa00d","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.479302793Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-a12d8a69-92eb-42f1-bb34-69d86be1061f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a12d8a69-92eb-42f1-bb34-69d86be1061f
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-a12d8a69-92eb-42f1-bb34-69d86be1061f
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
Content-Length: 179

{"id":"acc_a7730dd2-5910-48b3-b2c3-c2122c2c466b","handle":"qa-fda3954aa00d","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.479302793Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-27630133-c330-4eae-a996-a21653d200e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27630133-c330-4eae-a996-a21653d200e6
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-27630133-c330-4eae-a996-a21653d200e6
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2f090f0b-7eec-41b8-8a19-9aad7e394d79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f090f0b-7eec-41b8-8a19-9aad7e394d79
Content-Type: application/json

--- request body ---
{"handle":"qa-fda3954aa00d","password":"****"}

--- response: 401 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2f090f0b-7eec-41b8-8a19-9aad7e394d79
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2f090f0b-7eec-41b8-8a19-9aad7e394d79"}
```
