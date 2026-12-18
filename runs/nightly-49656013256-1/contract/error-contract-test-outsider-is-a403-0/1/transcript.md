# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[0]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-720c9315-4fba-4873-abd9-7ea2aa85f390` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-8ea69000-8020-489e-9df1-6750ad849a3a` |
| 3 | `POST /v1/accounts` | 201 | 38 | `qa-84b129d7-af96-4cb1-907f-a1021c2df64b` |
| 4 | `POST /v1/auth/token` | 200 | 41 | `qa-f1cc220d-6968-447d-bb64-b9cbcc02852f` |
| 5 | `POST /v1/conversations` | 201 | 39 | `qa-c9373bdc-252e-49f2-8149-bec05257c188` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-e5fa8c9e-dead-4401-bcba-f4c740dbc964` |
| 7 | `GET /v1/conversations/{id}` | 403 | 6 | `qa-14be55c0-91a1-4892-82f8-958da1ec9ac8` |
| 8 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-cb48435a-86db-4736-9a27-db9502b80446` |
| 9 | `POST /v1/auth/token` | 401 | 26 | `qa-2bc51467-440f-4ca7-bcb5-61984ac7e2d8` |
| 10 | `POST /v1/auth/token` | 200 | 29 | `qa-07e4a20d-b4fb-43d1-b9cf-18fa614d0e28` |
| 11 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-bc4d8b6a-98e7-4dce-b7e3-b1e703ace295` |
| 12 | `POST /v1/auth/token` | 401 | 8 | `qa-db554849-127d-4032-8d12-3a7bcb561eaa` |
| 13 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-78dac113-2e5a-43f7-b7a7-9979c855eeaa` |
| 14 | `POST /v1/auth/token` | 401 | 30 | `qa-f8d07be6-e95a-453a-9cd1-eea06b307d67` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-720c9315-4fba-4873-abd9-7ea2aa85f390

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-720c9315-4fba-4873-abd9-7ea2aa85f390
Content-Type: application/json

--- request body ---
{"handle":"qa-e3e8c7322797","displayName":"QA e3e8c7322797","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-720c9315-4fba-4873-abd9-7ea2aa85f390
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Location: /v1/accounts/qa-e3e8c7322797
X-Served-Region: eu
Content-Length: 181

{"id":"acc_68392a48-4c18-48f1-960a-93458ef701a5","handle":"qa-e3e8c7322797","displayName":"QA e3e8c7322797","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.844246453Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8ea69000-8020-489e-9df1-6750ad849a3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ea69000-8020-489e-9df1-6750ad849a3a
Content-Type: application/json

--- request body ---
{"handle":"qa-7bb4cfbcad86","displayName":"QA 7bb4cfbcad86","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ea69000-8020-489e-9df1-6750ad849a3a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Location: /v1/accounts/qa-7bb4cfbcad86
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d10228e9-fb06-4e33-b284-3474b43c132f","handle":"qa-7bb4cfbcad86","displayName":"QA 7bb4cfbcad86","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.894621858Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-84b129d7-af96-4cb1-907f-a1021c2df64b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84b129d7-af96-4cb1-907f-a1021c2df64b
Content-Type: application/json

--- request body ---
{"handle":"qa-6831824e2122","displayName":"QA 6831824e2122","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-84b129d7-af96-4cb1-907f-a1021c2df64b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 9
Location: /v1/accounts/qa-6831824e2122
X-Served-Region: eu
Content-Length: 181

{"id":"acc_969cd54c-701a-4227-b9a4-2d4d14b7b640","handle":"qa-6831824e2122","displayName":"QA 6831824e2122","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.955022412Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-f1cc220d-6968-447d-bb64-b9cbcc02852f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1cc220d-6968-447d-bb64-b9cbcc02852f
Content-Type: application/json

--- request body ---
{"handle":"qa-e3e8c7322797","password":"****"}

--- response: 200 in 41 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1cc220d-6968-447d-bb64-b9cbcc02852f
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_68392a48-4c18-48f1-960a-93458ef701a5"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c9373bdc-252e-49f2-8149-bec05257c188

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9373bdc-252e-49f2-8149-bec05257c188
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7bb4cfbcad86","subject":"Error contract","message":"Hi"}

--- response: 201 in 39 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9373bdc-252e-49f2-8149-bec05257c188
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
Location: /v1/conversations/cnv_be73d6cd-4e6a-4933-87b6-d6efc878af59
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_be73d6cd-4e6a-4933-87b6-d6efc878af59","subject":"Error contract","status":"open","region":"eu","participants":["qa-e3e8c7322797","qa-7bb4cfbcad86"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:30.071517037Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e5fa8c9e-dead-4401-bcba-f4c740dbc964

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5fa8c9e-dead-4401-bcba-f4c740dbc964
Content-Type: application/json

--- request body ---
{"handle":"qa-6831824e2122","password":"****"}

--- response: 200 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5fa8c9e-dead-4401-bcba-f4c740dbc964
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_969cd54c-701a-4227-b9a4-2d4d14b7b640"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_be73d6cd-4e6a-4933-87b6-d6efc878af59
correlation: qa-14be55c0-91a1-4892-82f8-958da1ec9ac8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14be55c0-91a1-4892-82f8-958da1ec9ac8
Content-Type: application/json

--- response: 403 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14be55c0-91a1-4892-82f8-958da1ec9ac8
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_be73d6cd-4e6a-4933-87b6-d6efc878af59","correlationId":"qa-14be55c0-91a1-4892-82f8-958da1ec9ac8"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cb48435a-86db-4736-9a27-db9502b80446

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb48435a-86db-4736-9a27-db9502b80446
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cb48435a-86db-4736-9a27-db9502b80446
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
correlation: qa-2bc51467-440f-4ca7-bcb5-61984ac7e2d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bc51467-440f-4ca7-bcb5-61984ac7e2d8
Content-Type: application/json

--- request body ---
{"handle":"qa-6831824e2122","password":"****"}

--- response: 401 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2bc51467-440f-4ca7-bcb5-61984ac7e2d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2bc51467-440f-4ca7-bcb5-61984ac7e2d8"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-07e4a20d-b4fb-43d1-b9cf-18fa614d0e28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07e4a20d-b4fb-43d1-b9cf-18fa614d0e28
Content-Type: application/json

--- request body ---
{"handle":"qa-7bb4cfbcad86","password":"****"}

--- response: 200 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-07e4a20d-b4fb-43d1-b9cf-18fa614d0e28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d10228e9-fb06-4e33-b284-3474b43c132f"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bc4d8b6a-98e7-4dce-b7e3-b1e703ace295

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc4d8b6a-98e7-4dce-b7e3-b1e703ace295
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bc4d8b6a-98e7-4dce-b7e3-b1e703ace295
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
correlation: qa-db554849-127d-4032-8d12-3a7bcb561eaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db554849-127d-4032-8d12-3a7bcb561eaa
Content-Type: application/json

--- request body ---
{"handle":"qa-7bb4cfbcad86","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db554849-127d-4032-8d12-3a7bcb561eaa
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-db554849-127d-4032-8d12-3a7bcb561eaa"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-78dac113-2e5a-43f7-b7a7-9979c855eeaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78dac113-2e5a-43f7-b7a7-9979c855eeaa
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-78dac113-2e5a-43f7-b7a7-9979c855eeaa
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
correlation: qa-f8d07be6-e95a-453a-9cd1-eea06b307d67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8d07be6-e95a-453a-9cd1-eea06b307d67
Content-Type: application/json

--- request body ---
{"handle":"qa-e3e8c7322797","password":"****"}

--- response: 401 in 30 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f8d07be6-e95a-453a-9cd1-eea06b307d67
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f8d07be6-e95a-453a-9cd1-eea06b307d67"}
```
