# Transcript: Conversation, message, page and read-state match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#conversationResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-73c6f55d-0138-4f1b-ab9d-4ce85b60ad78` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-dc0628d8-9f5c-4bb4-8701-8c1d522b282f` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-69ad571a-4e09-4be4-be54-af843e029b96` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-9170515f-bdb7-4bb8-ab6e-3cf7eff8d7f0` |
| 5 | `GET /v1/conversations` | 200 | 18 | `qa-a30f6f46-157f-4536-a578-8df42626b7a2` |
| 6 | `GET /v1/conversations/{id}` | 200 | 20 | `qa-839e55e9-504d-4ea3-8687-6e62726763f5` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 28 | `qa-2ac04576-b6ec-41b2-9ffa-552da348813a` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 18 | `qa-d3e03327-a580-48c0-9bb8-41600659062a` |
| 9 | `POST /v1/auth/token` | 200 | 20 | `qa-f25c48a9-50a9-4aa2-8354-7516e3c41910` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 10 | `qa-e603559b-11ca-4cd5-93ba-8094ab78cddd` |
| 11 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-0e2e3c9c-a566-4072-aed1-af55d469afee` |
| 12 | `POST /v1/auth/token` | 401 | 8 | `qa-d63aa4ab-0420-4743-a2e2-50f3b18e90a7` |
| 13 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-748c811c-f4d9-4ecc-86c7-345bc6df3777` |
| 14 | `POST /v1/auth/token` | 401 | 9 | `qa-7543a4ef-8396-4317-8767-9182f52b9910` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-73c6f55d-0138-4f1b-ab9d-4ce85b60ad78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73c6f55d-0138-4f1b-ab9d-4ce85b60ad78
Content-Type: application/json

--- request body ---
{"handle":"qa-0f7c7f879a0f","displayName":"QA 0f7c7f879a0f","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-73c6f55d-0138-4f1b-ab9d-4ce85b60ad78
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 5
Location: /v1/accounts/qa-0f7c7f879a0f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4db6973d-1ebd-4af4-bffb-ec93b6a8b46a","handle":"qa-0f7c7f879a0f","displayName":"QA 0f7c7f879a0f","region":"eu","role":"user","createdAt":"2026-12-31T09:35:28.555156185Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dc0628d8-9f5c-4bb4-8701-8c1d522b282f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc0628d8-9f5c-4bb4-8701-8c1d522b282f
Content-Type: application/json

--- request body ---
{"handle":"qa-c34049b5653c","displayName":"QA c34049b5653c","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc0628d8-9f5c-4bb4-8701-8c1d522b282f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 5
Location: /v1/accounts/qa-c34049b5653c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_572c54ed-cf37-4074-8e71-f2d1746f283e","handle":"qa-c34049b5653c","displayName":"QA c34049b5653c","region":"eu","role":"user","createdAt":"2026-12-31T09:35:28.585125946Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-69ad571a-4e09-4be4-be54-af843e029b96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69ad571a-4e09-4be4-be54-af843e029b96
Content-Type: application/json

--- request body ---
{"handle":"qa-0f7c7f879a0f","password":"****"}

--- response: 200 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-69ad571a-4e09-4be4-be54-af843e029b96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4db6973d-1ebd-4af4-bffb-ec93b6a8b46a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9170515f-bdb7-4bb8-ab6e-3cf7eff8d7f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9170515f-bdb7-4bb8-ab6e-3cf7eff8d7f0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c34049b5653c","subject":"Contract check","message":"Hello"}

--- response: 201 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-9170515f-bdb7-4bb8-ab6e-3cf7eff8d7f0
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
Location: /v1/conversations/cnv_789b5cca-ae7a-43aa-9b9f-a4d3a4bd90cd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_789b5cca-ae7a-43aa-9b9f-a4d3a4bd90cd","subject":"Contract check","status":"open","region":"eu","participants":["qa-0f7c7f879a0f","qa-c34049b5653c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:28.641100713Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-a30f6f46-157f-4536-a578-8df42626b7a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a30f6f46-157f-4536-a578-8df42626b7a2
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-a30f6f46-157f-4536-a578-8df42626b7a2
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
Content-Length: 259

{"items":[{"id":"cnv_789b5cca-ae7a-43aa-9b9f-a4d3a4bd90cd","subject":"Contract check","status":"open","region":"eu","participants":["qa-0f7c7f879a0f","qa-c34049b5653c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:28.641100713Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_789b5cca-ae7a-43aa-9b9f-a4d3a4bd90cd
correlation: qa-839e55e9-504d-4ea3-8687-6e62726763f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-839e55e9-504d-4ea3-8687-6e62726763f5
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-839e55e9-504d-4ea3-8687-6e62726763f5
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_789b5cca-ae7a-43aa-9b9f-a4d3a4bd90cd","subject":"Contract check","status":"open","region":"eu","participants":["qa-0f7c7f879a0f","qa-c34049b5653c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:28.641100713Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_789b5cca-ae7a-43aa-9b9f-a4d3a4bd90cd/messages
correlation: qa-2ac04576-b6ec-41b2-9ffa-552da348813a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ac04576-b6ec-41b2-9ffa-552da348813a
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 28 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ac04576-b6ec-41b2-9ffa-552da348813a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 197

{"id":"msg_51652979-17b4-4c09-a6da-b69a8a47b039","conversationId":"cnv_789b5cca-ae7a-43aa-9b9f-a4d3a4bd90cd","sender":"qa-0f7c7f879a0f","body":"Second","createdAt":"2026-12-31T09:35:28.774846451Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_789b5cca-ae7a-43aa-9b9f-a4d3a4bd90cd/messages
correlation: qa-d3e03327-a580-48c0-9bb8-41600659062a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3e03327-a580-48c0-9bb8-41600659062a
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3e03327-a580-48c0-9bb8-41600659062a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 416

{"items":[{"id":"msg_e23d8fad-fc58-49dd-9da8-7876f5e5bf86","conversationId":"cnv_789b5cca-ae7a-43aa-9b9f-a4d3a4bd90cd","sender":"qa-0f7c7f879a0f","body":"Hello","createdAt":"2026-12-31T09:35:28.641106253Z"},{"id":"msg_51652979-17b4-4c09-a6da-b69a8a47b039","conversationId":"cnv_789b5cca-ae7a-43aa-9b9f-a4d3a4bd90cd","sender":"qa-0f7c7f879a0f","body":"Second","createdAt":"2026-12-31T09:35:28.774846451Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-f25c48a9-50a9-4aa2-8354-7516e3c41910

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f25c48a9-50a9-4aa2-8354-7516e3c41910
Content-Type: application/json

--- request body ---
{"handle":"qa-c34049b5653c","password":"****"}

--- response: 200 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-f25c48a9-50a9-4aa2-8354-7516e3c41910
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_572c54ed-cf37-4074-8e71-f2d1746f283e"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_789b5cca-ae7a-43aa-9b9f-a4d3a4bd90cd/read
correlation: qa-e603559b-11ca-4cd5-93ba-8094ab78cddd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e603559b-11ca-4cd5-93ba-8094ab78cddd
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-e603559b-11ca-4cd5-93ba-8094ab78cddd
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
Content-Length: 77

{"conversationId":"cnv_789b5cca-ae7a-43aa-9b9f-a4d3a4bd90cd","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0e2e3c9c-a566-4072-aed1-af55d469afee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e2e3c9c-a566-4072-aed1-af55d469afee
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0e2e3c9c-a566-4072-aed1-af55d469afee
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-d63aa4ab-0420-4743-a2e2-50f3b18e90a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d63aa4ab-0420-4743-a2e2-50f3b18e90a7
Content-Type: application/json

--- request body ---
{"handle":"qa-c34049b5653c","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d63aa4ab-0420-4743-a2e2-50f3b18e90a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d63aa4ab-0420-4743-a2e2-50f3b18e90a7"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-748c811c-f4d9-4ecc-86c7-345bc6df3777

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-748c811c-f4d9-4ecc-86c7-345bc6df3777
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-748c811c-f4d9-4ecc-86c7-345bc6df3777
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-7543a4ef-8396-4317-8767-9182f52b9910

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7543a4ef-8396-4317-8767-9182f52b9910
Content-Type: application/json

--- request body ---
{"handle":"qa-0f7c7f879a0f","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7543a4ef-8396-4317-8767-9182f52b9910
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7543a4ef-8396-4317-8767-9182f52b9910"}
```
