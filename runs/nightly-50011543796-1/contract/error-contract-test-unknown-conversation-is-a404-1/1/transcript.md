# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-be08ef3c-fad5-4832-86d9-a014a19062d3` |
| 2 | `POST /v1/auth/token` | 200 | 54 | `qa-68ffbc48-7844-4f9a-a69e-f52194b4557d` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 22 | `qa-70de083d-11d9-404b-af31-83a5eba786dc` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-c42eb792-1411-4139-bc6c-17b385a7f830` |
| 5 | `POST /v1/auth/token` | 401 | 18 | `qa-a77cd3ef-f131-4afe-bff4-5c587a57cae1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-be08ef3c-fad5-4832-86d9-a014a19062d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be08ef3c-fad5-4832-86d9-a014a19062d3
Content-Type: application/json

--- request body ---
{"handle":"qa-ad2f7b368fc7","displayName":"QA ad2f7b368fc7","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-be08ef3c-fad5-4832-86d9-a014a19062d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 6
Location: /v1/accounts/qa-ad2f7b368fc7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_46c37641-1777-47cb-a424-ad18f4b0d49c","handle":"qa-ad2f7b368fc7","displayName":"QA ad2f7b368fc7","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.893545733Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-68ffbc48-7844-4f9a-a69e-f52194b4557d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68ffbc48-7844-4f9a-a69e-f52194b4557d
Content-Type: application/json

--- request body ---
{"handle":"qa-ad2f7b368fc7","password":"****"}

--- response: 200 in 54 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-68ffbc48-7844-4f9a-a69e-f52194b4557d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_46c37641-1777-47cb-a424-ad18f4b0d49c"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-70de083d-11d9-404b-af31-83a5eba786dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70de083d-11d9-404b-af31-83a5eba786dc
Content-Type: application/json

--- response: 404 in 22 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-70de083d-11d9-404b-af31-83a5eba786dc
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-70de083d-11d9-404b-af31-83a5eba786dc"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c42eb792-1411-4139-bc6c-17b385a7f830

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c42eb792-1411-4139-bc6c-17b385a7f830
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c42eb792-1411-4139-bc6c-17b385a7f830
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
correlation: qa-a77cd3ef-f131-4afe-bff4-5c587a57cae1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a77cd3ef-f131-4afe-bff4-5c587a57cae1
Content-Type: application/json

--- request body ---
{"handle":"qa-ad2f7b368fc7","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a77cd3ef-f131-4afe-bff4-5c587a57cae1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a77cd3ef-f131-4afe-bff4-5c587a57cae1"}
```
