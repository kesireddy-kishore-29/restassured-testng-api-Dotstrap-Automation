# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-0715cacd-25ea-4185-a1c6-48d5efe8387a` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-465dff76-19e5-443e-951e-c263ee2d2716` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-3337e340-09ce-489d-9c61-358e7254751c` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-8c012ddc-56f0-4d42-8c39-89a7a871e447` |
| 5 | `POST /v1/conversations` | 400 | 5 | `qa-3813b101-62ed-43b3-8670-08160949e4a6` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-22c0a93f-7b92-4c04-84c1-ff9960ebcbc6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-b63eb297-4f88-4763-95a7-bae19aa2faa5` |
| 8 | `POST /v1/auth/token` | 401 | 34 | `qa-8b6ebb7a-2db7-4f08-8446-9bc09ecb749d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-ebc559fa-bad4-42d2-aebb-a042e2d5414a` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-b6b6b0fe-fea9-472f-9b92-9fb3e19b2b79` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0715cacd-25ea-4185-a1c6-48d5efe8387a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0715cacd-25ea-4185-a1c6-48d5efe8387a
Content-Type: application/json

--- request body ---
{"handle":"qa-3065f2820462","displayName":"QA 3065f2820462","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-0715cacd-25ea-4185-a1c6-48d5efe8387a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 8
Location: /v1/accounts/qa-3065f2820462
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9c677824-184c-4416-ba8d-17af85290d47","handle":"qa-3065f2820462","displayName":"QA 3065f2820462","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.366082129Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-465dff76-19e5-443e-951e-c263ee2d2716

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-465dff76-19e5-443e-951e-c263ee2d2716
Content-Type: application/json

--- request body ---
{"handle":"qa-bf7a2e691d20","displayName":"QA bf7a2e691d20","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-465dff76-19e5-443e-951e-c263ee2d2716
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 8
Location: /v1/accounts/qa-bf7a2e691d20
X-Served-Region: eu
Content-Length: 181

{"id":"acc_435f3b7e-2e5a-4a7d-93a7-fa7ba2c9bb78","handle":"qa-bf7a2e691d20","displayName":"QA bf7a2e691d20","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.411797526Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3337e340-09ce-489d-9c61-358e7254751c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3337e340-09ce-489d-9c61-358e7254751c
Content-Type: application/json

--- request body ---
{"handle":"qa-3065f2820462","password":"****"}

--- response: 200 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-3337e340-09ce-489d-9c61-358e7254751c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9c677824-184c-4416-ba8d-17af85290d47"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8c012ddc-56f0-4d42-8c39-89a7a871e447

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c012ddc-56f0-4d42-8c39-89a7a871e447
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bf7a2e691d20","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c012ddc-56f0-4d42-8c39-89a7a871e447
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
Location: /v1/conversations/cnv_21a6a35a-116f-4972-a1f6-bc45f858031b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_21a6a35a-116f-4972-a1f6-bc45f858031b","subject":"Error contract","status":"open","region":"eu","participants":["qa-3065f2820462","qa-bf7a2e691d20"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.469819857Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3813b101-62ed-43b3-8670-08160949e4a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3813b101-62ed-43b3-8670-08160949e4a6
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3813b101-62ed-43b3-8670-08160949e4a6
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-3813b101-62ed-43b3-8670-08160949e4a6"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-22c0a93f-7b92-4c04-84c1-ff9960ebcbc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22c0a93f-7b92-4c04-84c1-ff9960ebcbc6
Content-Type: application/json

--- request body ---
{"handle":"qa-bf7a2e691d20","password":"****"}

--- response: 200 in 26 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-22c0a93f-7b92-4c04-84c1-ff9960ebcbc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_435f3b7e-2e5a-4a7d-93a7-fa7ba2c9bb78"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b63eb297-4f88-4763-95a7-bae19aa2faa5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b63eb297-4f88-4763-95a7-bae19aa2faa5
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b63eb297-4f88-4763-95a7-bae19aa2faa5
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
correlation: qa-8b6ebb7a-2db7-4f08-8446-9bc09ecb749d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b6ebb7a-2db7-4f08-8446-9bc09ecb749d
Content-Type: application/json

--- request body ---
{"handle":"qa-bf7a2e691d20","password":"****"}

--- response: 401 in 34 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b6ebb7a-2db7-4f08-8446-9bc09ecb749d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8b6ebb7a-2db7-4f08-8446-9bc09ecb749d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ebc559fa-bad4-42d2-aebb-a042e2d5414a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebc559fa-bad4-42d2-aebb-a042e2d5414a
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ebc559fa-bad4-42d2-aebb-a042e2d5414a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b6b6b0fe-fea9-472f-9b92-9fb3e19b2b79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6b6b0fe-fea9-472f-9b92-9fb3e19b2b79
Content-Type: application/json

--- request body ---
{"handle":"qa-3065f2820462","password":"****"}

--- response: 401 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b6b6b0fe-fea9-472f-9b92-9fb3e19b2b79
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b6b6b0fe-fea9-472f-9b92-9fb3e19b2b79"}
```
