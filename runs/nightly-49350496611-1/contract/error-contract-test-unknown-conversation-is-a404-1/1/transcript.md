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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-0c742c54-1553-4842-ad32-e99931a3cde5` |
| 2 | `POST /v1/auth/token` | 200 | 29 | `qa-e24cee25-5b2f-4865-9223-2ab72d8f1356` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 7 | `qa-fc78057e-5ece-4f9c-befc-c7acd601153b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-a0a688cb-6e4f-4378-aa51-2913b5b39185` |
| 5 | `POST /v1/auth/token` | 401 | 2 | `qa-b4f4db8d-59cb-4d53-9813-a62ed0273116` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0c742c54-1553-4842-ad32-e99931a3cde5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c742c54-1553-4842-ad32-e99931a3cde5
Content-Type: application/json

--- request body ---
{"handle":"qa-518a86c035cb","displayName":"QA 518a86c035cb","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c742c54-1553-4842-ad32-e99931a3cde5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 7
Location: /v1/accounts/qa-518a86c035cb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4a080f0b-2016-4df0-a968-9a168f62143a","handle":"qa-518a86c035cb","displayName":"QA 518a86c035cb","region":"eu","role":"user","createdAt":"2026-12-14T17:40:25.265490189Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e24cee25-5b2f-4865-9223-2ab72d8f1356

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e24cee25-5b2f-4865-9223-2ab72d8f1356
Content-Type: application/json

--- request body ---
{"handle":"qa-518a86c035cb","password":"****"}

--- response: 200 in 29 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e24cee25-5b2f-4865-9223-2ab72d8f1356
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4a080f0b-2016-4df0-a968-9a168f62143a"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-fc78057e-5ece-4f9c-befc-c7acd601153b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc78057e-5ece-4f9c-befc-c7acd601153b
Content-Type: application/json

--- response: 404 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc78057e-5ece-4f9c-befc-c7acd601153b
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-fc78057e-5ece-4f9c-befc-c7acd601153b"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a0a688cb-6e4f-4378-aa51-2913b5b39185

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0a688cb-6e4f-4378-aa51-2913b5b39185
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a0a688cb-6e4f-4378-aa51-2913b5b39185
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
correlation: qa-b4f4db8d-59cb-4d53-9813-a62ed0273116

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4f4db8d-59cb-4d53-9813-a62ed0273116
Content-Type: application/json

--- request body ---
{"handle":"qa-518a86c035cb","password":"****"}

--- response: 401 in 2 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4f4db8d-59cb-4d53-9813-a62ed0273116
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b4f4db8d-59cb-4d53-9813-a62ed0273116"}
```
