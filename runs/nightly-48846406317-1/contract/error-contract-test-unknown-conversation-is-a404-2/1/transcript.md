# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-007220fb-ae93-42be-9e57-61af68ad4671` |
| 2 | `POST /v1/auth/token` | 200 | 23 | `qa-2c0a8036-2545-4c44-aa40-98c99db5dd11` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 17 | `qa-131e5004-df81-4200-80c9-6305d6c3dc5b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-816057a0-49b9-4fa5-93eb-ce44fc83c308` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-199c396a-ce86-45e9-8342-73d2f6a90f11` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-007220fb-ae93-42be-9e57-61af68ad4671

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-007220fb-ae93-42be-9e57-61af68ad4671
Content-Type: application/json

--- request body ---
{"handle":"qa-f15e24a67e14","displayName":"QA f15e24a67e14","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-007220fb-ae93-42be-9e57-61af68ad4671
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 5
Location: /v1/accounts/qa-f15e24a67e14
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d2f88cbd-47d5-41c2-aacd-d742f577e52d","handle":"qa-f15e24a67e14","displayName":"QA f15e24a67e14","region":"eu","role":"user","createdAt":"2026-12-11T18:22:19.553383578Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2c0a8036-2545-4c44-aa40-98c99db5dd11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c0a8036-2545-4c44-aa40-98c99db5dd11
Content-Type: application/json

--- request body ---
{"handle":"qa-f15e24a67e14","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c0a8036-2545-4c44-aa40-98c99db5dd11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d2f88cbd-47d5-41c2-aacd-d742f577e52d"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-131e5004-df81-4200-80c9-6305d6c3dc5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-131e5004-df81-4200-80c9-6305d6c3dc5b
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-131e5004-df81-4200-80c9-6305d6c3dc5b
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-131e5004-df81-4200-80c9-6305d6c3dc5b"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-816057a0-49b9-4fa5-93eb-ce44fc83c308

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-816057a0-49b9-4fa5-93eb-ce44fc83c308
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-816057a0-49b9-4fa5-93eb-ce44fc83c308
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
correlation: qa-199c396a-ce86-45e9-8342-73d2f6a90f11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-199c396a-ce86-45e9-8342-73d2f6a90f11
Content-Type: application/json

--- request body ---
{"handle":"qa-f15e24a67e14","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-199c396a-ce86-45e9-8342-73d2f6a90f11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-199c396a-ce86-45e9-8342-73d2f6a90f11"}
```
