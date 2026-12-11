# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-89099285-5cba-42cf-b1b2-6faa67a5b190` |
| 2 | `POST /v1/auth/token` | 200 | 11 | `qa-14772644-b0f4-4761-935b-5b8fa398123a` |
| 3 | `GET /v1/conversations/{id}` | 404 | 15 | `qa-24c8e827-608d-4592-9899-d74ab5ce23cd` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-f9f2cd29-a9f2-48be-ba17-ba7625226ce6` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-e76546cd-da46-4d1f-92c3-b0b264c03452` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-89099285-5cba-42cf-b1b2-6faa67a5b190

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89099285-5cba-42cf-b1b2-6faa67a5b190
Content-Type: application/json

--- request body ---
{"handle":"qa-28997704e6a5","displayName":"QA 28997704e6a5","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-89099285-5cba-42cf-b1b2-6faa67a5b190
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 7
Location: /v1/accounts/qa-28997704e6a5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e69d425-ed8d-440a-a0c8-7d1ecb0aa2ac","handle":"qa-28997704e6a5","displayName":"QA 28997704e6a5","region":"eu","role":"user","createdAt":"2026-12-03T00:40:42.358552008Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-14772644-b0f4-4761-935b-5b8fa398123a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14772644-b0f4-4761-935b-5b8fa398123a
Content-Type: application/json

--- request body ---
{"handle":"qa-28997704e6a5","password":"****"}

--- response: 200 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-14772644-b0f4-4761-935b-5b8fa398123a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e69d425-ed8d-440a-a0c8-7d1ecb0aa2ac"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-24c8e827-608d-4592-9899-d74ab5ce23cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24c8e827-608d-4592-9899-d74ab5ce23cd
Content-Type: application/json

--- response: 404 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-24c8e827-608d-4592-9899-d74ab5ce23cd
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-24c8e827-608d-4592-9899-d74ab5ce23cd"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f9f2cd29-a9f2-48be-ba17-ba7625226ce6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9f2cd29-a9f2-48be-ba17-ba7625226ce6
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f9f2cd29-a9f2-48be-ba17-ba7625226ce6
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-e76546cd-da46-4d1f-92c3-b0b264c03452

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e76546cd-da46-4d1f-92c3-b0b264c03452
Content-Type: application/json

--- request body ---
{"handle":"qa-28997704e6a5","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e76546cd-da46-4d1f-92c3-b0b264c03452
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e76546cd-da46-4d1f-92c3-b0b264c03452"}
```
