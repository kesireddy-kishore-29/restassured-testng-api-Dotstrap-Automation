# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-4293a248-effa-48b6-aaf0-60dc58d95c7a` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-53494bd1-7d85-4304-b5fa-9808390fa7c8` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-faabc50e-4bfe-4579-802f-f9cb104a7535` |
| 4 | `POST /v1/conversations` | 201 | 41 | `qa-d9ffbf15-43b7-4220-a6f1-9feb85b3580c` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 24 | `qa-e701c038-e8ed-404f-9261-260f3e781f37` |
| 6 | `POST /v1/auth/token` | 200 | 55 | `qa-39c8a16c-6833-4563-a9da-49f84b0143d5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-ecf7ecea-ecf5-4111-9784-45167cfdc1f4` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-7e0be2b2-52cc-488c-9926-7277ab5f8104` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-6225b63c-2aab-4939-9461-ecf9960e10df` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-e76501cf-855f-4ea2-af29-a106235bbf47` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4293a248-effa-48b6-aaf0-60dc58d95c7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4293a248-effa-48b6-aaf0-60dc58d95c7a
Content-Type: application/json

--- request body ---
{"handle":"qa-bb0c18a76d47","displayName":"QA bb0c18a76d47","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4293a248-effa-48b6-aaf0-60dc58d95c7a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 7
Location: /v1/accounts/qa-bb0c18a76d47
X-Served-Region: eu
Content-Length: 181

{"id":"acc_99103ebb-748d-4924-a30f-dec14fb460eb","handle":"qa-bb0c18a76d47","displayName":"QA bb0c18a76d47","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.086065486Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-53494bd1-7d85-4304-b5fa-9808390fa7c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53494bd1-7d85-4304-b5fa-9808390fa7c8
Content-Type: application/json

--- request body ---
{"handle":"qa-f6e578954502","displayName":"QA f6e578954502","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-53494bd1-7d85-4304-b5fa-9808390fa7c8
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
Location: /v1/accounts/qa-f6e578954502
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cffe79eb-7ce7-4825-878f-06a7464659d1","handle":"qa-f6e578954502","displayName":"QA f6e578954502","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.139833073Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-faabc50e-4bfe-4579-802f-f9cb104a7535

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-faabc50e-4bfe-4579-802f-f9cb104a7535
Content-Type: application/json

--- request body ---
{"handle":"qa-bb0c18a76d47","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-faabc50e-4bfe-4579-802f-f9cb104a7535
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_99103ebb-748d-4924-a30f-dec14fb460eb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d9ffbf15-43b7-4220-a6f1-9feb85b3580c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9ffbf15-43b7-4220-a6f1-9feb85b3580c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f6e578954502","subject":"Error contract","message":"Hi"}

--- response: 201 in 41 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9ffbf15-43b7-4220-a6f1-9feb85b3580c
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
Location: /v1/conversations/cnv_76d9ef1f-cba8-4ef4-979a-b28e868bd9a7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_76d9ef1f-cba8-4ef4-979a-b28e868bd9a7","subject":"Error contract","status":"open","region":"eu","participants":["qa-bb0c18a76d47","qa-f6e578954502"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.229678163Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_76d9ef1f-cba8-4ef4-979a-b28e868bd9a7/read
correlation: qa-e701c038-e8ed-404f-9261-260f3e781f37

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: bec1a30c-33e1-4d10-842e-ac393b39af37
X-Correlation-Id: qa-e701c038-e8ed-404f-9261-260f3e781f37
Content-Type: application/json

--- response: 503 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e701c038-e8ed-404f-9261-260f3e781f37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_76d9ef1f-cba8-4ef4-979a-b28e868bd9a7/read","correlationId":"qa-e701c038-e8ed-404f-9261-260f3e781f37"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-39c8a16c-6833-4563-a9da-49f84b0143d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39c8a16c-6833-4563-a9da-49f84b0143d5
Content-Type: application/json

--- request body ---
{"handle":"qa-f6e578954502","password":"****"}

--- response: 200 in 55 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-39c8a16c-6833-4563-a9da-49f84b0143d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cffe79eb-7ce7-4825-878f-06a7464659d1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ecf7ecea-ecf5-4111-9784-45167cfdc1f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecf7ecea-ecf5-4111-9784-45167cfdc1f4
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ecf7ecea-ecf5-4111-9784-45167cfdc1f4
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
correlation: qa-7e0be2b2-52cc-488c-9926-7277ab5f8104

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e0be2b2-52cc-488c-9926-7277ab5f8104
Content-Type: application/json

--- request body ---
{"handle":"qa-f6e578954502","password":"****"}

--- response: 401 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7e0be2b2-52cc-488c-9926-7277ab5f8104
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7e0be2b2-52cc-488c-9926-7277ab5f8104"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6225b63c-2aab-4939-9461-ecf9960e10df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6225b63c-2aab-4939-9461-ecf9960e10df
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6225b63c-2aab-4939-9461-ecf9960e10df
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
correlation: qa-e76501cf-855f-4ea2-af29-a106235bbf47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e76501cf-855f-4ea2-af29-a106235bbf47
Content-Type: application/json

--- request body ---
{"handle":"qa-bb0c18a76d47","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e76501cf-855f-4ea2-af29-a106235bbf47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e76501cf-855f-4ea2-af29-a106235bbf47"}
```
