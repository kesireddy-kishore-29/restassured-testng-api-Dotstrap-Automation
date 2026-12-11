# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-25d93b1a-54e8-421c-ad05-f60965dafffa` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-a516e2ea-b5ac-479b-9a53-e71197724caa` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-5bfccb12-063c-45ab-86ee-b0ff7f03009b` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-3eb671cc-bd50-49ea-bbd1-1261f0d3cc9c` |
| 5 | `POST /v1/auth/token` | 422 | 44 | `qa-10dc6636-1434-4df4-be7c-138087ba9e32` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-a4625cdd-c3ee-4ef1-9572-b2d02b01b0ef` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-687c5373-d013-47d1-8078-325a2cc0cfa9` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-e8c8c13b-6bd2-49ae-a046-caca111f25bb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-33518752-26bd-4a33-a0d0-873ca3d135c9` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-2d22ea81-5946-434b-ab39-656abfec6996` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-25d93b1a-54e8-421c-ad05-f60965dafffa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25d93b1a-54e8-421c-ad05-f60965dafffa
Content-Type: application/json

--- request body ---
{"handle":"qa-961bb5c35f49","displayName":"QA 961bb5c35f49","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-25d93b1a-54e8-421c-ad05-f60965dafffa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Location: /v1/accounts/qa-961bb5c35f49
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ee7f6e99-8fcc-4059-bc9d-c7caf888dd8a","handle":"qa-961bb5c35f49","displayName":"QA 961bb5c35f49","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.229478014Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a516e2ea-b5ac-479b-9a53-e71197724caa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a516e2ea-b5ac-479b-9a53-e71197724caa
Content-Type: application/json

--- request body ---
{"handle":"qa-3eebb23afe1d","displayName":"QA 3eebb23afe1d","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-a516e2ea-b5ac-479b-9a53-e71197724caa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Location: /v1/accounts/qa-3eebb23afe1d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_61bcde3d-a5cf-4cd7-a4cc-cfd44ba40549","handle":"qa-3eebb23afe1d","displayName":"QA 3eebb23afe1d","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.276869918Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5bfccb12-063c-45ab-86ee-b0ff7f03009b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bfccb12-063c-45ab-86ee-b0ff7f03009b
Content-Type: application/json

--- request body ---
{"handle":"qa-961bb5c35f49","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bfccb12-063c-45ab-86ee-b0ff7f03009b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ee7f6e99-8fcc-4059-bc9d-c7caf888dd8a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3eb671cc-bd50-49ea-bbd1-1261f0d3cc9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3eb671cc-bd50-49ea-bbd1-1261f0d3cc9c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3eebb23afe1d","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-3eb671cc-bd50-49ea-bbd1-1261f0d3cc9c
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
Location: /v1/conversations/cnv_b696c356-16d4-4387-b034-cc850139fd3d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b696c356-16d4-4387-b034-cc850139fd3d","subject":"Error contract","status":"open","region":"eu","participants":["qa-961bb5c35f49","qa-3eebb23afe1d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:48.353458582Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-10dc6636-1434-4df4-be7c-138087ba9e32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10dc6636-1434-4df4-be7c-138087ba9e32
Content-Type: application/json

--- request body ---
{"handle":"qa-961bb5c35f49","password":"****","ttlSeconds":0}

--- response: 422 in 44 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-10dc6636-1434-4df4-be7c-138087ba9e32
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 9
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-10dc6636-1434-4df4-be7c-138087ba9e32","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a4625cdd-c3ee-4ef1-9572-b2d02b01b0ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4625cdd-c3ee-4ef1-9572-b2d02b01b0ef
Content-Type: application/json

--- request body ---
{"handle":"qa-3eebb23afe1d","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4625cdd-c3ee-4ef1-9572-b2d02b01b0ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_61bcde3d-a5cf-4cd7-a4cc-cfd44ba40549"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-687c5373-d013-47d1-8078-325a2cc0cfa9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-687c5373-d013-47d1-8078-325a2cc0cfa9
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-687c5373-d013-47d1-8078-325a2cc0cfa9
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
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-e8c8c13b-6bd2-49ae-a046-caca111f25bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8c8c13b-6bd2-49ae-a046-caca111f25bb
Content-Type: application/json

--- request body ---
{"handle":"qa-3eebb23afe1d","password":"****"}

--- response: 401 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8c8c13b-6bd2-49ae-a046-caca111f25bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e8c8c13b-6bd2-49ae-a046-caca111f25bb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-33518752-26bd-4a33-a0d0-873ca3d135c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33518752-26bd-4a33-a0d0-873ca3d135c9
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-33518752-26bd-4a33-a0d0-873ca3d135c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-2d22ea81-5946-434b-ab39-656abfec6996

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d22ea81-5946-434b-ab39-656abfec6996
Content-Type: application/json

--- request body ---
{"handle":"qa-961bb5c35f49","password":"****"}

--- response: 401 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2d22ea81-5946-434b-ab39-656abfec6996
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2d22ea81-5946-434b-ab39-656abfec6996"}
```
