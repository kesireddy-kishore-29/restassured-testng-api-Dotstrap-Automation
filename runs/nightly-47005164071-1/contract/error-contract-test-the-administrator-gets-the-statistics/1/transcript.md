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
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-3dc7598b-13d6-4f99-8ff7-ae291d2a2bd8` |
| 2 | `POST /v1/accounts` | 201 | 6 | `qa-d37d89b8-4772-44d5-87ed-b5efd042e8d1` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-c8e443a5-65c4-4965-b827-5653869f90f0` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-008b6003-76f1-4fa8-bf1c-bc6e3caf1c62` |
| 5 | `POST /v1/auth/token` | 200 | 17 | `qa-666051ad-3e7c-4684-9fb5-96932a56954c` |
| 6 | `GET /v1/admin/stats` | 200 | 23 | `qa-5244491c-edbe-423d-81a3-a989d0df06a6` |
| 7 | `POST /v1/auth/token` | 200 | 17 | `qa-3a0b14b2-a3d3-4174-a6aa-e8552bfe5d12` |
| 8 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-d98ecec5-b408-41be-8176-a29413b75de9` |
| 9 | `POST /v1/auth/token` | 401 | 8 | `qa-992a8ca2-2d29-4f7e-9924-010dcc50f0ec` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-d06b7f6c-69ba-46e0-9abd-514eb73c31d8` |
| 11 | `POST /v1/auth/token` | 401 | 11 | `qa-29957426-0c99-43ed-a7dc-61704649924d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3dc7598b-13d6-4f99-8ff7-ae291d2a2bd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3dc7598b-13d6-4f99-8ff7-ae291d2a2bd8
Content-Type: application/json

--- request body ---
{"handle":"qa-1bbdbd8b2ace","displayName":"QA 1bbdbd8b2ace","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-3dc7598b-13d6-4f99-8ff7-ae291d2a2bd8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 7
Location: /v1/accounts/qa-1bbdbd8b2ace
X-Served-Region: eu
Content-Length: 181

{"id":"acc_95ff161e-dc4e-434d-90f9-e6d83581be20","handle":"qa-1bbdbd8b2ace","displayName":"QA 1bbdbd8b2ace","region":"eu","role":"user","createdAt":"2026-12-03T00:40:42.329978219Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d37d89b8-4772-44d5-87ed-b5efd042e8d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d37d89b8-4772-44d5-87ed-b5efd042e8d1
Content-Type: application/json

--- request body ---
{"handle":"qa-3b9d345dbe18","displayName":"QA 3b9d345dbe18","password":"****","region":"eu"}

--- response: 201 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d37d89b8-4772-44d5-87ed-b5efd042e8d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 7
Location: /v1/accounts/qa-3b9d345dbe18
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c48e2a4f-4ab6-4b3e-a6fa-f26a20a87204","handle":"qa-3b9d345dbe18","displayName":"QA 3b9d345dbe18","region":"eu","role":"user","createdAt":"2026-12-03T00:40:42.343967430Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c8e443a5-65c4-4965-b827-5653869f90f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8e443a5-65c4-4965-b827-5653869f90f0
Content-Type: application/json

--- request body ---
{"handle":"qa-1bbdbd8b2ace","password":"****"}

--- response: 200 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8e443a5-65c4-4965-b827-5653869f90f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_95ff161e-dc4e-434d-90f9-e6d83581be20"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-008b6003-76f1-4fa8-bf1c-bc6e3caf1c62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-008b6003-76f1-4fa8-bf1c-bc6e3caf1c62
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3b9d345dbe18","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-008b6003-76f1-4fa8-bf1c-bc6e3caf1c62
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
Location: /v1/conversations/cnv_19123341-5304-462c-87fa-245dad5537a6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_19123341-5304-462c-87fa-245dad5537a6","subject":"Error contract","status":"open","region":"eu","participants":["qa-1bbdbd8b2ace","qa-3b9d345dbe18"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:42.407613078Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-666051ad-3e7c-4684-9fb5-96932a56954c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-666051ad-3e7c-4684-9fb5-96932a56954c
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-666051ad-3e7c-4684-9fb5-96932a56954c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d1bbd5fb-776e-4196-9124-5661b04f54bd"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-5244491c-edbe-423d-81a3-a989d0df06a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5244491c-edbe-423d-81a3-a989d0df06a6
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-5244491c-edbe-423d-81a3-a989d0df06a6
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

{"accounts":9,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-3a0b14b2-a3d3-4174-a6aa-e8552bfe5d12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a0b14b2-a3d3-4174-a6aa-e8552bfe5d12
Content-Type: application/json

--- request body ---
{"handle":"qa-3b9d345dbe18","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a0b14b2-a3d3-4174-a6aa-e8552bfe5d12
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c48e2a4f-4ab6-4b3e-a6fa-f26a20a87204"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d98ecec5-b408-41be-8176-a29413b75de9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d98ecec5-b408-41be-8176-a29413b75de9
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d98ecec5-b408-41be-8176-a29413b75de9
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
correlation: qa-992a8ca2-2d29-4f7e-9924-010dcc50f0ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-992a8ca2-2d29-4f7e-9924-010dcc50f0ec
Content-Type: application/json

--- request body ---
{"handle":"qa-3b9d345dbe18","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-992a8ca2-2d29-4f7e-9924-010dcc50f0ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-992a8ca2-2d29-4f7e-9924-010dcc50f0ec"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d06b7f6c-69ba-46e0-9abd-514eb73c31d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d06b7f6c-69ba-46e0-9abd-514eb73c31d8
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d06b7f6c-69ba-46e0-9abd-514eb73c31d8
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
correlation: qa-29957426-0c99-43ed-a7dc-61704649924d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29957426-0c99-43ed-a7dc-61704649924d
Content-Type: application/json

--- request body ---
{"handle":"qa-1bbdbd8b2ace","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-29957426-0c99-43ed-a7dc-61704649924d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-29957426-0c99-43ed-a7dc-61704649924d"}
```
