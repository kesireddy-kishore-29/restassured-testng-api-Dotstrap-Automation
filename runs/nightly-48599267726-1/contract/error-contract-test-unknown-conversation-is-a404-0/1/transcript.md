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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-b6cc33d1-016b-4934-87db-c14a494ce554` |
| 2 | `POST /v1/auth/token` | 200 | 31 | `qa-fa296566-6d79-4671-b17d-22475ffc8e6f` |
| 3 | `GET /v1/conversations/{id}` | 404 | 10 | `qa-84b21843-2aea-4ab1-9722-26fe7fcfd344` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-ca191a01-5669-43b7-94c5-2621fd219eb2` |
| 5 | `POST /v1/auth/token` | 401 | 14 | `qa-2373baef-fb12-473d-bfc2-0ffcd1b9141e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b6cc33d1-016b-4934-87db-c14a494ce554

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6cc33d1-016b-4934-87db-c14a494ce554
Content-Type: application/json

--- request body ---
{"handle":"qa-0d858a642e69","displayName":"QA 0d858a642e69","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6cc33d1-016b-4934-87db-c14a494ce554
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 6
Location: /v1/accounts/qa-0d858a642e69
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ab15aa79-1c0d-4ac4-90b4-0ff1c5f10380","handle":"qa-0d858a642e69","displayName":"QA 0d858a642e69","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.378907223Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-fa296566-6d79-4671-b17d-22475ffc8e6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa296566-6d79-4671-b17d-22475ffc8e6f
Content-Type: application/json

--- request body ---
{"handle":"qa-0d858a642e69","password":"****"}

--- response: 200 in 31 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa296566-6d79-4671-b17d-22475ffc8e6f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ab15aa79-1c0d-4ac4-90b4-0ff1c5f10380"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-84b21843-2aea-4ab1-9722-26fe7fcfd344

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84b21843-2aea-4ab1-9722-26fe7fcfd344
Content-Type: application/json

--- response: 404 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-84b21843-2aea-4ab1-9722-26fe7fcfd344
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-84b21843-2aea-4ab1-9722-26fe7fcfd344"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ca191a01-5669-43b7-94c5-2621fd219eb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca191a01-5669-43b7-94c5-2621fd219eb2
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ca191a01-5669-43b7-94c5-2621fd219eb2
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
correlation: qa-2373baef-fb12-473d-bfc2-0ffcd1b9141e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2373baef-fb12-473d-bfc2-0ffcd1b9141e
Content-Type: application/json

--- request body ---
{"handle":"qa-0d858a642e69","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2373baef-fb12-473d-bfc2-0ffcd1b9141e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2373baef-fb12-473d-bfc2-0ffcd1b9141e"}
```
