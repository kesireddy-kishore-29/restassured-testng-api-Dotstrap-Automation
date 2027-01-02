# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[6]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-36d649c0-c322-4acd-a233-cc9b597ea9ae` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-c1cf6ff4-aaaa-4ec3-9e26-98ce8c6c1cec` |
| 3 | `POST /v1/auth/token` | 200 | 52 | `qa-4faba1e0-0cdc-429e-a3f8-0f40ec18fb67` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-fade411c-2871-4823-bf36-80eaa1f69b7a` |
| 5 | `POST /v1/conversations` | 503 | 10 | `qa-3a93aa45-29e3-4dfb-95bf-d466a952dc1f` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-e953e0eb-972b-41ad-bdc0-8e7569934ea9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-3c0a20a8-bf64-49be-89f9-fd234caa34a5` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-75769d3c-fc15-4e67-964b-35ebf2b835e8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-f78e1aca-b54a-47c4-b6a7-6b3d5c54b33b` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-80337496-0cf7-4613-be70-4c5d69af0c45` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-36d649c0-c322-4acd-a233-cc9b597ea9ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36d649c0-c322-4acd-a233-cc9b597ea9ae
Content-Type: application/json

--- request body ---
{"handle":"qa-3a2084e6bf8a","displayName":"QA 3a2084e6bf8a","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-36d649c0-c322-4acd-a233-cc9b597ea9ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 9
Location: /v1/accounts/qa-3a2084e6bf8a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ef539d1d-4441-4369-b0a4-92c9758822f5","handle":"qa-3a2084e6bf8a","displayName":"QA 3a2084e6bf8a","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.081900596Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c1cf6ff4-aaaa-4ec3-9e26-98ce8c6c1cec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1cf6ff4-aaaa-4ec3-9e26-98ce8c6c1cec
Content-Type: application/json

--- request body ---
{"handle":"qa-17ae5bc45b5d","displayName":"QA 17ae5bc45b5d","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1cf6ff4-aaaa-4ec3-9e26-98ce8c6c1cec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 9
Location: /v1/accounts/qa-17ae5bc45b5d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f1a74ca0-7515-4229-956f-fd77724d2a41","handle":"qa-17ae5bc45b5d","displayName":"QA 17ae5bc45b5d","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.120874997Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4faba1e0-0cdc-429e-a3f8-0f40ec18fb67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4faba1e0-0cdc-429e-a3f8-0f40ec18fb67
Content-Type: application/json

--- request body ---
{"handle":"qa-3a2084e6bf8a","password":"****"}

--- response: 200 in 52 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4faba1e0-0cdc-429e-a3f8-0f40ec18fb67
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ef539d1d-4441-4369-b0a4-92c9758822f5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fade411c-2871-4823-bf36-80eaa1f69b7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fade411c-2871-4823-bf36-80eaa1f69b7a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-17ae5bc45b5d","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fade411c-2871-4823-bf36-80eaa1f69b7a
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
Location: /v1/conversations/cnv_cf65f7c5-59a2-46f6-810d-2ef220476a69
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_cf65f7c5-59a2-46f6-810d-2ef220476a69","subject":"Error contract","status":"open","region":"eu","participants":["qa-3a2084e6bf8a","qa-17ae5bc45b5d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.215499744Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3a93aa45-29e3-4dfb-95bf-d466a952dc1f

--- request headers ---
Accept: application/json
X-Fault-Key: 4268fbbd-2a7e-4d6c-8ca2-d555f9536ecc
X-Fault: unavailable-once
X-Correlation-Id: qa-3a93aa45-29e3-4dfb-95bf-d466a952dc1f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3a2084e6bf8a","subject":"Probe","message":"Hi"}

--- response: 503 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3a93aa45-29e3-4dfb-95bf-d466a952dc1f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-3a93aa45-29e3-4dfb-95bf-d466a952dc1f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e953e0eb-972b-41ad-bdc0-8e7569934ea9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e953e0eb-972b-41ad-bdc0-8e7569934ea9
Content-Type: application/json

--- request body ---
{"handle":"qa-17ae5bc45b5d","password":"****"}

--- response: 200 in 40 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-e953e0eb-972b-41ad-bdc0-8e7569934ea9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1a74ca0-7515-4229-956f-fd77724d2a41"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3c0a20a8-bf64-49be-89f9-fd234caa34a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c0a20a8-bf64-49be-89f9-fd234caa34a5
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3c0a20a8-bf64-49be-89f9-fd234caa34a5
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
correlation: qa-75769d3c-fc15-4e67-964b-35ebf2b835e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75769d3c-fc15-4e67-964b-35ebf2b835e8
Content-Type: application/json

--- request body ---
{"handle":"qa-17ae5bc45b5d","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75769d3c-fc15-4e67-964b-35ebf2b835e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-75769d3c-fc15-4e67-964b-35ebf2b835e8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f78e1aca-b54a-47c4-b6a7-6b3d5c54b33b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f78e1aca-b54a-47c4-b6a7-6b3d5c54b33b
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f78e1aca-b54a-47c4-b6a7-6b3d5c54b33b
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-80337496-0cf7-4613-be70-4c5d69af0c45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80337496-0cf7-4613-be70-4c5d69af0c45
Content-Type: application/json

--- request body ---
{"handle":"qa-3a2084e6bf8a","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80337496-0cf7-4613-be70-4c5d69af0c45
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80337496-0cf7-4613-be70-4c5d69af0c45"}
```
