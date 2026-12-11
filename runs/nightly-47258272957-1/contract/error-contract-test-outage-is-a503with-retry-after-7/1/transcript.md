# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-ae447399-2683-492e-81a8-507da09c568c` |
| 2 | `POST /v1/accounts` | 201 | 62 | `qa-d0e4465c-dc98-43d4-ab5c-196de36de256` |
| 3 | `POST /v1/auth/token` | 200 | 54 | `qa-345ad0bd-a9c2-4774-881c-984f026abf50` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-db4a99bb-ffda-4aae-b038-fc184c049766` |
| 5 | `GET /v1/conversations` | 503 | 15 | `qa-55e168d6-a696-4b7d-97bd-0977137d397c` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-1dd3e247-cc57-4935-b234-2366819ac1c6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-f1384d7c-d3be-4596-a5c4-d584ac1a21b1` |
| 8 | `POST /v1/auth/token` | 401 | 31 | `qa-a4599106-9cb7-461d-ae2b-06df703d0bfc` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-4a79d7a7-a879-491e-8b55-630037692c41` |
| 10 | `POST /v1/auth/token` | 401 | 29 | `qa-102de4fb-2a4b-4462-b74d-c3ece6d0ba9a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ae447399-2683-492e-81a8-507da09c568c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae447399-2683-492e-81a8-507da09c568c
Content-Type: application/json

--- request body ---
{"handle":"qa-28e4e7d4ed53","displayName":"QA 28e4e7d4ed53","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae447399-2683-492e-81a8-507da09c568c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 7
Location: /v1/accounts/qa-28e4e7d4ed53
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0eb7f46f-04f5-4f56-9486-9a51bcd69bb6","handle":"qa-28e4e7d4ed53","displayName":"QA 28e4e7d4ed53","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.670921009Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d0e4465c-dc98-43d4-ab5c-196de36de256

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0e4465c-dc98-43d4-ab5c-196de36de256
Content-Type: application/json

--- request body ---
{"handle":"qa-828e400b12c9","displayName":"QA 828e400b12c9","password":"****","region":"eu"}

--- response: 201 in 62 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0e4465c-dc98-43d4-ab5c-196de36de256
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 7
Location: /v1/accounts/qa-828e400b12c9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_06c681e2-dd24-4dd8-9e83-8ed1ed2296d7","handle":"qa-828e400b12c9","displayName":"QA 828e400b12c9","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.765080940Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-345ad0bd-a9c2-4774-881c-984f026abf50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-345ad0bd-a9c2-4774-881c-984f026abf50
Content-Type: application/json

--- request body ---
{"handle":"qa-28e4e7d4ed53","password":"****"}

--- response: 200 in 54 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-345ad0bd-a9c2-4774-881c-984f026abf50
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0eb7f46f-04f5-4f56-9486-9a51bcd69bb6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-db4a99bb-ffda-4aae-b038-fc184c049766

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db4a99bb-ffda-4aae-b038-fc184c049766
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-828e400b12c9","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-db4a99bb-ffda-4aae-b038-fc184c049766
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
Location: /v1/conversations/cnv_5e939fa4-ab32-4b80-8d1c-45ed0fed437b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5e939fa4-ab32-4b80-8d1c-45ed0fed437b","subject":"Error contract","status":"open","region":"eu","participants":["qa-28e4e7d4ed53","qa-828e400b12c9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:54.893088604Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-55e168d6-a696-4b7d-97bd-0977137d397c

--- request headers ---
Accept: application/json
X-Fault-Key: ab622fe1-d42e-4c4d-ab80-3205cb8d7b02
X-Fault: unavailable-once
X-Correlation-Id: qa-55e168d6-a696-4b7d-97bd-0977137d397c
Content-Type: application/json

--- response: 503 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55e168d6-a696-4b7d-97bd-0977137d397c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-55e168d6-a696-4b7d-97bd-0977137d397c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1dd3e247-cc57-4935-b234-2366819ac1c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1dd3e247-cc57-4935-b234-2366819ac1c6
Content-Type: application/json

--- request body ---
{"handle":"qa-828e400b12c9","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-1dd3e247-cc57-4935-b234-2366819ac1c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06c681e2-dd24-4dd8-9e83-8ed1ed2296d7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f1384d7c-d3be-4596-a5c4-d584ac1a21b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1384d7c-d3be-4596-a5c4-d584ac1a21b1
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f1384d7c-d3be-4596-a5c4-d584ac1a21b1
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
correlation: qa-a4599106-9cb7-461d-ae2b-06df703d0bfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4599106-9cb7-461d-ae2b-06df703d0bfc
Content-Type: application/json

--- request body ---
{"handle":"qa-828e400b12c9","password":"****"}

--- response: 401 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a4599106-9cb7-461d-ae2b-06df703d0bfc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a4599106-9cb7-461d-ae2b-06df703d0bfc"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4a79d7a7-a879-491e-8b55-630037692c41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a79d7a7-a879-491e-8b55-630037692c41
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4a79d7a7-a879-491e-8b55-630037692c41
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-102de4fb-2a4b-4462-b74d-c3ece6d0ba9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-102de4fb-2a4b-4462-b74d-c3ece6d0ba9a
Content-Type: application/json

--- request body ---
{"handle":"qa-28e4e7d4ed53","password":"****"}

--- response: 401 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-102de4fb-2a4b-4462-b74d-c3ece6d0ba9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-102de4fb-2a4b-4462-b74d-c3ece6d0ba9a"}
```
