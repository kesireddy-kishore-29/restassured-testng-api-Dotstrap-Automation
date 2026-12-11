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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-a36348e8-ecf4-4df7-98bb-c43ade681348` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-12f49263-8042-4a12-9ab2-181a160b74ae` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-29c06e31-4b23-42ff-a114-2a54bf36d5f1` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-f49f8a08-068d-4034-bec7-a2a8a4270ec4` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 13 | `qa-f12a5470-04c5-40ff-b31d-53c01f4d8b57` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-b2e7d9da-ee15-45d1-94d6-e0300b6b29c6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-761c66e3-e6d0-4d4f-8451-262fb5b7abaa` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-51baa7a6-77c2-4275-9951-c5ae5440cb73` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-d487f48f-16ef-4664-b1fe-5cf749dab135` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-ee000692-866b-4385-be32-449ebe5721af` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a36348e8-ecf4-4df7-98bb-c43ade681348

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a36348e8-ecf4-4df7-98bb-c43ade681348
Content-Type: application/json

--- request body ---
{"handle":"qa-80674981cdaf","displayName":"QA 80674981cdaf","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-a36348e8-ecf4-4df7-98bb-c43ade681348
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 8
Location: /v1/accounts/qa-80674981cdaf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f6a127b8-6d1b-4dd9-80d2-ad1d6e819c10","handle":"qa-80674981cdaf","displayName":"QA 80674981cdaf","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.055987872Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-12f49263-8042-4a12-9ab2-181a160b74ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12f49263-8042-4a12-9ab2-181a160b74ae
Content-Type: application/json

--- request body ---
{"handle":"qa-a8a05b8ad869","displayName":"QA a8a05b8ad869","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-12f49263-8042-4a12-9ab2-181a160b74ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 8
Location: /v1/accounts/qa-a8a05b8ad869
X-Served-Region: eu
Content-Length: 181

{"id":"acc_86cf54bd-8030-48b6-8df8-33a62a7240f2","handle":"qa-a8a05b8ad869","displayName":"QA a8a05b8ad869","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.100278078Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-29c06e31-4b23-42ff-a114-2a54bf36d5f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29c06e31-4b23-42ff-a114-2a54bf36d5f1
Content-Type: application/json

--- request body ---
{"handle":"qa-80674981cdaf","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-29c06e31-4b23-42ff-a114-2a54bf36d5f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f6a127b8-6d1b-4dd9-80d2-ad1d6e819c10"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f49f8a08-068d-4034-bec7-a2a8a4270ec4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f49f8a08-068d-4034-bec7-a2a8a4270ec4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a8a05b8ad869","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-f49f8a08-068d-4034-bec7-a2a8a4270ec4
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
Location: /v1/conversations/cnv_a0f2f199-ff80-4f40-872e-0006dd787430
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a0f2f199-ff80-4f40-872e-0006dd787430","subject":"Error contract","status":"open","region":"eu","participants":["qa-80674981cdaf","qa-a8a05b8ad869"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.166980228Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_a0f2f199-ff80-4f40-872e-0006dd787430/read
correlation: qa-f12a5470-04c5-40ff-b31d-53c01f4d8b57

--- request headers ---
Accept: application/json
X-Fault-Key: cd6572c8-3dc8-4146-9922-afc597a0f681
X-Fault: unavailable-once
X-Correlation-Id: qa-f12a5470-04c5-40ff-b31d-53c01f4d8b57
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f12a5470-04c5-40ff-b31d-53c01f4d8b57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_a0f2f199-ff80-4f40-872e-0006dd787430/read","correlationId":"qa-f12a5470-04c5-40ff-b31d-53c01f4d8b57"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b2e7d9da-ee15-45d1-94d6-e0300b6b29c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2e7d9da-ee15-45d1-94d6-e0300b6b29c6
Content-Type: application/json

--- request body ---
{"handle":"qa-a8a05b8ad869","password":"****"}

--- response: 200 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2e7d9da-ee15-45d1-94d6-e0300b6b29c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_86cf54bd-8030-48b6-8df8-33a62a7240f2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-761c66e3-e6d0-4d4f-8451-262fb5b7abaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-761c66e3-e6d0-4d4f-8451-262fb5b7abaa
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-761c66e3-e6d0-4d4f-8451-262fb5b7abaa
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
correlation: qa-51baa7a6-77c2-4275-9951-c5ae5440cb73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51baa7a6-77c2-4275-9951-c5ae5440cb73
Content-Type: application/json

--- request body ---
{"handle":"qa-a8a05b8ad869","password":"****"}

--- response: 401 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51baa7a6-77c2-4275-9951-c5ae5440cb73
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-51baa7a6-77c2-4275-9951-c5ae5440cb73"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d487f48f-16ef-4664-b1fe-5cf749dab135

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d487f48f-16ef-4664-b1fe-5cf749dab135
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d487f48f-16ef-4664-b1fe-5cf749dab135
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
correlation: qa-ee000692-866b-4385-be32-449ebe5721af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee000692-866b-4385-be32-449ebe5721af
Content-Type: application/json

--- request body ---
{"handle":"qa-80674981cdaf","password":"****"}

--- response: 401 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ee000692-866b-4385-be32-449ebe5721af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ee000692-866b-4385-be32-449ebe5721af"}
```
