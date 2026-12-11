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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-2dad0af1-0ff4-40a3-999b-9f553c6c8fd5` |
| 2 | `POST /v1/auth/token` | 200 | 25 | `qa-528469e9-70c4-416f-8a66-4b5c11e586df` |
| 3 | `GET /v1/conversations/{id}` | 404 | 11 | `qa-d78d47c7-e998-4dd6-a655-d1eb5e8d309f` |
| 4 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-8f0f4fe6-a838-4cc4-9af0-9d3ad04f4af3` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-5c63b3dc-624c-4024-81fc-c82665839425` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2dad0af1-0ff4-40a3-999b-9f553c6c8fd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dad0af1-0ff4-40a3-999b-9f553c6c8fd5
Content-Type: application/json

--- request body ---
{"handle":"qa-2235e9effea7","displayName":"QA 2235e9effea7","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2dad0af1-0ff4-40a3-999b-9f553c6c8fd5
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
Location: /v1/accounts/qa-2235e9effea7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_11e768a5-3094-4902-8436-9a662360f6cc","handle":"qa-2235e9effea7","displayName":"QA 2235e9effea7","region":"eu","role":"user","createdAt":"2026-12-11T18:22:19.555645190Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-528469e9-70c4-416f-8a66-4b5c11e586df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-528469e9-70c4-416f-8a66-4b5c11e586df
Content-Type: application/json

--- request body ---
{"handle":"qa-2235e9effea7","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-528469e9-70c4-416f-8a66-4b5c11e586df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_11e768a5-3094-4902-8436-9a662360f6cc"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-d78d47c7-e998-4dd6-a655-d1eb5e8d309f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d78d47c7-e998-4dd6-a655-d1eb5e8d309f
Content-Type: application/json

--- response: 404 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d78d47c7-e998-4dd6-a655-d1eb5e8d309f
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-d78d47c7-e998-4dd6-a655-d1eb5e8d309f"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8f0f4fe6-a838-4cc4-9af0-9d3ad04f4af3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f0f4fe6-a838-4cc4-9af0-9d3ad04f4af3
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8f0f4fe6-a838-4cc4-9af0-9d3ad04f4af3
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
correlation: qa-5c63b3dc-624c-4024-81fc-c82665839425

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c63b3dc-624c-4024-81fc-c82665839425
Content-Type: application/json

--- request body ---
{"handle":"qa-2235e9effea7","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5c63b3dc-624c-4024-81fc-c82665839425
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5c63b3dc-624c-4024-81fc-c82665839425"}
```
