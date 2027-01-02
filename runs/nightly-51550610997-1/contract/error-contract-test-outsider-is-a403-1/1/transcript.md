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
| 1 | `POST /v1/accounts` | 201 | 500 | `qa-a4db1a4b-7f16-4e16-81f1-2e31947672e0` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-61ab5333-89c6-4458-91db-1e9d0a48412f` |
| 3 | `POST /v1/accounts` | 201 | 47 | `qa-866f9d73-1f6b-4bdb-abbf-dba13cc27719` |
| 4 | `POST /v1/auth/token` | 200 | 52 | `qa-fc955063-4581-41ce-a55c-954ab657c3e8` |
| 5 | `POST /v1/conversations` | 201 | 58 | `qa-83dbc5e3-011b-416b-b064-669acaac0066` |
| 6 | `POST /v1/auth/token` | 200 | 54 | `qa-15fed973-aa3c-4c73-a2ea-e5cd6bb78010` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 27 | `qa-6f91e9f3-b27a-4cd7-bef4-c68a4f8fb917` |
| 8 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-df08d6cb-0276-4adb-8153-1c040c60d6f5` |
| 9 | `POST /v1/auth/token` | 401 | 24 | `qa-a40ed8d4-e25e-46bc-94b3-c002be8d90d6` |
| 10 | `POST /v1/auth/token` | 200 | 51 | `qa-b89d7f81-239a-4c2e-b6bd-8b78df5d92a7` |
| 11 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-e7ed3cc2-7c05-4849-b9b7-edbb817df3da` |
| 12 | `POST /v1/auth/token` | 401 | 24 | `qa-024d3e63-7fb7-487a-949d-e71b38999e57` |
| 13 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-5192fac3-decf-4a00-89e2-e2b45944dc07` |
| 14 | `POST /v1/auth/token` | 401 | 34 | `qa-391e21d0-fa5e-4067-aac0-10e40c8ebf25` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a4db1a4b-7f16-4e16-81f1-2e31947672e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4db1a4b-7f16-4e16-81f1-2e31947672e0
Content-Type: application/json

--- request body ---
{"handle":"qa-d7da3da2ed8a","displayName":"QA d7da3da2ed8a","password":"****","region":"eu"}

--- response: 201 in 500 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4db1a4b-7f16-4e16-81f1-2e31947672e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-d7da3da2ed8a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e422db0b-d5dd-4577-bdf1-3a1844ef9698","handle":"qa-d7da3da2ed8a","displayName":"QA d7da3da2ed8a","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.465659330Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-61ab5333-89c6-4458-91db-1e9d0a48412f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61ab5333-89c6-4458-91db-1e9d0a48412f
Content-Type: application/json

--- request body ---
{"handle":"qa-4f0e187a605f","displayName":"QA 4f0e187a605f","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-61ab5333-89c6-4458-91db-1e9d0a48412f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Location: /v1/accounts/qa-4f0e187a605f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5d06ddd6-7ab8-4553-83f7-ec65aee242cd","handle":"qa-4f0e187a605f","displayName":"QA 4f0e187a605f","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.830701125Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-866f9d73-1f6b-4bdb-abbf-dba13cc27719

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-866f9d73-1f6b-4bdb-abbf-dba13cc27719
Content-Type: application/json

--- request body ---
{"handle":"qa-ca619aac1831","displayName":"QA ca619aac1831","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-866f9d73-1f6b-4bdb-abbf-dba13cc27719
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Location: /v1/accounts/qa-ca619aac1831
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bff4c9af-ea81-425c-b61d-fe09b83d6eaf","handle":"qa-ca619aac1831","displayName":"QA ca619aac1831","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.921939613Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-fc955063-4581-41ce-a55c-954ab657c3e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc955063-4581-41ce-a55c-954ab657c3e8
Content-Type: application/json

--- request body ---
{"handle":"qa-d7da3da2ed8a","password":"****"}

--- response: 200 in 52 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc955063-4581-41ce-a55c-954ab657c3e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e422db0b-d5dd-4577-bdf1-3a1844ef9698"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-83dbc5e3-011b-416b-b064-669acaac0066

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83dbc5e3-011b-416b-b064-669acaac0066
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4f0e187a605f","subject":"Error contract","message":"Hi"}

--- response: 201 in 58 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-83dbc5e3-011b-416b-b064-669acaac0066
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
Location: /v1/conversations/cnv_25052ac6-9409-436c-9591-e3340ed3a944
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_25052ac6-9409-436c-9591-e3340ed3a944","subject":"Error contract","status":"open","region":"eu","participants":["qa-d7da3da2ed8a","qa-4f0e187a605f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:18.094616582Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-15fed973-aa3c-4c73-a2ea-e5cd6bb78010

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15fed973-aa3c-4c73-a2ea-e5cd6bb78010
Content-Type: application/json

--- request body ---
{"handle":"qa-ca619aac1831","password":"****"}

--- response: 200 in 54 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-15fed973-aa3c-4c73-a2ea-e5cd6bb78010
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bff4c9af-ea81-425c-b61d-fe09b83d6eaf"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_25052ac6-9409-436c-9591-e3340ed3a944/messages
correlation: qa-6f91e9f3-b27a-4cd7-bef4-c68a4f8fb917

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f91e9f3-b27a-4cd7-bef4-c68a4f8fb917
Content-Type: application/json

--- response: 403 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6f91e9f3-b27a-4cd7-bef4-c68a4f8fb917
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_25052ac6-9409-436c-9591-e3340ed3a944/messages","correlationId":"qa-6f91e9f3-b27a-4cd7-bef4-c68a4f8fb917"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-df08d6cb-0276-4adb-8153-1c040c60d6f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df08d6cb-0276-4adb-8153-1c040c60d6f5
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-df08d6cb-0276-4adb-8153-1c040c60d6f5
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
correlation: qa-a40ed8d4-e25e-46bc-94b3-c002be8d90d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a40ed8d4-e25e-46bc-94b3-c002be8d90d6
Content-Type: application/json

--- request body ---
{"handle":"qa-ca619aac1831","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a40ed8d4-e25e-46bc-94b3-c002be8d90d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a40ed8d4-e25e-46bc-94b3-c002be8d90d6"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b89d7f81-239a-4c2e-b6bd-8b78df5d92a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b89d7f81-239a-4c2e-b6bd-8b78df5d92a7
Content-Type: application/json

--- request body ---
{"handle":"qa-4f0e187a605f","password":"****"}

--- response: 200 in 51 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b89d7f81-239a-4c2e-b6bd-8b78df5d92a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5d06ddd6-7ab8-4553-83f7-ec65aee242cd"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e7ed3cc2-7c05-4849-b9b7-edbb817df3da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7ed3cc2-7c05-4849-b9b7-edbb817df3da
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e7ed3cc2-7c05-4849-b9b7-edbb817df3da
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
correlation: qa-024d3e63-7fb7-487a-949d-e71b38999e57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-024d3e63-7fb7-487a-949d-e71b38999e57
Content-Type: application/json

--- request body ---
{"handle":"qa-4f0e187a605f","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-024d3e63-7fb7-487a-949d-e71b38999e57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-024d3e63-7fb7-487a-949d-e71b38999e57"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5192fac3-decf-4a00-89e2-e2b45944dc07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5192fac3-decf-4a00-89e2-e2b45944dc07
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5192fac3-decf-4a00-89e2-e2b45944dc07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-391e21d0-fa5e-4067-aac0-10e40c8ebf25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-391e21d0-fa5e-4067-aac0-10e40c8ebf25
Content-Type: application/json

--- request body ---
{"handle":"qa-d7da3da2ed8a","password":"****"}

--- response: 401 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-391e21d0-fa5e-4067-aac0-10e40c8ebf25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-391e21d0-fa5e-4067-aac0-10e40c8ebf25"}
```
