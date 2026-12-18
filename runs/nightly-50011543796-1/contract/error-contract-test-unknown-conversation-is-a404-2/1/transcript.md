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
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-bce73f57-480b-4f38-9d45-f61e81d7e338` |
| 2 | `POST /v1/auth/token` | 200 | 43 | `qa-ccb7d811-61f0-41b5-a18d-c6c2e661b6a0` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 14 | `qa-dd53d3b2-2b95-4dfa-b3cb-596340370002` |
| 4 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-db44f7ab-0689-42bb-a3e8-ffb6c58bbf66` |
| 5 | `POST /v1/auth/token` | 401 | 12 | `qa-fd47bb62-25dc-4f36-ac98-97069091a60a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bce73f57-480b-4f38-9d45-f61e81d7e338

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bce73f57-480b-4f38-9d45-f61e81d7e338
Content-Type: application/json

--- request body ---
{"handle":"qa-2f94e28169cf","displayName":"QA 2f94e28169cf","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-bce73f57-480b-4f38-9d45-f61e81d7e338
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 6
Location: /v1/accounts/qa-2f94e28169cf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_98554a05-d821-4a89-913b-4205c4d58f12","handle":"qa-2f94e28169cf","displayName":"QA 2f94e28169cf","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.898122850Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ccb7d811-61f0-41b5-a18d-c6c2e661b6a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccb7d811-61f0-41b5-a18d-c6c2e661b6a0
Content-Type: application/json

--- request body ---
{"handle":"qa-2f94e28169cf","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccb7d811-61f0-41b5-a18d-c6c2e661b6a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_98554a05-d821-4a89-913b-4205c4d58f12"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-dd53d3b2-2b95-4dfa-b3cb-596340370002

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd53d3b2-2b95-4dfa-b3cb-596340370002
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dd53d3b2-2b95-4dfa-b3cb-596340370002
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-dd53d3b2-2b95-4dfa-b3cb-596340370002"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db44f7ab-0689-42bb-a3e8-ffb6c58bbf66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db44f7ab-0689-42bb-a3e8-ffb6c58bbf66
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db44f7ab-0689-42bb-a3e8-ffb6c58bbf66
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
correlation: qa-fd47bb62-25dc-4f36-ac98-97069091a60a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd47bb62-25dc-4f36-ac98-97069091a60a
Content-Type: application/json

--- request body ---
{"handle":"qa-2f94e28169cf","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fd47bb62-25dc-4f36-ac98-97069091a60a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fd47bb62-25dc-4f36-ac98-97069091a60a"}
```
