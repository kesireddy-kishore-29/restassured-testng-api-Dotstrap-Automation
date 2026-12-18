# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-78291a2c-212c-4eea-ac31-84b5f3b525bb` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-089b8ed0-fcf0-402a-af60-efc83ccfc8c9` |
| 3 | `POST /v1/auth/token` | 200 | 55 | `qa-75e1df6a-7431-4dbd-9cd4-2435264602b8` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-31939926-1008-474f-ab87-653ebd884a49` |
| 5 | `GET /v1/conversations/{id}` | 503 | 11 | `qa-379cf42a-20a7-48f8-83fc-368cf0fbef1f` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-62ae5c76-eb92-430a-8fa3-3cd8d44e7bc6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 41 | `qa-0c2118d7-ec2f-41de-a099-09cb8b4b473d` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-e42a3784-11ea-4b32-9ba6-3fd1a4e18d8d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-16644775-387f-4900-80f5-950339886613` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-1189fae7-8476-4a55-b587-98fcda9e5bae` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-78291a2c-212c-4eea-ac31-84b5f3b525bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78291a2c-212c-4eea-ac31-84b5f3b525bb
Content-Type: application/json

--- request body ---
{"handle":"qa-cffb90bc50c7","displayName":"QA cffb90bc50c7","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-78291a2c-212c-4eea-ac31-84b5f3b525bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 8
Location: /v1/accounts/qa-cffb90bc50c7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_353c27e8-de8c-4590-86eb-a3ef063ebe42","handle":"qa-cffb90bc50c7","displayName":"QA cffb90bc50c7","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.093306160Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-089b8ed0-fcf0-402a-af60-efc83ccfc8c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-089b8ed0-fcf0-402a-af60-efc83ccfc8c9
Content-Type: application/json

--- request body ---
{"handle":"qa-e03eb9a2e75e","displayName":"QA e03eb9a2e75e","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-089b8ed0-fcf0-402a-af60-efc83ccfc8c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 8
Location: /v1/accounts/qa-e03eb9a2e75e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8fb17f6f-e156-4abf-975f-691ff11ce16c","handle":"qa-e03eb9a2e75e","displayName":"QA e03eb9a2e75e","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.162892345Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-75e1df6a-7431-4dbd-9cd4-2435264602b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75e1df6a-7431-4dbd-9cd4-2435264602b8
Content-Type: application/json

--- request body ---
{"handle":"qa-cffb90bc50c7","password":"****"}

--- response: 200 in 55 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-75e1df6a-7431-4dbd-9cd4-2435264602b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_353c27e8-de8c-4590-86eb-a3ef063ebe42"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-31939926-1008-474f-ab87-653ebd884a49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31939926-1008-474f-ab87-653ebd884a49
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e03eb9a2e75e","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-31939926-1008-474f-ab87-653ebd884a49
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
Location: /v1/conversations/cnv_0fc9aef1-8a63-41fa-9bdf-fffd13983158
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0fc9aef1-8a63-41fa-9bdf-fffd13983158","subject":"Error contract","status":"open","region":"eu","participants":["qa-cffb90bc50c7","qa-e03eb9a2e75e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.264007394Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_0fc9aef1-8a63-41fa-9bdf-fffd13983158
correlation: qa-379cf42a-20a7-48f8-83fc-368cf0fbef1f

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 8514fb7a-f921-4893-a1bf-369c40103dcd
X-Correlation-Id: qa-379cf42a-20a7-48f8-83fc-368cf0fbef1f
Content-Type: application/json

--- response: 503 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-379cf42a-20a7-48f8-83fc-368cf0fbef1f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_0fc9aef1-8a63-41fa-9bdf-fffd13983158","correlationId":"qa-379cf42a-20a7-48f8-83fc-368cf0fbef1f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-62ae5c76-eb92-430a-8fa3-3cd8d44e7bc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62ae5c76-eb92-430a-8fa3-3cd8d44e7bc6
Content-Type: application/json

--- request body ---
{"handle":"qa-e03eb9a2e75e","password":"****"}

--- response: 200 in 32 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-62ae5c76-eb92-430a-8fa3-3cd8d44e7bc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8fb17f6f-e156-4abf-975f-691ff11ce16c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0c2118d7-ec2f-41de-a099-09cb8b4b473d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c2118d7-ec2f-41de-a099-09cb8b4b473d
Content-Type: application/json

--- response: 204 in 41 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0c2118d7-ec2f-41de-a099-09cb8b4b473d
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
correlation: qa-e42a3784-11ea-4b32-9ba6-3fd1a4e18d8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e42a3784-11ea-4b32-9ba6-3fd1a4e18d8d
Content-Type: application/json

--- request body ---
{"handle":"qa-e03eb9a2e75e","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e42a3784-11ea-4b32-9ba6-3fd1a4e18d8d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e42a3784-11ea-4b32-9ba6-3fd1a4e18d8d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-16644775-387f-4900-80f5-950339886613

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16644775-387f-4900-80f5-950339886613
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-16644775-387f-4900-80f5-950339886613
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
correlation: qa-1189fae7-8476-4a55-b587-98fcda9e5bae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1189fae7-8476-4a55-b587-98fcda9e5bae
Content-Type: application/json

--- request body ---
{"handle":"qa-cffb90bc50c7","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1189fae7-8476-4a55-b587-98fcda9e5bae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1189fae7-8476-4a55-b587-98fcda9e5bae"}
```
