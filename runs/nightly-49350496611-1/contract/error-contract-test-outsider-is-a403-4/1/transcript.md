# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[4]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-51497e52-a429-40c2-a930-db3bd467035c` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-276b61ad-e8fa-4369-b0dd-1f985e928b47` |
| 3 | `POST /v1/accounts` | 201 | 27 | `qa-0cb2d50e-038a-4617-8af0-6fb92f79863b` |
| 4 | `POST /v1/auth/token` | 200 | 25 | `qa-ce9b9251-63f4-43af-b5b3-1e85f9cef22b` |
| 5 | `POST /v1/conversations` | 201 | 28 | `qa-1cf80e38-a85c-4142-ad6a-daf469a09156` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-6cc97471-fc98-4eec-ae2a-bcba504714b7` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 12 | `qa-35757ceb-50a6-42ca-b6f6-7d9fbc2a2df7` |
| 8 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-b43ac02b-da90-428a-9401-c4943574605f` |
| 9 | `POST /v1/auth/token` | 401 | 17 | `qa-e3eead9e-1101-4309-820a-01352ad510f4` |
| 10 | `POST /v1/auth/token` | 200 | 7 | `qa-8e721760-b751-46e8-a381-1f6290873cd7` |
| 11 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-3c493cf1-2e78-49bc-86e8-d904ce2e7af9` |
| 12 | `POST /v1/auth/token` | 401 | 21 | `qa-362bc141-773d-49ea-95e9-a6a14374b29a` |
| 13 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-2cbfdae2-3246-4955-9408-ed6c608bafe9` |
| 14 | `POST /v1/auth/token` | 401 | 15 | `qa-f1fc71ee-b93a-4725-aa22-3dc24bc62e81` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-51497e52-a429-40c2-a930-db3bd467035c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51497e52-a429-40c2-a930-db3bd467035c
Content-Type: application/json

--- request body ---
{"handle":"qa-d5fd011a42d6","displayName":"QA d5fd011a42d6","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-51497e52-a429-40c2-a930-db3bd467035c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 9
Location: /v1/accounts/qa-d5fd011a42d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0c930396-4e86-4226-a402-452559b23dbe","handle":"qa-d5fd011a42d6","displayName":"QA d5fd011a42d6","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.958760244Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-276b61ad-e8fa-4369-b0dd-1f985e928b47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-276b61ad-e8fa-4369-b0dd-1f985e928b47
Content-Type: application/json

--- request body ---
{"handle":"qa-eb3f87ccb260","displayName":"QA eb3f87ccb260","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-276b61ad-e8fa-4369-b0dd-1f985e928b47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 9
Location: /v1/accounts/qa-eb3f87ccb260
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4430fe3c-0483-4bbd-bddd-fa1f9f050834","handle":"qa-eb3f87ccb260","displayName":"QA eb3f87ccb260","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.983613760Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-0cb2d50e-038a-4617-8af0-6fb92f79863b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cb2d50e-038a-4617-8af0-6fb92f79863b
Content-Type: application/json

--- request body ---
{"handle":"qa-3118779ba368","displayName":"QA 3118779ba368","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0cb2d50e-038a-4617-8af0-6fb92f79863b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 9
Location: /v1/accounts/qa-3118779ba368
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ce0de452-3787-4acb-b47f-7ea81d231df6","handle":"qa-3118779ba368","displayName":"QA 3118779ba368","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.026049876Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-ce9b9251-63f4-43af-b5b3-1e85f9cef22b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce9b9251-63f4-43af-b5b3-1e85f9cef22b
Content-Type: application/json

--- request body ---
{"handle":"qa-d5fd011a42d6","password":"****"}

--- response: 200 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce9b9251-63f4-43af-b5b3-1e85f9cef22b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0c930396-4e86-4226-a402-452559b23dbe"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-1cf80e38-a85c-4142-ad6a-daf469a09156

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cf80e38-a85c-4142-ad6a-daf469a09156
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-eb3f87ccb260","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1cf80e38-a85c-4142-ad6a-daf469a09156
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
Location: /v1/conversations/cnv_f623d512-5a62-47c8-8639-db7925d928b8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f623d512-5a62-47c8-8639-db7925d928b8","subject":"Error contract","status":"open","region":"eu","participants":["qa-d5fd011a42d6","qa-eb3f87ccb260"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.150377522Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6cc97471-fc98-4eec-ae2a-bcba504714b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cc97471-fc98-4eec-ae2a-bcba504714b7
Content-Type: application/json

--- request body ---
{"handle":"qa-3118779ba368","password":"****"}

--- response: 200 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cc97471-fc98-4eec-ae2a-bcba504714b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ce0de452-3787-4acb-b47f-7ea81d231df6"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_f623d512-5a62-47c8-8639-db7925d928b8/close
correlation: qa-35757ceb-50a6-42ca-b6f6-7d9fbc2a2df7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35757ceb-50a6-42ca-b6f6-7d9fbc2a2df7
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-35757ceb-50a6-42ca-b6f6-7d9fbc2a2df7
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
Content-Length: 291

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f623d512-5a62-47c8-8639-db7925d928b8/close","correlationId":"qa-35757ceb-50a6-42ca-b6f6-7d9fbc2a2df7"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b43ac02b-da90-428a-9401-c4943574605f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b43ac02b-da90-428a-9401-c4943574605f
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b43ac02b-da90-428a-9401-c4943574605f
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-e3eead9e-1101-4309-820a-01352ad510f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3eead9e-1101-4309-820a-01352ad510f4
Content-Type: application/json

--- request body ---
{"handle":"qa-3118779ba368","password":"****"}

--- response: 401 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e3eead9e-1101-4309-820a-01352ad510f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e3eead9e-1101-4309-820a-01352ad510f4"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-8e721760-b751-46e8-a381-1f6290873cd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e721760-b751-46e8-a381-1f6290873cd7
Content-Type: application/json

--- request body ---
{"handle":"qa-eb3f87ccb260","password":"****"}

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e721760-b751-46e8-a381-1f6290873cd7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4430fe3c-0483-4bbd-bddd-fa1f9f050834"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3c493cf1-2e78-49bc-86e8-d904ce2e7af9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c493cf1-2e78-49bc-86e8-d904ce2e7af9
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3c493cf1-2e78-49bc-86e8-d904ce2e7af9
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-362bc141-773d-49ea-95e9-a6a14374b29a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-362bc141-773d-49ea-95e9-a6a14374b29a
Content-Type: application/json

--- request body ---
{"handle":"qa-eb3f87ccb260","password":"****"}

--- response: 401 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-362bc141-773d-49ea-95e9-a6a14374b29a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-362bc141-773d-49ea-95e9-a6a14374b29a"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2cbfdae2-3246-4955-9408-ed6c608bafe9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cbfdae2-3246-4955-9408-ed6c608bafe9
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2cbfdae2-3246-4955-9408-ed6c608bafe9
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-f1fc71ee-b93a-4725-aa22-3dc24bc62e81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1fc71ee-b93a-4725-aa22-3dc24bc62e81
Content-Type: application/json

--- request body ---
{"handle":"qa-d5fd011a42d6","password":"****"}

--- response: 401 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1fc71ee-b93a-4725-aa22-3dc24bc62e81
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f1fc71ee-b93a-4725-aa22-3dc24bc62e81"}
```
