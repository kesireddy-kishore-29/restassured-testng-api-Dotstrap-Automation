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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-6ff00869-a6db-402e-9d00-c6e0bf9f6b60` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-d4ce45d0-16eb-43eb-835a-51ed4fa61d8f` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 21 | `qa-5eecf4d6-596f-412d-825b-eee74a58b3c1` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-48ea1820-18f2-4b12-8da5-854d8dcbb302` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-dc4e7296-913d-4b2f-9bae-7dd9d9b413da` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6ff00869-a6db-402e-9d00-c6e0bf9f6b60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ff00869-a6db-402e-9d00-c6e0bf9f6b60
Content-Type: application/json

--- request body ---
{"handle":"qa-55c461490c08","displayName":"QA 55c461490c08","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ff00869-a6db-402e-9d00-c6e0bf9f6b60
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
Location: /v1/accounts/qa-55c461490c08
X-Served-Region: eu
Content-Length: 181

{"id":"acc_389faa42-499a-4777-a386-de7ceb16c636","handle":"qa-55c461490c08","displayName":"QA 55c461490c08","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.145519589Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d4ce45d0-16eb-43eb-835a-51ed4fa61d8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4ce45d0-16eb-43eb-835a-51ed4fa61d8f
Content-Type: application/json

--- request body ---
{"handle":"qa-55c461490c08","password":"****"}

--- response: 200 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4ce45d0-16eb-43eb-835a-51ed4fa61d8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_389faa42-499a-4777-a386-de7ceb16c636"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-5eecf4d6-596f-412d-825b-eee74a58b3c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5eecf4d6-596f-412d-825b-eee74a58b3c1
Content-Type: application/json

--- response: 404 in 21 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5eecf4d6-596f-412d-825b-eee74a58b3c1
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-5eecf4d6-596f-412d-825b-eee74a58b3c1"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-48ea1820-18f2-4b12-8da5-854d8dcbb302

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48ea1820-18f2-4b12-8da5-854d8dcbb302
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-48ea1820-18f2-4b12-8da5-854d8dcbb302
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
correlation: qa-dc4e7296-913d-4b2f-9bae-7dd9d9b413da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc4e7296-913d-4b2f-9bae-7dd9d9b413da
Content-Type: application/json

--- request body ---
{"handle":"qa-55c461490c08","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc4e7296-913d-4b2f-9bae-7dd9d9b413da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dc4e7296-913d-4b2f-9bae-7dd9d9b413da"}
```
