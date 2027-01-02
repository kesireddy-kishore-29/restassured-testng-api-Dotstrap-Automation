# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-24a522e5-7f6a-4e0e-988a-07e2951e602c` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-75d7fce9-7b15-43b4-be29-297aedbfd241` |
| 3 | `POST /v1/auth/token` | 200 | 56 | `qa-1751b8ec-48d3-4f7c-b2d0-dc68fce34b40` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-dd901f92-54fa-477a-a3b7-18ac9d650f8c` |
| 5 | `GET /v1/conversations/{id}` | 503 | 18 | `qa-56e73058-a037-4a5a-9664-33afffac104a` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-5256740d-9ba6-4322-9d56-467485d46c62` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-72d20e18-d37d-4352-86f1-85dd95801338` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-fb5ee200-e659-42c8-9f4f-bcbf0dbbacb9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 69 | `qa-3a658ecc-9711-4090-abff-1ecb090aaabf` |
| 10 | `POST /v1/auth/token` | 401 | 53 | `qa-a94c4a10-daec-480c-ae51-44fb98ee5553` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-24a522e5-7f6a-4e0e-988a-07e2951e602c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24a522e5-7f6a-4e0e-988a-07e2951e602c
Content-Type: application/json

--- request body ---
{"handle":"qa-4e7949b7cf93","displayName":"QA 4e7949b7cf93","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-24a522e5-7f6a-4e0e-988a-07e2951e602c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 8
Location: /v1/accounts/qa-4e7949b7cf93
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ed31e13c-0fe5-4b0e-92da-59a5bd386fc8","handle":"qa-4e7949b7cf93","displayName":"QA 4e7949b7cf93","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.164604523Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-75d7fce9-7b15-43b4-be29-297aedbfd241

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75d7fce9-7b15-43b4-be29-297aedbfd241
Content-Type: application/json

--- request body ---
{"handle":"qa-bf40ce34f508","displayName":"QA bf40ce34f508","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-75d7fce9-7b15-43b4-be29-297aedbfd241
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 8
Location: /v1/accounts/qa-bf40ce34f508
X-Served-Region: eu
Content-Length: 181

{"id":"acc_11829400-a396-467f-9703-9a04fa6b2502","handle":"qa-bf40ce34f508","displayName":"QA bf40ce34f508","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.228094635Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1751b8ec-48d3-4f7c-b2d0-dc68fce34b40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1751b8ec-48d3-4f7c-b2d0-dc68fce34b40
Content-Type: application/json

--- request body ---
{"handle":"qa-4e7949b7cf93","password":"****"}

--- response: 200 in 56 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-1751b8ec-48d3-4f7c-b2d0-dc68fce34b40
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ed31e13c-0fe5-4b0e-92da-59a5bd386fc8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-dd901f92-54fa-477a-a3b7-18ac9d650f8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd901f92-54fa-477a-a3b7-18ac9d650f8c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bf40ce34f508","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd901f92-54fa-477a-a3b7-18ac9d650f8c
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
Location: /v1/conversations/cnv_c9e64ae4-c06b-4090-93f2-e2e47d1260ed
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c9e64ae4-c06b-4090-93f2-e2e47d1260ed","subject":"Error contract","status":"open","region":"eu","participants":["qa-4e7949b7cf93","qa-bf40ce34f508"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:14.345174884Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_c9e64ae4-c06b-4090-93f2-e2e47d1260ed
correlation: qa-56e73058-a037-4a5a-9664-33afffac104a

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: abc52682-4296-4c05-97d2-0d40bf8d4278
X-Correlation-Id: qa-56e73058-a037-4a5a-9664-33afffac104a
Content-Type: application/json

--- response: 503 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-56e73058-a037-4a5a-9664-33afffac104a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_c9e64ae4-c06b-4090-93f2-e2e47d1260ed","correlationId":"qa-56e73058-a037-4a5a-9664-33afffac104a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5256740d-9ba6-4322-9d56-467485d46c62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5256740d-9ba6-4322-9d56-467485d46c62
Content-Type: application/json

--- request body ---
{"handle":"qa-bf40ce34f508","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-5256740d-9ba6-4322-9d56-467485d46c62
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_11829400-a396-467f-9703-9a04fa6b2502"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-72d20e18-d37d-4352-86f1-85dd95801338

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72d20e18-d37d-4352-86f1-85dd95801338
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-72d20e18-d37d-4352-86f1-85dd95801338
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
correlation: qa-fb5ee200-e659-42c8-9f4f-bcbf0dbbacb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb5ee200-e659-42c8-9f4f-bcbf0dbbacb9
Content-Type: application/json

--- request body ---
{"handle":"qa-bf40ce34f508","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb5ee200-e659-42c8-9f4f-bcbf0dbbacb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fb5ee200-e659-42c8-9f4f-bcbf0dbbacb9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3a658ecc-9711-4090-abff-1ecb090aaabf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a658ecc-9711-4090-abff-1ecb090aaabf
Content-Type: application/json

--- response: 204 in 69 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3a658ecc-9711-4090-abff-1ecb090aaabf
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
correlation: qa-a94c4a10-daec-480c-ae51-44fb98ee5553

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a94c4a10-daec-480c-ae51-44fb98ee5553
Content-Type: application/json

--- request body ---
{"handle":"qa-4e7949b7cf93","password":"****"}

--- response: 401 in 53 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a94c4a10-daec-480c-ae51-44fb98ee5553
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a94c4a10-daec-480c-ae51-44fb98ee5553"}
```
