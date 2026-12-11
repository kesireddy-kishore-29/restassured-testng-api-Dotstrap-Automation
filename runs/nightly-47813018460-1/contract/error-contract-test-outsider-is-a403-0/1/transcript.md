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
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-329d3f24-8a6a-4916-b26b-d467bb7db6e1` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-2bfc306d-24fc-415f-b7a2-809176815c91` |
| 3 | `POST /v1/accounts` | 201 | 82 | `qa-ea59469e-aff6-45a4-aaec-115f47975491` |
| 4 | `POST /v1/auth/token` | 200 | 31 | `qa-909b20e5-b5c0-48b7-8140-3260af58ac86` |
| 5 | `POST /v1/conversations` | 201 | 17 | `qa-44b03b88-b28b-4eed-809e-03be9ccce14b` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-31e41d01-398c-4ec7-9d82-cab1361626b6` |
| 7 | `GET /v1/conversations/{id}` | 403 | 12 | `qa-9d3e1fcc-18a3-477e-9a71-f63dc4132b10` |
| 8 | `DELETE /v1/accounts/me` | 204 | 57 | `qa-1a335c26-2129-4b32-b9c1-df9666bd443a` |
| 9 | `POST /v1/auth/token` | 401 | 21 | `qa-bbc34848-e3a5-48c1-bf65-61269ddb9fb1` |
| 10 | `POST /v1/auth/token` | 200 | 83 | `qa-b97eb0bf-25c8-48ef-9866-349c61e51418` |
| 11 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-2c12ab8c-6c87-4701-b6ea-e45928ea0711` |
| 12 | `POST /v1/auth/token` | 401 | 41 | `qa-23c45104-49b5-4411-afa2-4f9b0a5ff607` |
| 13 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-3bbca60d-d6b8-427c-9bee-cc3cd3c25a11` |
| 14 | `POST /v1/auth/token` | 401 | 27 | `qa-a7dfa1a0-b599-42fb-8237-858660a509d3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-329d3f24-8a6a-4916-b26b-d467bb7db6e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-329d3f24-8a6a-4916-b26b-d467bb7db6e1
Content-Type: application/json

--- request body ---
{"handle":"qa-1e80f684b063","displayName":"QA 1e80f684b063","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-329d3f24-8a6a-4916-b26b-d467bb7db6e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 9
Location: /v1/accounts/qa-1e80f684b063
X-Served-Region: eu
Content-Length: 181

{"id":"acc_06fbbf22-8b28-4364-ab29-59a6c8b00949","handle":"qa-1e80f684b063","displayName":"QA 1e80f684b063","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.507564954Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2bfc306d-24fc-415f-b7a2-809176815c91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bfc306d-24fc-415f-b7a2-809176815c91
Content-Type: application/json

--- request body ---
{"handle":"qa-7f506ed226ca","displayName":"QA 7f506ed226ca","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bfc306d-24fc-415f-b7a2-809176815c91
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Location: /v1/accounts/qa-7f506ed226ca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_649aa9ed-a09e-436f-a417-a337516123e4","handle":"qa-7f506ed226ca","displayName":"QA 7f506ed226ca","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.566993207Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-ea59469e-aff6-45a4-aaec-115f47975491

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea59469e-aff6-45a4-aaec-115f47975491
Content-Type: application/json

--- request body ---
{"handle":"qa-4920b89fb323","displayName":"QA 4920b89fb323","password":"****","region":"eu"}

--- response: 201 in 82 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea59469e-aff6-45a4-aaec-115f47975491
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Location: /v1/accounts/qa-4920b89fb323
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0ef054f9-8a57-41b0-9fbe-de72b4d527e6","handle":"qa-4920b89fb323","displayName":"QA 4920b89fb323","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.659019945Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-909b20e5-b5c0-48b7-8140-3260af58ac86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-909b20e5-b5c0-48b7-8140-3260af58ac86
Content-Type: application/json

--- request body ---
{"handle":"qa-1e80f684b063","password":"****"}

--- response: 200 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-909b20e5-b5c0-48b7-8140-3260af58ac86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06fbbf22-8b28-4364-ab29-59a6c8b00949"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-44b03b88-b28b-4eed-809e-03be9ccce14b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44b03b88-b28b-4eed-809e-03be9ccce14b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7f506ed226ca","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-44b03b88-b28b-4eed-809e-03be9ccce14b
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
Location: /v1/conversations/cnv_e1593db5-a41d-464d-aaa7-0c457f219df0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e1593db5-a41d-464d-aaa7-0c457f219df0","subject":"Error contract","status":"open","region":"eu","participants":["qa-1e80f684b063","qa-7f506ed226ca"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:49.763733942Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-31e41d01-398c-4ec7-9d82-cab1361626b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31e41d01-398c-4ec7-9d82-cab1361626b6
Content-Type: application/json

--- request body ---
{"handle":"qa-4920b89fb323","password":"****"}

--- response: 200 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-31e41d01-398c-4ec7-9d82-cab1361626b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0ef054f9-8a57-41b0-9fbe-de72b4d527e6"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_e1593db5-a41d-464d-aaa7-0c457f219df0
correlation: qa-9d3e1fcc-18a3-477e-9a71-f63dc4132b10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d3e1fcc-18a3-477e-9a71-f63dc4132b10
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d3e1fcc-18a3-477e-9a71-f63dc4132b10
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_e1593db5-a41d-464d-aaa7-0c457f219df0","correlationId":"qa-9d3e1fcc-18a3-477e-9a71-f63dc4132b10"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1a335c26-2129-4b32-b9c1-df9666bd443a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a335c26-2129-4b32-b9c1-df9666bd443a
Content-Type: application/json

--- response: 204 in 57 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1a335c26-2129-4b32-b9c1-df9666bd443a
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
correlation: qa-bbc34848-e3a5-48c1-bf65-61269ddb9fb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbc34848-e3a5-48c1-bf65-61269ddb9fb1
Content-Type: application/json

--- request body ---
{"handle":"qa-4920b89fb323","password":"****"}

--- response: 401 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bbc34848-e3a5-48c1-bf65-61269ddb9fb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bbc34848-e3a5-48c1-bf65-61269ddb9fb1"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b97eb0bf-25c8-48ef-9866-349c61e51418

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b97eb0bf-25c8-48ef-9866-349c61e51418
Content-Type: application/json

--- request body ---
{"handle":"qa-7f506ed226ca","password":"****"}

--- response: 200 in 83 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-b97eb0bf-25c8-48ef-9866-349c61e51418
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_649aa9ed-a09e-436f-a417-a337516123e4"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2c12ab8c-6c87-4701-b6ea-e45928ea0711

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c12ab8c-6c87-4701-b6ea-e45928ea0711
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2c12ab8c-6c87-4701-b6ea-e45928ea0711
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
correlation: qa-23c45104-49b5-4411-afa2-4f9b0a5ff607

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23c45104-49b5-4411-afa2-4f9b0a5ff607
Content-Type: application/json

--- request body ---
{"handle":"qa-7f506ed226ca","password":"****"}

--- response: 401 in 41 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23c45104-49b5-4411-afa2-4f9b0a5ff607
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-23c45104-49b5-4411-afa2-4f9b0a5ff607"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3bbca60d-d6b8-427c-9bee-cc3cd3c25a11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bbca60d-d6b8-427c-9bee-cc3cd3c25a11
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3bbca60d-d6b8-427c-9bee-cc3cd3c25a11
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
correlation: qa-a7dfa1a0-b599-42fb-8237-858660a509d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7dfa1a0-b599-42fb-8237-858660a509d3
Content-Type: application/json

--- request body ---
{"handle":"qa-1e80f684b063","password":"****"}

--- response: 401 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a7dfa1a0-b599-42fb-8237-858660a509d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a7dfa1a0-b599-42fb-8237-858660a509d3"}
```
