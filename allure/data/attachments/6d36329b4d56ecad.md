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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-809370b8-ab8f-4895-834b-9aad06f8e45b` |
| 2 | `POST /v1/auth/token` | 200 | 21 | `qa-e926fbdb-b98c-4d76-8394-e696701b7b62` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 8 | `qa-98a95f41-f7ec-4bf1-93b7-8614f3b80419` |
| 4 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-3ae0ff73-45c4-4162-aef7-e9f857a08808` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-04404bdb-932a-410d-8456-822a4c008be1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-809370b8-ab8f-4895-834b-9aad06f8e45b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-809370b8-ab8f-4895-834b-9aad06f8e45b
Content-Type: application/json

--- request body ---
{"handle":"qa-80d75aeff952","displayName":"QA 80d75aeff952","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-809370b8-ab8f-4895-834b-9aad06f8e45b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 7
Location: /v1/accounts/qa-80d75aeff952
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fe7931ee-ab16-4448-ba63-9e34377d5f40","handle":"qa-80d75aeff952","displayName":"QA 80d75aeff952","region":"eu","role":"user","createdAt":"2026-12-18T08:28:20.188247290Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e926fbdb-b98c-4d76-8394-e696701b7b62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e926fbdb-b98c-4d76-8394-e696701b7b62
Content-Type: application/json

--- request body ---
{"handle":"qa-80d75aeff952","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e926fbdb-b98c-4d76-8394-e696701b7b62
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe7931ee-ab16-4448-ba63-9e34377d5f40"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-98a95f41-f7ec-4bf1-93b7-8614f3b80419

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98a95f41-f7ec-4bf1-93b7-8614f3b80419
Content-Type: application/json

--- response: 404 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-98a95f41-f7ec-4bf1-93b7-8614f3b80419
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-98a95f41-f7ec-4bf1-93b7-8614f3b80419"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3ae0ff73-45c4-4162-aef7-e9f857a08808

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ae0ff73-45c4-4162-aef7-e9f857a08808
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3ae0ff73-45c4-4162-aef7-e9f857a08808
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
correlation: qa-04404bdb-932a-410d-8456-822a4c008be1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04404bdb-932a-410d-8456-822a4c008be1
Content-Type: application/json

--- request body ---
{"handle":"qa-80d75aeff952","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04404bdb-932a-410d-8456-822a4c008be1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-04404bdb-932a-410d-8456-822a4c008be1"}
```
