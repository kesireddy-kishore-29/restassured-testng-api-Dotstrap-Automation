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
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-0bfbb8e2-da60-4aed-95c4-73de4fcd18e3` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-4856fc09-948a-4e86-85fc-e047d9ea8012` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-36fb8e1e-2e76-43f9-a091-f7362e2ffc35` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-26b0ad61-bc41-4679-89e9-fe3bc5e2a6c6` |
| 5 | `GET /v1/conversations` | 503 | 26 | `qa-eae8ce4b-aee5-4bdf-9a31-662ce5b89d5d` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-5e7af383-c390-494f-b292-0c4084176f0a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-d5d2024d-bbba-4835-858f-4cbfad5553f0` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-349c8a76-a6aa-4458-b1d8-7fe91cb10da7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-d6c8d3a7-a955-4113-be04-212af9d03e4c` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-05552e0d-0109-4c91-b127-45f7af6b408f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0bfbb8e2-da60-4aed-95c4-73de4fcd18e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bfbb8e2-da60-4aed-95c4-73de4fcd18e3
Content-Type: application/json

--- request body ---
{"handle":"qa-08b3290f08a0","displayName":"QA 08b3290f08a0","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bfbb8e2-da60-4aed-95c4-73de4fcd18e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 8
Location: /v1/accounts/qa-08b3290f08a0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fcf502af-9b6c-45c0-ac75-cf04f084b963","handle":"qa-08b3290f08a0","displayName":"QA 08b3290f08a0","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.567737889Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4856fc09-948a-4e86-85fc-e047d9ea8012

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4856fc09-948a-4e86-85fc-e047d9ea8012
Content-Type: application/json

--- request body ---
{"handle":"qa-b054f968a59a","displayName":"QA b054f968a59a","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-4856fc09-948a-4e86-85fc-e047d9ea8012
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 8
Location: /v1/accounts/qa-b054f968a59a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8ec6aad4-4eee-48f7-95d5-f9ed32be7426","handle":"qa-b054f968a59a","displayName":"QA b054f968a59a","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.613855282Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-36fb8e1e-2e76-43f9-a091-f7362e2ffc35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36fb8e1e-2e76-43f9-a091-f7362e2ffc35
Content-Type: application/json

--- request body ---
{"handle":"qa-08b3290f08a0","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-36fb8e1e-2e76-43f9-a091-f7362e2ffc35
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fcf502af-9b6c-45c0-ac75-cf04f084b963"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-26b0ad61-bc41-4679-89e9-fe3bc5e2a6c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26b0ad61-bc41-4679-89e9-fe3bc5e2a6c6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b054f968a59a","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-26b0ad61-bc41-4679-89e9-fe3bc5e2a6c6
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
Location: /v1/conversations/cnv_0cf5fbb3-19e9-4fc6-9428-ffe2cba6aecc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0cf5fbb3-19e9-4fc6-9428-ffe2cba6aecc","subject":"Error contract","status":"open","region":"eu","participants":["qa-08b3290f08a0","qa-b054f968a59a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:49.674202890Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-eae8ce4b-aee5-4bdf-9a31-662ce5b89d5d

--- request headers ---
Accept: application/json
X-Fault-Key: 83a11ecb-0aa9-4e7d-aca4-45432af5d3a3
X-Fault: unavailable-once
X-Correlation-Id: qa-eae8ce4b-aee5-4bdf-9a31-662ce5b89d5d
Content-Type: application/json

--- response: 503 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eae8ce4b-aee5-4bdf-9a31-662ce5b89d5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-eae8ce4b-aee5-4bdf-9a31-662ce5b89d5d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5e7af383-c390-494f-b292-0c4084176f0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e7af383-c390-494f-b292-0c4084176f0a
Content-Type: application/json

--- request body ---
{"handle":"qa-b054f968a59a","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e7af383-c390-494f-b292-0c4084176f0a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8ec6aad4-4eee-48f7-95d5-f9ed32be7426"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d5d2024d-bbba-4835-858f-4cbfad5553f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5d2024d-bbba-4835-858f-4cbfad5553f0
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d5d2024d-bbba-4835-858f-4cbfad5553f0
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
correlation: qa-349c8a76-a6aa-4458-b1d8-7fe91cb10da7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-349c8a76-a6aa-4458-b1d8-7fe91cb10da7
Content-Type: application/json

--- request body ---
{"handle":"qa-b054f968a59a","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-349c8a76-a6aa-4458-b1d8-7fe91cb10da7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-349c8a76-a6aa-4458-b1d8-7fe91cb10da7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d6c8d3a7-a955-4113-be04-212af9d03e4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6c8d3a7-a955-4113-be04-212af9d03e4c
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d6c8d3a7-a955-4113-be04-212af9d03e4c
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
correlation: qa-05552e0d-0109-4c91-b127-45f7af6b408f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05552e0d-0109-4c91-b127-45f7af6b408f
Content-Type: application/json

--- request body ---
{"handle":"qa-08b3290f08a0","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-05552e0d-0109-4c91-b127-45f7af6b408f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-05552e0d-0109-4c91-b127-45f7af6b408f"}
```
