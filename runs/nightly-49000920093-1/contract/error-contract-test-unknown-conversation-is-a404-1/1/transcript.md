# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-914737e9-d4f5-49b8-ad62-261040cab295` |
| 2 | `POST /v1/auth/token` | 200 | 21 | `qa-545f79af-9a71-4694-8237-64f8b7912c2a` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 4 | `qa-ede75bec-53dc-46d6-ad06-483d7a2d54f6` |
| 4 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-eb18c0c6-aab2-4235-bc6f-22fe4b354c39` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-85170e8c-ad31-44ad-9dad-02a4f7750493` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-914737e9-d4f5-49b8-ad62-261040cab295

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-914737e9-d4f5-49b8-ad62-261040cab295
Content-Type: application/json

--- request body ---
{"handle":"qa-2396401fae0c","displayName":"QA 2396401fae0c","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-914737e9-d4f5-49b8-ad62-261040cab295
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
Location: /v1/accounts/qa-2396401fae0c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_21ed183c-2791-435c-ac2b-7b888a719df8","handle":"qa-2396401fae0c","displayName":"QA 2396401fae0c","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.419965911Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-545f79af-9a71-4694-8237-64f8b7912c2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-545f79af-9a71-4694-8237-64f8b7912c2a
Content-Type: application/json

--- request body ---
{"handle":"qa-2396401fae0c","password":"****"}

--- response: 200 in 21 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-545f79af-9a71-4694-8237-64f8b7912c2a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_21ed183c-2791-435c-ac2b-7b888a719df8"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-ede75bec-53dc-46d6-ad06-483d7a2d54f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ede75bec-53dc-46d6-ad06-483d7a2d54f6
Content-Type: application/json

--- response: 404 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ede75bec-53dc-46d6-ad06-483d7a2d54f6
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-ede75bec-53dc-46d6-ad06-483d7a2d54f6"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eb18c0c6-aab2-4235-bc6f-22fe4b354c39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb18c0c6-aab2-4235-bc6f-22fe4b354c39
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eb18c0c6-aab2-4235-bc6f-22fe4b354c39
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
correlation: qa-85170e8c-ad31-44ad-9dad-02a4f7750493

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85170e8c-ad31-44ad-9dad-02a4f7750493
Content-Type: application/json

--- request body ---
{"handle":"qa-2396401fae0c","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-85170e8c-ad31-44ad-9dad-02a4f7750493
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-85170e8c-ad31-44ad-9dad-02a4f7750493"}
```
