# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 45 | `qa-2d86132f-f1a1-4f1f-ad2b-245f16c61dff` |
| 2 | `POST /v1/accounts` | 201 | 78 | `qa-dc9c5833-0632-43d1-9026-7bc8391f74a2` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-30302143-945f-4810-acd5-4627611a601c` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-326b74fc-93cd-4172-bf8e-ca711211d69a` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 5 | `qa-fed9e885-22af-4afe-8b0a-9f0346906e5f` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-531e5a8b-747f-494c-ac7c-648af66a4d4a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-039efb48-43a5-4a78-b3d3-a490331a9fe4` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-f2019a95-27fa-452d-b35e-2e623dca93cd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-0b738931-1603-4d8e-950d-104f449a1fdb` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-6a059b60-5504-45e1-a503-6443a3d27416` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2d86132f-f1a1-4f1f-ad2b-245f16c61dff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d86132f-f1a1-4f1f-ad2b-245f16c61dff
Content-Type: application/json

--- request body ---
{"handle":"qa-f45daeecc568","displayName":"QA f45daeecc568","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d86132f-f1a1-4f1f-ad2b-245f16c61dff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 6
Location: /v1/accounts/qa-f45daeecc568
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a6614637-3773-4669-8d25-7d27011aad42","handle":"qa-f45daeecc568","displayName":"QA f45daeecc568","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.129785501Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dc9c5833-0632-43d1-9026-7bc8391f74a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc9c5833-0632-43d1-9026-7bc8391f74a2
Content-Type: application/json

--- request body ---
{"handle":"qa-d048d4f37a0c","displayName":"QA d048d4f37a0c","password":"****","region":"eu"}

--- response: 201 in 78 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc9c5833-0632-43d1-9026-7bc8391f74a2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 6
Location: /v1/accounts/qa-d048d4f37a0c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_63b34975-6ad4-47d7-8cb7-b2f2fee560b0","handle":"qa-d048d4f37a0c","displayName":"QA d048d4f37a0c","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.227212361Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-30302143-945f-4810-acd5-4627611a601c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30302143-945f-4810-acd5-4627611a601c
Content-Type: application/json

--- request body ---
{"handle":"qa-f45daeecc568","password":"****"}

--- response: 200 in 25 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-30302143-945f-4810-acd5-4627611a601c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a6614637-3773-4669-8d25-7d27011aad42"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-326b74fc-93cd-4172-bf8e-ca711211d69a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-326b74fc-93cd-4172-bf8e-ca711211d69a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d048d4f37a0c","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-326b74fc-93cd-4172-bf8e-ca711211d69a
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
Location: /v1/conversations/cnv_c48479c4-a8a0-4bb7-a9ca-a79f61446bb3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c48479c4-a8a0-4bb7-a9ca-a79f61446bb3","subject":"Error contract","status":"open","region":"eu","participants":["qa-f45daeecc568","qa-d048d4f37a0c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.296296498Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_c48479c4-a8a0-4bb7-a9ca-a79f61446bb3/messages
correlation: qa-fed9e885-22af-4afe-8b0a-9f0346906e5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fed9e885-22af-4afe-8b0a-9f0346906e5f
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fed9e885-22af-4afe-8b0a-9f0346906e5f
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_c48479c4-a8a0-4bb7-a9ca-a79f61446bb3/messages","correlationId":"qa-fed9e885-22af-4afe-8b0a-9f0346906e5f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-531e5a8b-747f-494c-ac7c-648af66a4d4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-531e5a8b-747f-494c-ac7c-648af66a4d4a
Content-Type: application/json

--- request body ---
{"handle":"qa-d048d4f37a0c","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-531e5a8b-747f-494c-ac7c-648af66a4d4a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_63b34975-6ad4-47d7-8cb7-b2f2fee560b0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-039efb48-43a5-4a78-b3d3-a490331a9fe4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-039efb48-43a5-4a78-b3d3-a490331a9fe4
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-039efb48-43a5-4a78-b3d3-a490331a9fe4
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
correlation: qa-f2019a95-27fa-452d-b35e-2e623dca93cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2019a95-27fa-452d-b35e-2e623dca93cd
Content-Type: application/json

--- request body ---
{"handle":"qa-d048d4f37a0c","password":"****"}

--- response: 401 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f2019a95-27fa-452d-b35e-2e623dca93cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f2019a95-27fa-452d-b35e-2e623dca93cd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0b738931-1603-4d8e-950d-104f449a1fdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b738931-1603-4d8e-950d-104f449a1fdb
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0b738931-1603-4d8e-950d-104f449a1fdb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-6a059b60-5504-45e1-a503-6443a3d27416

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a059b60-5504-45e1-a503-6443a3d27416
Content-Type: application/json

--- request body ---
{"handle":"qa-f45daeecc568","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a059b60-5504-45e1-a503-6443a3d27416
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6a059b60-5504-45e1-a503-6443a3d27416"}
```
