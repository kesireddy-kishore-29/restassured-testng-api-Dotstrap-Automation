# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-de315a0e-f7ed-4b0f-b081-43dee68cdae7` |
| 2 | `POST /v1/auth/token` | 200 | 5 | `qa-3e0de413-d834-4192-9b08-63bf503fb638` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 7 | `qa-73a0e937-5f57-4d77-8576-c2a666824916` |
| 4 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-1904c6bd-e296-46bb-9941-52e9b06c67d1` |
| 5 | `POST /v1/auth/token` | 401 | 2 | `qa-6f4aa855-371f-49f1-9170-c9b7af873308` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-de315a0e-f7ed-4b0f-b081-43dee68cdae7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de315a0e-f7ed-4b0f-b081-43dee68cdae7
Content-Type: application/json

--- request body ---
{"handle":"qa-c7e58d6cbc43","displayName":"QA c7e58d6cbc43","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-de315a0e-f7ed-4b0f-b081-43dee68cdae7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 7
Location: /v1/accounts/qa-c7e58d6cbc43
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f0b781dd-4a34-4839-92b1-1841d4d5bbc0","handle":"qa-c7e58d6cbc43","displayName":"QA c7e58d6cbc43","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.847967343Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3e0de413-d834-4192-9b08-63bf503fb638

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e0de413-d834-4192-9b08-63bf503fb638
Content-Type: application/json

--- request body ---
{"handle":"qa-c7e58d6cbc43","password":"****"}

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e0de413-d834-4192-9b08-63bf503fb638
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f0b781dd-4a34-4839-92b1-1841d4d5bbc0"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-73a0e937-5f57-4d77-8576-c2a666824916

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73a0e937-5f57-4d77-8576-c2a666824916
Content-Type: application/json

--- response: 404 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73a0e937-5f57-4d77-8576-c2a666824916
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
Content-Length: 259

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-73a0e937-5f57-4d77-8576-c2a666824916"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1904c6bd-e296-46bb-9941-52e9b06c67d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1904c6bd-e296-46bb-9941-52e9b06c67d1
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1904c6bd-e296-46bb-9941-52e9b06c67d1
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
correlation: qa-6f4aa855-371f-49f1-9170-c9b7af873308

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f4aa855-371f-49f1-9170-c9b7af873308
Content-Type: application/json

--- request body ---
{"handle":"qa-c7e58d6cbc43","password":"****"}

--- response: 401 in 2 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6f4aa855-371f-49f1-9170-c9b7af873308
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6f4aa855-371f-49f1-9170-c9b7af873308"}
```
