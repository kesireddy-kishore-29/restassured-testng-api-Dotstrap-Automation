# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-a72876b8-63c9-4fe4-b06c-37349058623e` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-e9f19261-ddf7-4247-8a9b-360f902adf23` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-8514f3ee-a05f-4ae3-887a-9502b6947454` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-795e49ec-88f2-4aa2-bee3-486c8d8a7e94` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 30 | `qa-d7db501d-d053-4d0a-b5bf-da3c5196fdfa` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-3e36d972-0d41-4c02-9ddb-4985f547d62b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-65c5a045-3c43-428a-a51d-dc3cfca8b3f6` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-0479778d-5dc6-45e4-826e-4bda2f9394de` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-af3138d0-0e14-4baa-979a-87759bbd33bb` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-3733d96f-68be-484c-91b3-427641f1dd09` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a72876b8-63c9-4fe4-b06c-37349058623e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a72876b8-63c9-4fe4-b06c-37349058623e
Content-Type: application/json

--- request body ---
{"handle":"qa-b5fb91dff2ae","displayName":"QA b5fb91dff2ae","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-a72876b8-63c9-4fe4-b06c-37349058623e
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
Location: /v1/accounts/qa-b5fb91dff2ae
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bbb4b0f7-a9cb-4862-9f8e-c565ff3820fe","handle":"qa-b5fb91dff2ae","displayName":"QA b5fb91dff2ae","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.512451028Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e9f19261-ddf7-4247-8a9b-360f902adf23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9f19261-ddf7-4247-8a9b-360f902adf23
Content-Type: application/json

--- request body ---
{"handle":"qa-3f83ca65ef9e","displayName":"QA 3f83ca65ef9e","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9f19261-ddf7-4247-8a9b-360f902adf23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 8
Location: /v1/accounts/qa-3f83ca65ef9e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bb3feb6f-6bd2-44e1-8196-d7643718b180","handle":"qa-3f83ca65ef9e","displayName":"QA 3f83ca65ef9e","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.562632660Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8514f3ee-a05f-4ae3-887a-9502b6947454

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8514f3ee-a05f-4ae3-887a-9502b6947454
Content-Type: application/json

--- request body ---
{"handle":"qa-b5fb91dff2ae","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-8514f3ee-a05f-4ae3-887a-9502b6947454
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bbb4b0f7-a9cb-4862-9f8e-c565ff3820fe"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-795e49ec-88f2-4aa2-bee3-486c8d8a7e94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-795e49ec-88f2-4aa2-bee3-486c8d8a7e94
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3f83ca65ef9e","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-795e49ec-88f2-4aa2-bee3-486c8d8a7e94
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
Location: /v1/conversations/cnv_0b043842-c916-42c9-9b34-59ec1f2d82fa
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0b043842-c916-42c9-9b34-59ec1f2d82fa","subject":"Error contract","status":"open","region":"eu","participants":["qa-b5fb91dff2ae","qa-3f83ca65ef9e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:13.667804555Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-b5fb91dff2ae
correlation: qa-d7db501d-d053-4d0a-b5bf-da3c5196fdfa

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 3b435334-72b1-4fbb-a5cb-938f9e16f6d4
X-Correlation-Id: qa-d7db501d-d053-4d0a-b5bf-da3c5196fdfa
Content-Type: application/json

--- response: 503 in 30 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7db501d-d053-4d0a-b5bf-da3c5196fdfa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-b5fb91dff2ae","correlationId":"qa-d7db501d-d053-4d0a-b5bf-da3c5196fdfa"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3e36d972-0d41-4c02-9ddb-4985f547d62b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e36d972-0d41-4c02-9ddb-4985f547d62b
Content-Type: application/json

--- request body ---
{"handle":"qa-3f83ca65ef9e","password":"****"}

--- response: 200 in 38 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e36d972-0d41-4c02-9ddb-4985f547d62b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bb3feb6f-6bd2-44e1-8196-d7643718b180"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-65c5a045-3c43-428a-a51d-dc3cfca8b3f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65c5a045-3c43-428a-a51d-dc3cfca8b3f6
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-65c5a045-3c43-428a-a51d-dc3cfca8b3f6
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
correlation: qa-0479778d-5dc6-45e4-826e-4bda2f9394de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0479778d-5dc6-45e4-826e-4bda2f9394de
Content-Type: application/json

--- request body ---
{"handle":"qa-3f83ca65ef9e","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0479778d-5dc6-45e4-826e-4bda2f9394de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0479778d-5dc6-45e4-826e-4bda2f9394de"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-af3138d0-0e14-4baa-979a-87759bbd33bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af3138d0-0e14-4baa-979a-87759bbd33bb
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-af3138d0-0e14-4baa-979a-87759bbd33bb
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
correlation: qa-3733d96f-68be-484c-91b3-427641f1dd09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3733d96f-68be-484c-91b3-427641f1dd09
Content-Type: application/json

--- request body ---
{"handle":"qa-b5fb91dff2ae","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3733d96f-68be-484c-91b3-427641f1dd09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3733d96f-68be-484c-91b3-427641f1dd09"}
```
