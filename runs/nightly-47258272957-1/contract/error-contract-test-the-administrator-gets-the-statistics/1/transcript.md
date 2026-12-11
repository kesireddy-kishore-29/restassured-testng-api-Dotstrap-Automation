# Transcript: The administrator gets the service statistics

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#theAdministratorGetsTheStatistics` |
| Features | FEAT-AUTHZ-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-3d6860b5-a795-469d-ad12-6e0b47767d79` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-474cf86e-c554-464c-be66-c2344681cae4` |
| 3 | `POST /v1/auth/token` | 200 | 13 | `qa-f516e580-360e-4b6b-a51d-d27eebf9be93` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-55328467-38ea-423b-863c-3e43b8d123d9` |
| 5 | `POST /v1/auth/token` | 200 | 14 | `qa-5b00a988-bbd8-4949-9b17-f40e74372aba` |
| 6 | `GET /v1/admin/stats` | 200 | 36 | `qa-a10d1bb1-8a12-4b89-baa9-6d9c443a3126` |
| 7 | `POST /v1/auth/token` | 200 | 20 | `qa-4c6f3a72-3016-4341-b684-cd6be7881d59` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-e61af989-ce92-4d01-a9a3-a31c8f838348` |
| 9 | `POST /v1/auth/token` | 401 | 14 | `qa-e37dbfac-b252-485d-b4fa-d65179a86884` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-ba4b5c92-2db8-4905-a647-8cebcf3ce896` |
| 11 | `POST /v1/auth/token` | 401 | 13 | `qa-a94a9669-56f5-4c5f-b294-f075b6f2bb45` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3d6860b5-a795-469d-ad12-6e0b47767d79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d6860b5-a795-469d-ad12-6e0b47767d79
Content-Type: application/json

--- request body ---
{"handle":"qa-2263c317f43b","displayName":"QA 2263c317f43b","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d6860b5-a795-469d-ad12-6e0b47767d79
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 5
Location: /v1/accounts/qa-2263c317f43b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_316eb614-9aba-4252-8345-f0225df92668","handle":"qa-2263c317f43b","displayName":"QA 2263c317f43b","region":"eu","role":"user","createdAt":"2026-12-04T03:19:56.735963431Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-474cf86e-c554-464c-be66-c2344681cae4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-474cf86e-c554-464c-be66-c2344681cae4
Content-Type: application/json

--- request body ---
{"handle":"qa-5c3e39907113","displayName":"QA 5c3e39907113","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-474cf86e-c554-464c-be66-c2344681cae4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 5
Location: /v1/accounts/qa-5c3e39907113
X-Served-Region: eu
Content-Length: 181

{"id":"acc_73b8a305-5f06-4e0a-8a0c-df5349e24629","handle":"qa-5c3e39907113","displayName":"QA 5c3e39907113","region":"eu","role":"user","createdAt":"2026-12-04T03:19:56.768485481Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f516e580-360e-4b6b-a51d-d27eebf9be93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f516e580-360e-4b6b-a51d-d27eebf9be93
Content-Type: application/json

--- request body ---
{"handle":"qa-2263c317f43b","password":"****"}

--- response: 200 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-f516e580-360e-4b6b-a51d-d27eebf9be93
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_316eb614-9aba-4252-8345-f0225df92668"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-55328467-38ea-423b-863c-3e43b8d123d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55328467-38ea-423b-863c-3e43b8d123d9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5c3e39907113","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-55328467-38ea-423b-863c-3e43b8d123d9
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
Location: /v1/conversations/cnv_e145d50e-07cc-4c95-bfe7-5f200b9cf749
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e145d50e-07cc-4c95-bfe7-5f200b9cf749","subject":"Error contract","status":"open","region":"eu","participants":["qa-2263c317f43b","qa-5c3e39907113"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:56.834285578Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-5b00a988-bbd8-4949-9b17-f40e74372aba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b00a988-bbd8-4949-9b17-f40e74372aba
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b00a988-bbd8-4949-9b17-f40e74372aba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_205d069a-f5bd-452b-a9da-af0039359f6a"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-a10d1bb1-8a12-4b89-baa9-6d9c443a3126

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a10d1bb1-8a12-4b89-baa9-6d9c443a3126
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-a10d1bb1-8a12-4b89-baa9-6d9c443a3126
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
Content-Length: 47

{"accounts":10,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-4c6f3a72-3016-4341-b684-cd6be7881d59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c6f3a72-3016-4341-b684-cd6be7881d59
Content-Type: application/json

--- request body ---
{"handle":"qa-5c3e39907113","password":"****"}

--- response: 200 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c6f3a72-3016-4341-b684-cd6be7881d59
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_73b8a305-5f06-4e0a-8a0c-df5349e24629"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e61af989-ce92-4d01-a9a3-a31c8f838348

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e61af989-ce92-4d01-a9a3-a31c8f838348
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e61af989-ce92-4d01-a9a3-a31c8f838348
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-e37dbfac-b252-485d-b4fa-d65179a86884

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e37dbfac-b252-485d-b4fa-d65179a86884
Content-Type: application/json

--- request body ---
{"handle":"qa-5c3e39907113","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e37dbfac-b252-485d-b4fa-d65179a86884
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e37dbfac-b252-485d-b4fa-d65179a86884"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ba4b5c92-2db8-4905-a647-8cebcf3ce896

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba4b5c92-2db8-4905-a647-8cebcf3ce896
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ba4b5c92-2db8-4905-a647-8cebcf3ce896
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-a94a9669-56f5-4c5f-b294-f075b6f2bb45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a94a9669-56f5-4c5f-b294-f075b6f2bb45
Content-Type: application/json

--- request body ---
{"handle":"qa-2263c317f43b","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a94a9669-56f5-4c5f-b294-f075b6f2bb45
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a94a9669-56f5-4c5f-b294-f075b6f2bb45"}
```
