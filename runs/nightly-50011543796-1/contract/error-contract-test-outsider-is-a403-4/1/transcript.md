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
| 1 | `POST /v1/accounts` | 201 | 73 | `qa-af196d0b-ef6b-4672-a6a1-ec2caf6724f1` |
| 2 | `POST /v1/accounts` | 201 | 53 | `qa-2e1f375c-5fdb-47cb-bc15-3f244d8886c0` |
| 3 | `POST /v1/accounts` | 201 | 94 | `qa-d23cc406-9269-4eea-ac39-268c31bae679` |
| 4 | `POST /v1/auth/token` | 200 | 70 | `qa-322e0244-bb1e-4441-91d0-ae67b6ae74e5` |
| 5 | `POST /v1/conversations` | 201 | 37 | `qa-62ae5c01-0337-4244-ab11-4f6e0aed616e` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-aaf8b4e8-fbae-4aea-bece-6020e7707019` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 21 | `qa-e4b1c9ed-fa25-4a88-b09a-159845afaa51` |
| 8 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-67128a26-6292-48fc-ac7d-00c73fa33447` |
| 9 | `POST /v1/auth/token` | 401 | 18 | `qa-a783567d-4dcb-4d7d-8695-11a8683c9a0a` |
| 10 | `POST /v1/auth/token` | 200 | 32 | `qa-a1289d89-761f-4fd3-b0da-562ef0fb4466` |
| 11 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-9ea6a8e7-6806-4f01-b539-cb934aec8d39` |
| 12 | `POST /v1/auth/token` | 401 | 8 | `qa-89ab6044-d88b-4a1a-8af3-1fcf18ca52d2` |
| 13 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-d023a9ba-9eb3-4085-864b-34658f9eed0e` |
| 14 | `POST /v1/auth/token` | 401 | 19 | `qa-394018cc-4283-4a86-962e-0cf3b0c33498` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-af196d0b-ef6b-4672-a6a1-ec2caf6724f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af196d0b-ef6b-4672-a6a1-ec2caf6724f1
Content-Type: application/json

--- request body ---
{"handle":"qa-2eec5bc915a4","displayName":"QA 2eec5bc915a4","password":"****","region":"eu"}

--- response: 201 in 73 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-af196d0b-ef6b-4672-a6a1-ec2caf6724f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 8
Location: /v1/accounts/qa-2eec5bc915a4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_27ac6e26-db71-45df-8358-59df403853e3","handle":"qa-2eec5bc915a4","displayName":"QA 2eec5bc915a4","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.602742430Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2e1f375c-5fdb-47cb-bc15-3f244d8886c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e1f375c-5fdb-47cb-bc15-3f244d8886c0
Content-Type: application/json

--- request body ---
{"handle":"qa-9b59c96f5b8e","displayName":"QA 9b59c96f5b8e","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e1f375c-5fdb-47cb-bc15-3f244d8886c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 8
Location: /v1/accounts/qa-9b59c96f5b8e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bbdc2938-1a24-4a74-8548-72d50840b38b","handle":"qa-9b59c96f5b8e","displayName":"QA 9b59c96f5b8e","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.654878139Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-d23cc406-9269-4eea-ac39-268c31bae679

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d23cc406-9269-4eea-ac39-268c31bae679
Content-Type: application/json

--- request body ---
{"handle":"qa-ad23401b6264","displayName":"QA ad23401b6264","password":"****","region":"eu"}

--- response: 201 in 94 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-d23cc406-9269-4eea-ac39-268c31bae679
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
Location: /v1/accounts/qa-ad23401b6264
X-Served-Region: eu
Content-Length: 181

{"id":"acc_70d22e05-5d55-4797-998f-826ef4e180e4","handle":"qa-ad23401b6264","displayName":"QA ad23401b6264","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.785848281Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-322e0244-bb1e-4441-91d0-ae67b6ae74e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-322e0244-bb1e-4441-91d0-ae67b6ae74e5
Content-Type: application/json

--- request body ---
{"handle":"qa-2eec5bc915a4","password":"****"}

--- response: 200 in 70 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-322e0244-bb1e-4441-91d0-ae67b6ae74e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_27ac6e26-db71-45df-8358-59df403853e3"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-62ae5c01-0337-4244-ab11-4f6e0aed616e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62ae5c01-0337-4244-ab11-4f6e0aed616e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9b59c96f5b8e","subject":"Error contract","message":"Hi"}

--- response: 201 in 37 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-62ae5c01-0337-4244-ab11-4f6e0aed616e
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
Location: /v1/conversations/cnv_ffe41a36-be90-47bb-aee8-68a709616b61
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ffe41a36-be90-47bb-aee8-68a709616b61","subject":"Error contract","status":"open","region":"eu","participants":["qa-2eec5bc915a4","qa-9b59c96f5b8e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:58.976041371Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-aaf8b4e8-fbae-4aea-bece-6020e7707019

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aaf8b4e8-fbae-4aea-bece-6020e7707019
Content-Type: application/json

--- request body ---
{"handle":"qa-ad23401b6264","password":"****"}

--- response: 200 in 40 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-aaf8b4e8-fbae-4aea-bece-6020e7707019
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_70d22e05-5d55-4797-998f-826ef4e180e4"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_ffe41a36-be90-47bb-aee8-68a709616b61/close
correlation: qa-e4b1c9ed-fa25-4a88-b09a-159845afaa51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4b1c9ed-fa25-4a88-b09a-159845afaa51
Content-Type: application/json

--- response: 403 in 21 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e4b1c9ed-fa25-4a88-b09a-159845afaa51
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ffe41a36-be90-47bb-aee8-68a709616b61/close","correlationId":"qa-e4b1c9ed-fa25-4a88-b09a-159845afaa51"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-67128a26-6292-48fc-ac7d-00c73fa33447

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67128a26-6292-48fc-ac7d-00c73fa33447
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-67128a26-6292-48fc-ac7d-00c73fa33447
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
correlation: qa-a783567d-4dcb-4d7d-8695-11a8683c9a0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a783567d-4dcb-4d7d-8695-11a8683c9a0a
Content-Type: application/json

--- request body ---
{"handle":"qa-ad23401b6264","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a783567d-4dcb-4d7d-8695-11a8683c9a0a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a783567d-4dcb-4d7d-8695-11a8683c9a0a"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-a1289d89-761f-4fd3-b0da-562ef0fb4466

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1289d89-761f-4fd3-b0da-562ef0fb4466
Content-Type: application/json

--- request body ---
{"handle":"qa-9b59c96f5b8e","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1289d89-761f-4fd3-b0da-562ef0fb4466
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bbdc2938-1a24-4a74-8548-72d50840b38b"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9ea6a8e7-6806-4f01-b539-cb934aec8d39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ea6a8e7-6806-4f01-b539-cb934aec8d39
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9ea6a8e7-6806-4f01-b539-cb934aec8d39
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
correlation: qa-89ab6044-d88b-4a1a-8af3-1fcf18ca52d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89ab6044-d88b-4a1a-8af3-1fcf18ca52d2
Content-Type: application/json

--- request body ---
{"handle":"qa-9b59c96f5b8e","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89ab6044-d88b-4a1a-8af3-1fcf18ca52d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-89ab6044-d88b-4a1a-8af3-1fcf18ca52d2"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d023a9ba-9eb3-4085-864b-34658f9eed0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d023a9ba-9eb3-4085-864b-34658f9eed0e
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d023a9ba-9eb3-4085-864b-34658f9eed0e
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
correlation: qa-394018cc-4283-4a86-962e-0cf3b0c33498

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-394018cc-4283-4a86-962e-0cf3b0c33498
Content-Type: application/json

--- request body ---
{"handle":"qa-2eec5bc915a4","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-394018cc-4283-4a86-962e-0cf3b0c33498
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-394018cc-4283-4a86-962e-0cf3b0c33498"}
```
