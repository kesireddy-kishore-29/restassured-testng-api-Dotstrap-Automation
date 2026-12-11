# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-8296d17b-a55a-4f99-92e5-540724900e88` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-6dfb5df4-4d5e-4f4b-a707-ef93fdba5057` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 12 | `qa-ec244ace-04a3-4ae7-b45b-229885d6c34f` |
| 4 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-85286704-bae2-4294-8435-e575928ee265` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-b0f80c8d-356a-493b-bc30-3bb13a63ef70` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8296d17b-a55a-4f99-92e5-540724900e88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8296d17b-a55a-4f99-92e5-540724900e88
Content-Type: application/json

--- request body ---
{"handle":"qa-4644739dce01","displayName":"QA 4644739dce01","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-8296d17b-a55a-4f99-92e5-540724900e88
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 6
Location: /v1/accounts/qa-4644739dce01
X-Served-Region: eu
Content-Length: 181

{"id":"acc_787ef593-3668-4ec2-98da-79b79f2e51c3","handle":"qa-4644739dce01","displayName":"QA 4644739dce01","region":"eu","role":"user","createdAt":"2026-12-08T13:25:21.135847292Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6dfb5df4-4d5e-4f4b-a707-ef93fdba5057

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dfb5df4-4d5e-4f4b-a707-ef93fdba5057
Content-Type: application/json

--- request body ---
{"handle":"qa-4644739dce01","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-6dfb5df4-4d5e-4f4b-a707-ef93fdba5057
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_787ef593-3668-4ec2-98da-79b79f2e51c3"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-ec244ace-04a3-4ae7-b45b-229885d6c34f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec244ace-04a3-4ae7-b45b-229885d6c34f
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ec244ace-04a3-4ae7-b45b-229885d6c34f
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-ec244ace-04a3-4ae7-b45b-229885d6c34f"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-85286704-bae2-4294-8435-e575928ee265

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85286704-bae2-4294-8435-e575928ee265
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-85286704-bae2-4294-8435-e575928ee265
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
correlation: qa-b0f80c8d-356a-493b-bc30-3bb13a63ef70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0f80c8d-356a-493b-bc30-3bb13a63ef70
Content-Type: application/json

--- request body ---
{"handle":"qa-4644739dce01","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0f80c8d-356a-493b-bc30-3bb13a63ef70
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b0f80c8d-356a-493b-bc30-3bb13a63ef70"}
```
