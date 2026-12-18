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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-4af07d58-55aa-4de7-81d3-1789a3296487` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-e5526377-2690-4f28-b019-377b4d468ae8` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-72b5992c-81f1-4503-9912-6d7cba69f472` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-b52798ab-2b8e-4fea-9942-ae3bc6ee258b` |
| 5 | `POST /v1/auth/token` | 200 | 17 | `qa-50893da3-14be-4f0a-979b-2c1bcc0be59d` |
| 6 | `GET /v1/admin/stats` | 200 | 22 | `qa-be90b08e-52c5-462f-9165-e816ae096028` |
| 7 | `POST /v1/auth/token` | 200 | 21 | `qa-af0a0c11-de8e-4021-8415-5f318f4400fb` |
| 8 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-bfa7ae44-259c-4568-819a-47b338de0fa5` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-e5c47fdc-9299-418b-9e78-c646e0410ae2` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-4933bbf4-98ad-46a7-9c9d-86cb38c72f5a` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-7268b353-0141-47a6-bbdf-f05bfeefd419` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4af07d58-55aa-4de7-81d3-1789a3296487

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4af07d58-55aa-4de7-81d3-1789a3296487
Content-Type: application/json

--- request body ---
{"handle":"qa-3dc108df1329","displayName":"QA 3dc108df1329","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4af07d58-55aa-4de7-81d3-1789a3296487
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 6
Location: /v1/accounts/qa-3dc108df1329
X-Served-Region: eu
Content-Length: 181

{"id":"acc_73afdb3a-81f6-42d0-b444-08cc959823a0","handle":"qa-3dc108df1329","displayName":"QA 3dc108df1329","region":"eu","role":"user","createdAt":"2026-12-11T18:22:19.269896442Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e5526377-2690-4f28-b019-377b4d468ae8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5526377-2690-4f28-b019-377b4d468ae8
Content-Type: application/json

--- request body ---
{"handle":"qa-e03da7f16b03","displayName":"QA e03da7f16b03","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5526377-2690-4f28-b019-377b4d468ae8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 6
Location: /v1/accounts/qa-e03da7f16b03
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7a1574e2-8cc2-4642-be75-782c14830cab","handle":"qa-e03da7f16b03","displayName":"QA e03da7f16b03","region":"eu","role":"user","createdAt":"2026-12-11T18:22:19.294077006Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-72b5992c-81f1-4503-9912-6d7cba69f472

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72b5992c-81f1-4503-9912-6d7cba69f472
Content-Type: application/json

--- request body ---
{"handle":"qa-3dc108df1329","password":"****"}

--- response: 200 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-72b5992c-81f1-4503-9912-6d7cba69f472
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_73afdb3a-81f6-42d0-b444-08cc959823a0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b52798ab-2b8e-4fea-9942-ae3bc6ee258b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b52798ab-2b8e-4fea-9942-ae3bc6ee258b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e03da7f16b03","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b52798ab-2b8e-4fea-9942-ae3bc6ee258b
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
Location: /v1/conversations/cnv_66183b41-3ac6-4eed-8ffa-d81a72933267
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_66183b41-3ac6-4eed-8ffa-d81a72933267","subject":"Error contract","status":"open","region":"eu","participants":["qa-3dc108df1329","qa-e03da7f16b03"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:19.352851638Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-50893da3-14be-4f0a-979b-2c1bcc0be59d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50893da3-14be-4f0a-979b-2c1bcc0be59d
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-50893da3-14be-4f0a-979b-2c1bcc0be59d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4d339f70-fe2c-482d-97dc-b2c70218f47a"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-be90b08e-52c5-462f-9165-e816ae096028

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be90b08e-52c5-462f-9165-e816ae096028
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-be90b08e-52c5-462f-9165-e816ae096028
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
Content-Length: 46

{"accounts":9,"conversations":3,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-af0a0c11-de8e-4021-8415-5f318f4400fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af0a0c11-de8e-4021-8415-5f318f4400fb
Content-Type: application/json

--- request body ---
{"handle":"qa-e03da7f16b03","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-af0a0c11-de8e-4021-8415-5f318f4400fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7a1574e2-8cc2-4642-be75-782c14830cab"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bfa7ae44-259c-4568-819a-47b338de0fa5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfa7ae44-259c-4568-819a-47b338de0fa5
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bfa7ae44-259c-4568-819a-47b338de0fa5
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
correlation: qa-e5c47fdc-9299-418b-9e78-c646e0410ae2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5c47fdc-9299-418b-9e78-c646e0410ae2
Content-Type: application/json

--- request body ---
{"handle":"qa-e03da7f16b03","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e5c47fdc-9299-418b-9e78-c646e0410ae2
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e5c47fdc-9299-418b-9e78-c646e0410ae2"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4933bbf4-98ad-46a7-9c9d-86cb38c72f5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4933bbf4-98ad-46a7-9c9d-86cb38c72f5a
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4933bbf4-98ad-46a7-9c9d-86cb38c72f5a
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
correlation: qa-7268b353-0141-47a6-bbdf-f05bfeefd419

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7268b353-0141-47a6-bbdf-f05bfeefd419
Content-Type: application/json

--- request body ---
{"handle":"qa-3dc108df1329","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7268b353-0141-47a6-bbdf-f05bfeefd419
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7268b353-0141-47a6-bbdf-f05bfeefd419"}
```
