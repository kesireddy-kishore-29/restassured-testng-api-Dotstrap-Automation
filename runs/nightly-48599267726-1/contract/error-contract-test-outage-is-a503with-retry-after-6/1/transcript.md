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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-94353a63-8c2b-4207-991a-2c3ed34ddbcf` |
| 2 | `POST /v1/accounts` | 201 | 53 | `qa-f40d4a0b-abde-4ee9-a5e3-074f4402facc` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-05c42da6-bca7-4820-a648-deb7b67c490c` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-9fa5717a-4bb8-43c4-9ac8-4a21d87b8f4b` |
| 5 | `POST /v1/conversations` | 503 | 36 | `qa-e02ad298-b6f9-46cf-874a-05f209c35225` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-3f6b23cd-b6ab-464c-b8a8-875ecca43f0f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-5a5ba10b-60f0-48df-a1ee-e006a437f3a7` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-591fa0b5-1769-43d2-aed4-34f521121239` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-386e0b86-aef7-47fc-ac35-816c13c96683` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-74bf4cf7-61fb-438c-89be-53f5e777b62f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-94353a63-8c2b-4207-991a-2c3ed34ddbcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94353a63-8c2b-4207-991a-2c3ed34ddbcf
Content-Type: application/json

--- request body ---
{"handle":"qa-3725f6d42ed7","displayName":"QA 3725f6d42ed7","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-94353a63-8c2b-4207-991a-2c3ed34ddbcf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 7
Location: /v1/accounts/qa-3725f6d42ed7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3b4ef5e3-67f8-400a-8813-fcdf97cbc246","handle":"qa-3725f6d42ed7","displayName":"QA 3725f6d42ed7","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.542237307Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f40d4a0b-abde-4ee9-a5e3-074f4402facc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f40d4a0b-abde-4ee9-a5e3-074f4402facc
Content-Type: application/json

--- request body ---
{"handle":"qa-76b96ac7a813","displayName":"QA 76b96ac7a813","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-f40d4a0b-abde-4ee9-a5e3-074f4402facc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 7
Location: /v1/accounts/qa-76b96ac7a813
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bdfe4cb0-aef4-4d50-a3a1-e902f076cc49","handle":"qa-76b96ac7a813","displayName":"QA 76b96ac7a813","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.647381475Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-05c42da6-bca7-4820-a648-deb7b67c490c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05c42da6-bca7-4820-a648-deb7b67c490c
Content-Type: application/json

--- request body ---
{"handle":"qa-3725f6d42ed7","password":"****"}

--- response: 200 in 44 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-05c42da6-bca7-4820-a648-deb7b67c490c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3b4ef5e3-67f8-400a-8813-fcdf97cbc246"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9fa5717a-4bb8-43c4-9ac8-4a21d87b8f4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fa5717a-4bb8-43c4-9ac8-4a21d87b8f4b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-76b96ac7a813","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fa5717a-4bb8-43c4-9ac8-4a21d87b8f4b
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
Location: /v1/conversations/cnv_0e81a5d6-9d63-47f1-b3d5-26b97ef359c7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0e81a5d6-9d63-47f1-b3d5-26b97ef359c7","subject":"Error contract","status":"open","region":"eu","participants":["qa-3725f6d42ed7","qa-76b96ac7a813"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:21.788220652Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-e02ad298-b6f9-46cf-874a-05f209c35225

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 81a3ef43-dac4-4fac-b37f-83ed336fe0a1
X-Correlation-Id: qa-e02ad298-b6f9-46cf-874a-05f209c35225
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3725f6d42ed7","subject":"Probe","message":"Hi"}

--- response: 503 in 36 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e02ad298-b6f9-46cf-874a-05f209c35225
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-e02ad298-b6f9-46cf-874a-05f209c35225"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3f6b23cd-b6ab-464c-b8a8-875ecca43f0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f6b23cd-b6ab-464c-b8a8-875ecca43f0f
Content-Type: application/json

--- request body ---
{"handle":"qa-76b96ac7a813","password":"****"}

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f6b23cd-b6ab-464c-b8a8-875ecca43f0f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bdfe4cb0-aef4-4d50-a3a1-e902f076cc49"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5a5ba10b-60f0-48df-a1ee-e006a437f3a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a5ba10b-60f0-48df-a1ee-e006a437f3a7
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5a5ba10b-60f0-48df-a1ee-e006a437f3a7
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
correlation: qa-591fa0b5-1769-43d2-aed4-34f521121239

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-591fa0b5-1769-43d2-aed4-34f521121239
Content-Type: application/json

--- request body ---
{"handle":"qa-76b96ac7a813","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-591fa0b5-1769-43d2-aed4-34f521121239
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-591fa0b5-1769-43d2-aed4-34f521121239"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-386e0b86-aef7-47fc-ac35-816c13c96683

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-386e0b86-aef7-47fc-ac35-816c13c96683
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-386e0b86-aef7-47fc-ac35-816c13c96683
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
correlation: qa-74bf4cf7-61fb-438c-89be-53f5e777b62f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74bf4cf7-61fb-438c-89be-53f5e777b62f
Content-Type: application/json

--- request body ---
{"handle":"qa-3725f6d42ed7","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-74bf4cf7-61fb-438c-89be-53f5e777b62f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-74bf4cf7-61fb-438c-89be-53f5e777b62f"}
```
