# Transcript: Every operation answers an outage with a 503 problem and Retry-After [DELETE /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[4]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-189ad888-6760-4d78-b4e6-c075c9e2a94c` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-6a4ece8b-a6b3-4ee8-903d-b9dafea3a7c1` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-7849c96f-7059-4077-9c80-f177488a42c6` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-0d000517-cec8-479d-916d-0d519ea4d536` |
| 5 | `DELETE /v1/accounts/me` | 503 | 25 | `qa-c7011413-a08b-48ad-aa6d-01de612f9407` |
| 6 | `POST /v1/auth/token` | 200 | 49 | `qa-67c8a6bb-eaa3-42b0-ad2e-286037ef5af6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-20ce2e80-edce-4147-bde5-67762545f74c` |
| 8 | `POST /v1/auth/token` | 401 | 3 | `qa-00d0d8e3-5075-4639-ae56-d994df91495e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-a82b3290-29c2-44d0-af02-574c6d8575b1` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-f111b9d5-8f16-45eb-95f9-3854666c1618` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-189ad888-6760-4d78-b4e6-c075c9e2a94c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-189ad888-6760-4d78-b4e6-c075c9e2a94c
Content-Type: application/json

--- request body ---
{"handle":"qa-05c8edf40885","displayName":"QA 05c8edf40885","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-189ad888-6760-4d78-b4e6-c075c9e2a94c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 9
Location: /v1/accounts/qa-05c8edf40885
X-Served-Region: eu
Content-Length: 181

{"id":"acc_979dc208-c2f6-49aa-b77f-00b4f18a38cc","handle":"qa-05c8edf40885","displayName":"QA 05c8edf40885","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.480577718Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6a4ece8b-a6b3-4ee8-903d-b9dafea3a7c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a4ece8b-a6b3-4ee8-903d-b9dafea3a7c1
Content-Type: application/json

--- request body ---
{"handle":"qa-b349011ebe67","displayName":"QA b349011ebe67","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a4ece8b-a6b3-4ee8-903d-b9dafea3a7c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 9
Location: /v1/accounts/qa-b349011ebe67
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e9932d8a-b498-4b6c-8667-3144250383d1","handle":"qa-b349011ebe67","displayName":"QA b349011ebe67","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.521899544Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7849c96f-7059-4077-9c80-f177488a42c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7849c96f-7059-4077-9c80-f177488a42c6
Content-Type: application/json

--- request body ---
{"handle":"qa-05c8edf40885","password":"****"}

--- response: 200 in 32 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-7849c96f-7059-4077-9c80-f177488a42c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_979dc208-c2f6-49aa-b77f-00b4f18a38cc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0d000517-cec8-479d-916d-0d519ea4d536

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d000517-cec8-479d-916d-0d519ea4d536
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b349011ebe67","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d000517-cec8-479d-916d-0d519ea4d536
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
Location: /v1/conversations/cnv_43c9c291-8035-4966-b22a-87b28744af7c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_43c9c291-8035-4966-b22a-87b28744af7c","subject":"Error contract","status":"open","region":"eu","participants":["qa-05c8edf40885","qa-b349011ebe67"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:59.596089048Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c7011413-a08b-48ad-aa6d-01de612f9407

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: cee1b48f-0fc2-4319-b393-831c8ab4e82b
X-Correlation-Id: qa-c7011413-a08b-48ad-aa6d-01de612f9407
Content-Type: application/json

--- response: 503 in 25 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c7011413-a08b-48ad-aa6d-01de612f9407
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-c7011413-a08b-48ad-aa6d-01de612f9407"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-67c8a6bb-eaa3-42b0-ad2e-286037ef5af6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67c8a6bb-eaa3-42b0-ad2e-286037ef5af6
Content-Type: application/json

--- request body ---
{"handle":"qa-b349011ebe67","password":"****"}

--- response: 200 in 49 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-67c8a6bb-eaa3-42b0-ad2e-286037ef5af6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e9932d8a-b498-4b6c-8667-3144250383d1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-20ce2e80-edce-4147-bde5-67762545f74c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20ce2e80-edce-4147-bde5-67762545f74c
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-20ce2e80-edce-4147-bde5-67762545f74c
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
correlation: qa-00d0d8e3-5075-4639-ae56-d994df91495e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00d0d8e3-5075-4639-ae56-d994df91495e
Content-Type: application/json

--- request body ---
{"handle":"qa-b349011ebe67","password":"****"}

--- response: 401 in 3 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-00d0d8e3-5075-4639-ae56-d994df91495e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-00d0d8e3-5075-4639-ae56-d994df91495e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a82b3290-29c2-44d0-af02-574c6d8575b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a82b3290-29c2-44d0-af02-574c6d8575b1
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a82b3290-29c2-44d0-af02-574c6d8575b1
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
correlation: qa-f111b9d5-8f16-45eb-95f9-3854666c1618

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f111b9d5-8f16-45eb-95f9-3854666c1618
Content-Type: application/json

--- request body ---
{"handle":"qa-05c8edf40885","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f111b9d5-8f16-45eb-95f9-3854666c1618
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f111b9d5-8f16-45eb-95f9-3854666c1618"}
```
