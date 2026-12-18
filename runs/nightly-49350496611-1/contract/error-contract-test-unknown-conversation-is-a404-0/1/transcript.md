# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-0b36fdaf-7875-4f4f-8f2d-597cddc6e438` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-f6024ec4-78bd-4434-8900-6b4967c0b4b0` |
| 3 | `GET /v1/conversations/{id}` | 404 | 11 | `qa-e76c3816-2701-4fc2-8178-2807e264019d` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-01de4aa2-305b-45e8-8c00-b905bab85540` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-377e4c2e-3ceb-45b4-b1c3-e432c640f24e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0b36fdaf-7875-4f4f-8f2d-597cddc6e438

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b36fdaf-7875-4f4f-8f2d-597cddc6e438
Content-Type: application/json

--- request body ---
{"handle":"qa-e1208a4a2475","displayName":"QA e1208a4a2475","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b36fdaf-7875-4f4f-8f2d-597cddc6e438
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 7
Location: /v1/accounts/qa-e1208a4a2475
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9090cd73-e498-4109-864f-363864e49019","handle":"qa-e1208a4a2475","displayName":"QA e1208a4a2475","region":"eu","role":"user","createdAt":"2026-12-14T17:40:25.278891249Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f6024ec4-78bd-4434-8900-6b4967c0b4b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6024ec4-78bd-4434-8900-6b4967c0b4b0
Content-Type: application/json

--- request body ---
{"handle":"qa-e1208a4a2475","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6024ec4-78bd-4434-8900-6b4967c0b4b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9090cd73-e498-4109-864f-363864e49019"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-e76c3816-2701-4fc2-8178-2807e264019d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e76c3816-2701-4fc2-8178-2807e264019d
Content-Type: application/json

--- response: 404 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e76c3816-2701-4fc2-8178-2807e264019d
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-e76c3816-2701-4fc2-8178-2807e264019d"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-01de4aa2-305b-45e8-8c00-b905bab85540

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01de4aa2-305b-45e8-8c00-b905bab85540
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-01de4aa2-305b-45e8-8c00-b905bab85540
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-377e4c2e-3ceb-45b4-b1c3-e432c640f24e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-377e4c2e-3ceb-45b4-b1c3-e432c640f24e
Content-Type: application/json

--- request body ---
{"handle":"qa-e1208a4a2475","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-377e4c2e-3ceb-45b4-b1c3-e432c640f24e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-377e4c2e-3ceb-45b4-b1c3-e432c640f24e"}
```
