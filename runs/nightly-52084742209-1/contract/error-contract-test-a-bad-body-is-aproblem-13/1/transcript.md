# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-f51db451-007e-4b37-8281-13f94c17a757` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-2195fa2e-b6bb-40e9-a1c9-6e659e940d13` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-8242a650-d891-4792-82cb-7420d353540a` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-55f671f8-9bb2-463b-b3ad-27f27e870d40` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 19 | `qa-ece8fe8a-5e32-4e6f-8292-bb24f8f63ce2` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-2a46310b-e0bd-4a4d-be67-c80ee5f568b0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-cecd0086-6d69-4239-9ff0-fc272c2c12ab` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-d5bab6d1-8ba6-45ca-82f2-1024f40022fd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-580e3ee8-6948-45a4-ba3d-bc3590752bf9` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-22a0ee61-f5a7-4a30-8ba8-e5aa26c11da8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f51db451-007e-4b37-8281-13f94c17a757

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f51db451-007e-4b37-8281-13f94c17a757
Content-Type: application/json

--- request body ---
{"handle":"qa-127d84accefd","displayName":"QA 127d84accefd","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f51db451-007e-4b37-8281-13f94c17a757
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 8
Location: /v1/accounts/qa-127d84accefd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9bc93580-554d-4535-801e-12be0feb5ad1","handle":"qa-127d84accefd","displayName":"QA 127d84accefd","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.294673324Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2195fa2e-b6bb-40e9-a1c9-6e659e940d13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2195fa2e-b6bb-40e9-a1c9-6e659e940d13
Content-Type: application/json

--- request body ---
{"handle":"qa-b09fafaa4cc9","displayName":"QA b09fafaa4cc9","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2195fa2e-b6bb-40e9-a1c9-6e659e940d13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 8
Location: /v1/accounts/qa-b09fafaa4cc9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f414011c-7140-491f-b1d1-c59eae331258","handle":"qa-b09fafaa4cc9","displayName":"QA b09fafaa4cc9","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.331217975Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8242a650-d891-4792-82cb-7420d353540a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8242a650-d891-4792-82cb-7420d353540a
Content-Type: application/json

--- request body ---
{"handle":"qa-127d84accefd","password":"****"}

--- response: 200 in 33 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8242a650-d891-4792-82cb-7420d353540a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9bc93580-554d-4535-801e-12be0feb5ad1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-55f671f8-9bb2-463b-b3ad-27f27e870d40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55f671f8-9bb2-463b-b3ad-27f27e870d40
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b09fafaa4cc9","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-55f671f8-9bb2-463b-b3ad-27f27e870d40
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
Location: /v1/conversations/cnv_7568e25a-69b9-4a08-ac1f-43b7f4d8bd29
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7568e25a-69b9-4a08-ac1f-43b7f4d8bd29","subject":"Error contract","status":"open","region":"eu","participants":["qa-127d84accefd","qa-b09fafaa4cc9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.409926626Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_7568e25a-69b9-4a08-ac1f-43b7f4d8bd29/messages
correlation: qa-ece8fe8a-5e32-4e6f-8292-bb24f8f63ce2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ece8fe8a-5e32-4e6f-8292-bb24f8f63ce2
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ece8fe8a-5e32-4e6f-8292-bb24f8f63ce2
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_7568e25a-69b9-4a08-ac1f-43b7f4d8bd29/messages","correlationId":"qa-ece8fe8a-5e32-4e6f-8292-bb24f8f63ce2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2a46310b-e0bd-4a4d-be67-c80ee5f568b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a46310b-e0bd-4a4d-be67-c80ee5f568b0
Content-Type: application/json

--- request body ---
{"handle":"qa-b09fafaa4cc9","password":"****"}

--- response: 200 in 22 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a46310b-e0bd-4a4d-be67-c80ee5f568b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f414011c-7140-491f-b1d1-c59eae331258"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cecd0086-6d69-4239-9ff0-fc272c2c12ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cecd0086-6d69-4239-9ff0-fc272c2c12ab
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cecd0086-6d69-4239-9ff0-fc272c2c12ab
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-d5bab6d1-8ba6-45ca-82f2-1024f40022fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5bab6d1-8ba6-45ca-82f2-1024f40022fd
Content-Type: application/json

--- request body ---
{"handle":"qa-b09fafaa4cc9","password":"****"}

--- response: 401 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d5bab6d1-8ba6-45ca-82f2-1024f40022fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d5bab6d1-8ba6-45ca-82f2-1024f40022fd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-580e3ee8-6948-45a4-ba3d-bc3590752bf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-580e3ee8-6948-45a4-ba3d-bc3590752bf9
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-580e3ee8-6948-45a4-ba3d-bc3590752bf9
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-22a0ee61-f5a7-4a30-8ba8-e5aa26c11da8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22a0ee61-f5a7-4a30-8ba8-e5aa26c11da8
Content-Type: application/json

--- request body ---
{"handle":"qa-127d84accefd","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-22a0ee61-f5a7-4a30-8ba8-e5aa26c11da8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-22a0ee61-f5a7-4a30-8ba8-e5aa26c11da8"}
```
