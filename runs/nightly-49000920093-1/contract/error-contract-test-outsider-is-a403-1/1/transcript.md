# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-e0262f90-5322-4555-97de-7520d43297c5` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-79270cfc-e2e8-46fd-8a40-4ed7b4b0d7da` |
| 3 | `POST /v1/accounts` | 201 | 15 | `qa-c0b12959-e9ec-4fbc-87b0-1f440405a854` |
| 4 | `POST /v1/auth/token` | 200 | 18 | `qa-bf92db0c-0875-426c-bf09-c6f61317d839` |
| 5 | `POST /v1/conversations` | 201 | 8 | `qa-4a04035a-4445-400a-a9a1-72f86742efca` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-e4f1df46-33e8-4a68-8563-19151d19ffb5` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 7 | `qa-ba162af6-73af-40c2-82cb-329dd8c751ba` |
| 8 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-b9303674-aa74-444b-883c-3d623726dd34` |
| 9 | `POST /v1/auth/token` | 401 | 14 | `qa-663ef3f1-e19f-444d-b389-32a9cc1861e8` |
| 10 | `POST /v1/auth/token` | 200 | 25 | `qa-fee76d62-b742-4df2-b030-e42784e0ea54` |
| 11 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-8783d157-1eab-4c93-967a-c7732a202e59` |
| 12 | `POST /v1/auth/token` | 401 | 5 | `qa-6db117d8-a172-44fd-b279-18383685c2c7` |
| 13 | `DELETE /v1/accounts/me` | 204 | 44 | `qa-40244428-6fc3-404b-aee7-34a0dc3ed825` |
| 14 | `POST /v1/auth/token` | 401 | 17 | `qa-53590fb5-ffa6-47cf-98f0-5d6d357e7829` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e0262f90-5322-4555-97de-7520d43297c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0262f90-5322-4555-97de-7520d43297c5
Content-Type: application/json

--- request body ---
{"handle":"qa-2654f8ab77ec","displayName":"QA 2654f8ab77ec","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0262f90-5322-4555-97de-7520d43297c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 9
Location: /v1/accounts/qa-2654f8ab77ec
X-Served-Region: eu
Content-Length: 181

{"id":"acc_faf2837e-26b6-4b9b-a478-701d7da859c6","handle":"qa-2654f8ab77ec","displayName":"QA 2654f8ab77ec","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.696855058Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-79270cfc-e2e8-46fd-8a40-4ed7b4b0d7da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79270cfc-e2e8-46fd-8a40-4ed7b4b0d7da
Content-Type: application/json

--- request body ---
{"handle":"qa-e87d0d2c85ef","displayName":"QA e87d0d2c85ef","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-79270cfc-e2e8-46fd-8a40-4ed7b4b0d7da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Location: /v1/accounts/qa-e87d0d2c85ef
X-Served-Region: eu
Content-Length: 181

{"id":"acc_220e22be-c552-4c52-a525-c8647b08274c","handle":"qa-e87d0d2c85ef","displayName":"QA e87d0d2c85ef","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.751109641Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-c0b12959-e9ec-4fbc-87b0-1f440405a854

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0b12959-e9ec-4fbc-87b0-1f440405a854
Content-Type: application/json

--- request body ---
{"handle":"qa-8bc9607903b2","displayName":"QA 8bc9607903b2","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0b12959-e9ec-4fbc-87b0-1f440405a854
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 9
Location: /v1/accounts/qa-8bc9607903b2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_01438b80-5e9b-44ef-b5af-5f6714cefa5d","handle":"qa-8bc9607903b2","displayName":"QA 8bc9607903b2","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.793068768Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-bf92db0c-0875-426c-bf09-c6f61317d839

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf92db0c-0875-426c-bf09-c6f61317d839
Content-Type: application/json

--- request body ---
{"handle":"qa-2654f8ab77ec","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf92db0c-0875-426c-bf09-c6f61317d839
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_faf2837e-26b6-4b9b-a478-701d7da859c6"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-4a04035a-4445-400a-a9a1-72f86742efca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a04035a-4445-400a-a9a1-72f86742efca
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e87d0d2c85ef","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a04035a-4445-400a-a9a1-72f86742efca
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
Location: /v1/conversations/cnv_c31bc544-6e94-436d-a596-668b4baea89a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c31bc544-6e94-436d-a596-668b4baea89a","subject":"Error contract","status":"open","region":"eu","participants":["qa-2654f8ab77ec","qa-e87d0d2c85ef"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.842134607Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e4f1df46-33e8-4a68-8563-19151d19ffb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4f1df46-33e8-4a68-8563-19151d19ffb5
Content-Type: application/json

--- request body ---
{"handle":"qa-8bc9607903b2","password":"****"}

--- response: 200 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4f1df46-33e8-4a68-8563-19151d19ffb5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_01438b80-5e9b-44ef-b5af-5f6714cefa5d"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_c31bc544-6e94-436d-a596-668b4baea89a/messages
correlation: qa-ba162af6-73af-40c2-82cb-329dd8c751ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba162af6-73af-40c2-82cb-329dd8c751ba
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba162af6-73af-40c2-82cb-329dd8c751ba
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c31bc544-6e94-436d-a596-668b4baea89a/messages","correlationId":"qa-ba162af6-73af-40c2-82cb-329dd8c751ba"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b9303674-aa74-444b-883c-3d623726dd34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9303674-aa74-444b-883c-3d623726dd34
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b9303674-aa74-444b-883c-3d623726dd34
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
correlation: qa-663ef3f1-e19f-444d-b389-32a9cc1861e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-663ef3f1-e19f-444d-b389-32a9cc1861e8
Content-Type: application/json

--- request body ---
{"handle":"qa-8bc9607903b2","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-663ef3f1-e19f-444d-b389-32a9cc1861e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-663ef3f1-e19f-444d-b389-32a9cc1861e8"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-fee76d62-b742-4df2-b030-e42784e0ea54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fee76d62-b742-4df2-b030-e42784e0ea54
Content-Type: application/json

--- request body ---
{"handle":"qa-e87d0d2c85ef","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-fee76d62-b742-4df2-b030-e42784e0ea54
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_220e22be-c552-4c52-a525-c8647b08274c"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8783d157-1eab-4c93-967a-c7732a202e59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8783d157-1eab-4c93-967a-c7732a202e59
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8783d157-1eab-4c93-967a-c7732a202e59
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
correlation: qa-6db117d8-a172-44fd-b279-18383685c2c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6db117d8-a172-44fd-b279-18383685c2c7
Content-Type: application/json

--- request body ---
{"handle":"qa-e87d0d2c85ef","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6db117d8-a172-44fd-b279-18383685c2c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6db117d8-a172-44fd-b279-18383685c2c7"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-40244428-6fc3-404b-aee7-34a0dc3ed825

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40244428-6fc3-404b-aee7-34a0dc3ed825
Content-Type: application/json

--- response: 204 in 44 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-40244428-6fc3-404b-aee7-34a0dc3ed825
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
correlation: qa-53590fb5-ffa6-47cf-98f0-5d6d357e7829

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53590fb5-ffa6-47cf-98f0-5d6d357e7829
Content-Type: application/json

--- request body ---
{"handle":"qa-2654f8ab77ec","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53590fb5-ffa6-47cf-98f0-5d6d357e7829
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-53590fb5-ffa6-47cf-98f0-5d6d357e7829"}
```
