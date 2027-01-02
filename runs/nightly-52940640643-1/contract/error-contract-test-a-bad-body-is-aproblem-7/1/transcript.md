# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[7]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 73 | `qa-4aabd5c8-06e4-4c99-9e85-c3bb237226a9` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-5e8f2809-3085-4737-93c8-50d742988d09` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-e4e1cd13-3e16-418b-a4e6-4869d07c0c15` |
| 4 | `POST /v1/conversations` | 201 | 26 | `qa-2ef6b050-ea7b-4348-9e57-54224ca11859` |
| 5 | `PATCH /v1/accounts/me` | 415 | 40 | `qa-2bc6a177-890c-4a9d-9cd7-ecef993e0aba` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-28b62ada-5c23-4019-9d3d-bd44dd72991a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-f2011860-e769-4016-b4c1-1fc63d702cfe` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-ffbe7b7b-349a-4af3-9b9a-1ffeca64374e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-dc48b4d2-8e4b-4b21-a0e2-2456e6420a9a` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-b635a6f1-3309-4404-beb3-d4f2b4a6d238` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4aabd5c8-06e4-4c99-9e85-c3bb237226a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4aabd5c8-06e4-4c99-9e85-c3bb237226a9
Content-Type: application/json

--- request body ---
{"handle":"qa-02ef7db1d7e4","displayName":"QA 02ef7db1d7e4","password":"****","region":"eu"}

--- response: 201 in 73 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-4aabd5c8-06e4-4c99-9e85-c3bb237226a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Location: /v1/accounts/qa-02ef7db1d7e4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0e23803-4fdf-4a2a-be1f-41ea2af0a1be","handle":"qa-02ef7db1d7e4","displayName":"QA 02ef7db1d7e4","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.809046029Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5e8f2809-3085-4737-93c8-50d742988d09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e8f2809-3085-4737-93c8-50d742988d09
Content-Type: application/json

--- request body ---
{"handle":"qa-01820eef37b9","displayName":"QA 01820eef37b9","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e8f2809-3085-4737-93c8-50d742988d09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 8
Location: /v1/accounts/qa-01820eef37b9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7cccfc2f-8153-4674-8b68-c6fa6d45a952","handle":"qa-01820eef37b9","displayName":"QA 01820eef37b9","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.858122029Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e4e1cd13-3e16-418b-a4e6-4869d07c0c15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4e1cd13-3e16-418b-a4e6-4869d07c0c15
Content-Type: application/json

--- request body ---
{"handle":"qa-02ef7db1d7e4","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4e1cd13-3e16-418b-a4e6-4869d07c0c15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0e23803-4fdf-4a2a-be1f-41ea2af0a1be"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2ef6b050-ea7b-4348-9e57-54224ca11859

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ef6b050-ea7b-4348-9e57-54224ca11859
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-01820eef37b9","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ef6b050-ea7b-4348-9e57-54224ca11859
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
Location: /v1/conversations/cnv_b189da0e-7c65-446b-9fb2-00993dd7d483
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b189da0e-7c65-446b-9fb2-00993dd7d483","subject":"Error contract","status":"open","region":"eu","participants":["qa-02ef7db1d7e4","qa-01820eef37b9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:25.982359970Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-2bc6a177-890c-4a9d-9cd7-ecef993e0aba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bc6a177-890c-4a9d-9cd7-ecef993e0aba
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 40 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2bc6a177-890c-4a9d-9cd7-ecef993e0aba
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
Content-Length: 255

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-2bc6a177-890c-4a9d-9cd7-ecef993e0aba"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-28b62ada-5c23-4019-9d3d-bd44dd72991a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28b62ada-5c23-4019-9d3d-bd44dd72991a
Content-Type: application/json

--- request body ---
{"handle":"qa-01820eef37b9","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-28b62ada-5c23-4019-9d3d-bd44dd72991a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7cccfc2f-8153-4674-8b68-c6fa6d45a952"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f2011860-e769-4016-b4c1-1fc63d702cfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2011860-e769-4016-b4c1-1fc63d702cfe
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f2011860-e769-4016-b4c1-1fc63d702cfe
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
correlation: qa-ffbe7b7b-349a-4af3-9b9a-1ffeca64374e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffbe7b7b-349a-4af3-9b9a-1ffeca64374e
Content-Type: application/json

--- request body ---
{"handle":"qa-01820eef37b9","password":"****"}

--- response: 401 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ffbe7b7b-349a-4af3-9b9a-1ffeca64374e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ffbe7b7b-349a-4af3-9b9a-1ffeca64374e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dc48b4d2-8e4b-4b21-a0e2-2456e6420a9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc48b4d2-8e4b-4b21-a0e2-2456e6420a9a
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dc48b4d2-8e4b-4b21-a0e2-2456e6420a9a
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
correlation: qa-b635a6f1-3309-4404-beb3-d4f2b4a6d238

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b635a6f1-3309-4404-beb3-d4f2b4a6d238
Content-Type: application/json

--- request body ---
{"handle":"qa-02ef7db1d7e4","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b635a6f1-3309-4404-beb3-d4f2b4a6d238
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b635a6f1-3309-4404-beb3-d4f2b4a6d238"}
```
