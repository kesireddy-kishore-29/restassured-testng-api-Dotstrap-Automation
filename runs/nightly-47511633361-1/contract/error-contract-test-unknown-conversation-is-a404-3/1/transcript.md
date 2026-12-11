# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-09e8daba-a8fb-4c0c-9f13-803a84c19561` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-fb727d5e-c922-459b-879f-fbba6ca65088` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 13 | `qa-67548ab5-582b-41fe-92e8-12349067c9b8` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-abbd0ca4-9048-4897-b144-b9e4b49b0877` |
| 5 | `POST /v1/auth/token` | 401 | 16 | `qa-c2e9a667-890b-4b1e-aa3c-6d16de84b9d4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-09e8daba-a8fb-4c0c-9f13-803a84c19561

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09e8daba-a8fb-4c0c-9f13-803a84c19561
Content-Type: application/json

--- request body ---
{"handle":"qa-5fd356f30377","displayName":"QA 5fd356f30377","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-09e8daba-a8fb-4c0c-9f13-803a84c19561
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 7
Location: /v1/accounts/qa-5fd356f30377
X-Served-Region: eu
Content-Length: 181

{"id":"acc_922df632-e358-4d05-aa0f-984dc728d29d","handle":"qa-5fd356f30377","displayName":"QA 5fd356f30377","region":"eu","role":"user","createdAt":"2026-12-05T10:53:51.177416329Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-fb727d5e-c922-459b-879f-fbba6ca65088

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb727d5e-c922-459b-879f-fbba6ca65088
Content-Type: application/json

--- request body ---
{"handle":"qa-5fd356f30377","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb727d5e-c922-459b-879f-fbba6ca65088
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_922df632-e358-4d05-aa0f-984dc728d29d"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-67548ab5-582b-41fe-92e8-12349067c9b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67548ab5-582b-41fe-92e8-12349067c9b8
Content-Type: application/json

--- response: 404 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-67548ab5-582b-41fe-92e8-12349067c9b8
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
Content-Length: 258

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-67548ab5-582b-41fe-92e8-12349067c9b8"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-abbd0ca4-9048-4897-b144-b9e4b49b0877

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abbd0ca4-9048-4897-b144-b9e4b49b0877
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-abbd0ca4-9048-4897-b144-b9e4b49b0877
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
correlation: qa-c2e9a667-890b-4b1e-aa3c-6d16de84b9d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2e9a667-890b-4b1e-aa3c-6d16de84b9d4
Content-Type: application/json

--- request body ---
{"handle":"qa-5fd356f30377","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c2e9a667-890b-4b1e-aa3c-6d16de84b9d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c2e9a667-890b-4b1e-aa3c-6d16de84b9d4"}
```
