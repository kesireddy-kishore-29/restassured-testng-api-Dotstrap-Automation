# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 340 | `qa-db19da13-66cb-46fe-b427-f9f2d5161349` |
| 2 | `POST /v1/accounts` | 201 | 57 | `qa-d5fd9045-a589-4403-8d62-761f205fcfd3` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-d2dc7058-8697-4b65-b4cd-00b5665597f7` |
| 4 | `POST /v1/conversations` | 201 | 51 | `qa-b05c9151-31eb-4c71-a831-4eb8b2d60b2b` |
| 5 | `POST /v1/accounts` | 503 | 16 | `qa-3dac66f8-4c3c-413f-b460-7a4da5236d4d` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-18fc2305-25f7-4fa7-bec8-ffe0998b4cae` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-f80c4da3-7eee-49c5-8379-d57d85c00faf` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-c0c3328a-a6b8-44b0-ba34-f704f3662d6f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-3876b71b-e0f9-4002-b493-30655701b3b7` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-1a254061-0030-401a-92c0-6e2cc49de496` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-db19da13-66cb-46fe-b427-f9f2d5161349

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db19da13-66cb-46fe-b427-f9f2d5161349
Content-Type: application/json

--- request body ---
{"handle":"qa-97c54b0ea7d0","displayName":"QA 97c54b0ea7d0","password":"****","region":"eu"}

--- response: 201 in 340 ms ---
Date: Sun, 27 Dec 2026 08:58:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-db19da13-66cb-46fe-b427-f9f2d5161349
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-97c54b0ea7d0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4386fce0-5614-4787-9f33-0e3692af0d96","handle":"qa-97c54b0ea7d0","displayName":"QA 97c54b0ea7d0","region":"eu","role":"user","createdAt":"2026-12-27T08:58:57.997482549Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d5fd9045-a589-4403-8d62-761f205fcfd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5fd9045-a589-4403-8d62-761f205fcfd3
Content-Type: application/json

--- request body ---
{"handle":"qa-274163f1c3c2","displayName":"QA 274163f1c3c2","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5fd9045-a589-4403-8d62-761f205fcfd3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-274163f1c3c2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2ebd07a8-41a2-47e6-b17e-3309b7357ce5","handle":"qa-274163f1c3c2","displayName":"QA 274163f1c3c2","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.373089540Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d2dc7058-8697-4b65-b4cd-00b5665597f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2dc7058-8697-4b65-b4cd-00b5665597f7
Content-Type: application/json

--- request body ---
{"handle":"qa-97c54b0ea7d0","password":"****"}

--- response: 200 in 40 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2dc7058-8697-4b65-b4cd-00b5665597f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4386fce0-5614-4787-9f33-0e3692af0d96"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b05c9151-31eb-4c71-a831-4eb8b2d60b2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b05c9151-31eb-4c71-a831-4eb8b2d60b2b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-274163f1c3c2","subject":"Error contract","message":"Hi"}

--- response: 201 in 51 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-b05c9151-31eb-4c71-a831-4eb8b2d60b2b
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
Location: /v1/conversations/cnv_6ebfdaea-d0ce-445a-b304-deaa791bae14
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6ebfdaea-d0ce-445a-b304-deaa791bae14","subject":"Error contract","status":"open","region":"eu","participants":["qa-97c54b0ea7d0","qa-274163f1c3c2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:58.525801304Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-3dac66f8-4c3c-413f-b460-7a4da5236d4d

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 028a1e76-1f69-41f8-a727-d272096194e2
X-Correlation-Id: qa-3dac66f8-4c3c-413f-b460-7a4da5236d4d
Content-Type: application/json

--- request body ---
{"handle":"qa-ff8b2a5e25af","displayName":"QA ff8b2a5e25af","password":"****","region":"eu"}

--- response: 503 in 16 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3dac66f8-4c3c-413f-b460-7a4da5236d4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-3dac66f8-4c3c-413f-b460-7a4da5236d4d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-18fc2305-25f7-4fa7-bec8-ffe0998b4cae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18fc2305-25f7-4fa7-bec8-ffe0998b4cae
Content-Type: application/json

--- request body ---
{"handle":"qa-274163f1c3c2","password":"****"}

--- response: 200 in 37 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-18fc2305-25f7-4fa7-bec8-ffe0998b4cae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2ebd07a8-41a2-47e6-b17e-3309b7357ce5"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f80c4da3-7eee-49c5-8379-d57d85c00faf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f80c4da3-7eee-49c5-8379-d57d85c00faf
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f80c4da3-7eee-49c5-8379-d57d85c00faf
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
correlation: qa-c0c3328a-a6b8-44b0-ba34-f704f3662d6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0c3328a-a6b8-44b0-ba34-f704f3662d6f
Content-Type: application/json

--- request body ---
{"handle":"qa-274163f1c3c2","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0c3328a-a6b8-44b0-ba34-f704f3662d6f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c0c3328a-a6b8-44b0-ba34-f704f3662d6f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3876b71b-e0f9-4002-b493-30655701b3b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3876b71b-e0f9-4002-b493-30655701b3b7
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3876b71b-e0f9-4002-b493-30655701b3b7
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
correlation: qa-1a254061-0030-401a-92c0-6e2cc49de496

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a254061-0030-401a-92c0-6e2cc49de496
Content-Type: application/json

--- request body ---
{"handle":"qa-97c54b0ea7d0","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1a254061-0030-401a-92c0-6e2cc49de496
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1a254061-0030-401a-92c0-6e2cc49de496"}
```
