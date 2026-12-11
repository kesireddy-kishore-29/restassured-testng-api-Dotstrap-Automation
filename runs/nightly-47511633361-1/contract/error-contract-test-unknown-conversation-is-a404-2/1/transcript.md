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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-96be70ca-c161-4a77-9b75-8fd811799aae` |
| 2 | `POST /v1/auth/token` | 200 | 9 | `qa-e536ea10-3c80-4771-965a-b6701f634a1a` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 8 | `qa-8301e922-6d95-4207-9d9e-af8acdf96b55` |
| 4 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-144b1a4e-d666-4e7c-ac80-2936f15f6297` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-9469f492-e7c6-4bf6-baca-4ae7c311b9a3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-96be70ca-c161-4a77-9b75-8fd811799aae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96be70ca-c161-4a77-9b75-8fd811799aae
Content-Type: application/json

--- request body ---
{"handle":"qa-8f5c78eeefc9","displayName":"QA 8f5c78eeefc9","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-96be70ca-c161-4a77-9b75-8fd811799aae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 7
Location: /v1/accounts/qa-8f5c78eeefc9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3b70176f-6178-403b-8e0e-9a185e9fc2e0","handle":"qa-8f5c78eeefc9","displayName":"QA 8f5c78eeefc9","region":"eu","role":"user","createdAt":"2026-12-05T10:53:51.171283182Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e536ea10-3c80-4771-965a-b6701f634a1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e536ea10-3c80-4771-965a-b6701f634a1a
Content-Type: application/json

--- request body ---
{"handle":"qa-8f5c78eeefc9","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-e536ea10-3c80-4771-965a-b6701f634a1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3b70176f-6178-403b-8e0e-9a185e9fc2e0"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-8301e922-6d95-4207-9d9e-af8acdf96b55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8301e922-6d95-4207-9d9e-af8acdf96b55
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8301e922-6d95-4207-9d9e-af8acdf96b55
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-8301e922-6d95-4207-9d9e-af8acdf96b55"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-144b1a4e-d666-4e7c-ac80-2936f15f6297

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-144b1a4e-d666-4e7c-ac80-2936f15f6297
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-144b1a4e-d666-4e7c-ac80-2936f15f6297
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
correlation: qa-9469f492-e7c6-4bf6-baca-4ae7c311b9a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9469f492-e7c6-4bf6-baca-4ae7c311b9a3
Content-Type: application/json

--- request body ---
{"handle":"qa-8f5c78eeefc9","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9469f492-e7c6-4bf6-baca-4ae7c311b9a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9469f492-e7c6-4bf6-baca-4ae7c311b9a3"}
```
