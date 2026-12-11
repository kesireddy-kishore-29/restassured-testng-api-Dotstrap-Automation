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
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-76d04ad9-370f-40f2-972c-8976ae0b6ff2` |
| 2 | `POST /v1/auth/token` | 200 | 9 | `qa-4560605f-5c4f-4c77-89a9-7b8b9b0448c4` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 10 | `qa-f89c0356-ff90-4670-a5b1-19cc00553b9b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-e61fe2fe-0019-486a-8c1b-1f94ae6cc077` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-cc907f05-aacb-4fbc-b336-f44a7707d5c8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-76d04ad9-370f-40f2-972c-8976ae0b6ff2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76d04ad9-370f-40f2-972c-8976ae0b6ff2
Content-Type: application/json

--- request body ---
{"handle":"qa-33a7982fc4bf","displayName":"QA 33a7982fc4bf","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-76d04ad9-370f-40f2-972c-8976ae0b6ff2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 7
Location: /v1/accounts/qa-33a7982fc4bf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5c946d84-313e-49c1-9ff0-12fafa44f0d9","handle":"qa-33a7982fc4bf","displayName":"QA 33a7982fc4bf","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.825320558Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4560605f-5c4f-4c77-89a9-7b8b9b0448c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4560605f-5c4f-4c77-89a9-7b8b9b0448c4
Content-Type: application/json

--- request body ---
{"handle":"qa-33a7982fc4bf","password":"****"}

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-4560605f-5c4f-4c77-89a9-7b8b9b0448c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5c946d84-313e-49c1-9ff0-12fafa44f0d9"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-f89c0356-ff90-4670-a5b1-19cc00553b9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f89c0356-ff90-4670-a5b1-19cc00553b9b
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 10 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f89c0356-ff90-4670-a5b1-19cc00553b9b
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-f89c0356-ff90-4670-a5b1-19cc00553b9b"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e61fe2fe-0019-486a-8c1b-1f94ae6cc077

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e61fe2fe-0019-486a-8c1b-1f94ae6cc077
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e61fe2fe-0019-486a-8c1b-1f94ae6cc077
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
correlation: qa-cc907f05-aacb-4fbc-b336-f44a7707d5c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc907f05-aacb-4fbc-b336-f44a7707d5c8
Content-Type: application/json

--- request body ---
{"handle":"qa-33a7982fc4bf","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc907f05-aacb-4fbc-b336-f44a7707d5c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cc907f05-aacb-4fbc-b336-f44a7707d5c8"}
```
