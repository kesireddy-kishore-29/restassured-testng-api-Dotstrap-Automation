# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-ad261898-5a0d-4074-a6d6-9613d15049c7` |
| 2 | `POST /v1/accounts` | 201 | 55 | `qa-a5abf54c-0699-4ef3-9a1a-123f9d0a2960` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-b038247e-1b52-4e49-9320-5e33d031ec2e` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-cf87a2d4-7fa8-4298-bfb9-c45161e0227f` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 29 | `qa-43ef3c10-ea6a-4515-ab3e-be055e9aebc5` |
| 6 | `POST /v1/auth/token` | 200 | 63 | `qa-e684e545-a727-4fa2-bb84-f69f52519872` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-bd6571f2-8987-454d-8e18-3da5c7a5cc4c` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-3018f6bb-a6c0-4ac0-8188-67c7df68f0fd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 38 | `qa-453137b9-52a2-4996-ac88-bc8c13ba140d` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-94e2065e-fca2-4378-8149-4be2769b7c47` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ad261898-5a0d-4074-a6d6-9613d15049c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad261898-5a0d-4074-a6d6-9613d15049c7
Content-Type: application/json

--- request body ---
{"handle":"qa-34d0ed8c957b","displayName":"QA 34d0ed8c957b","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad261898-5a0d-4074-a6d6-9613d15049c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 7
Location: /v1/accounts/qa-34d0ed8c957b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_49eebc0b-743a-4272-9cb9-6856e4630f22","handle":"qa-34d0ed8c957b","displayName":"QA 34d0ed8c957b","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.610202904Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a5abf54c-0699-4ef3-9a1a-123f9d0a2960

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5abf54c-0699-4ef3-9a1a-123f9d0a2960
Content-Type: application/json

--- request body ---
{"handle":"qa-8683092e666b","displayName":"QA 8683092e666b","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5abf54c-0699-4ef3-9a1a-123f9d0a2960
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 7
Location: /v1/accounts/qa-8683092e666b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cd771948-ef74-413e-a073-d7103077d00c","handle":"qa-8683092e666b","displayName":"QA 8683092e666b","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.698457509Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b038247e-1b52-4e49-9320-5e33d031ec2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b038247e-1b52-4e49-9320-5e33d031ec2e
Content-Type: application/json

--- request body ---
{"handle":"qa-34d0ed8c957b","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-b038247e-1b52-4e49-9320-5e33d031ec2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_49eebc0b-743a-4272-9cb9-6856e4630f22"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cf87a2d4-7fa8-4298-bfb9-c45161e0227f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf87a2d4-7fa8-4298-bfb9-c45161e0227f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8683092e666b","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf87a2d4-7fa8-4298-bfb9-c45161e0227f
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
Location: /v1/conversations/cnv_22991331-179d-49d7-abe5-c0ea0210d06e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_22991331-179d-49d7-abe5-c0ea0210d06e","subject":"Error contract","status":"open","region":"eu","participants":["qa-34d0ed8c957b","qa-8683092e666b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:54.792739432Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-34d0ed8c957b
correlation: qa-43ef3c10-ea6a-4515-ab3e-be055e9aebc5

--- request headers ---
Accept: application/json
X-Fault-Key: 5f5949eb-3c62-4e8d-9938-1b54fcbbc182
X-Fault: unavailable-once
X-Correlation-Id: qa-43ef3c10-ea6a-4515-ab3e-be055e9aebc5
Content-Type: application/json

--- response: 503 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-43ef3c10-ea6a-4515-ab3e-be055e9aebc5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-34d0ed8c957b","correlationId":"qa-43ef3c10-ea6a-4515-ab3e-be055e9aebc5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e684e545-a727-4fa2-bb84-f69f52519872

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e684e545-a727-4fa2-bb84-f69f52519872
Content-Type: application/json

--- request body ---
{"handle":"qa-8683092e666b","password":"****"}

--- response: 200 in 63 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-e684e545-a727-4fa2-bb84-f69f52519872
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cd771948-ef74-413e-a073-d7103077d00c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bd6571f2-8987-454d-8e18-3da5c7a5cc4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd6571f2-8987-454d-8e18-3da5c7a5cc4c
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bd6571f2-8987-454d-8e18-3da5c7a5cc4c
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
correlation: qa-3018f6bb-a6c0-4ac0-8188-67c7df68f0fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3018f6bb-a6c0-4ac0-8188-67c7df68f0fd
Content-Type: application/json

--- request body ---
{"handle":"qa-8683092e666b","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3018f6bb-a6c0-4ac0-8188-67c7df68f0fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3018f6bb-a6c0-4ac0-8188-67c7df68f0fd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-453137b9-52a2-4996-ac88-bc8c13ba140d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-453137b9-52a2-4996-ac88-bc8c13ba140d
Content-Type: application/json

--- response: 204 in 38 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-453137b9-52a2-4996-ac88-bc8c13ba140d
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
correlation: qa-94e2065e-fca2-4378-8149-4be2769b7c47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94e2065e-fca2-4378-8149-4be2769b7c47
Content-Type: application/json

--- request body ---
{"handle":"qa-34d0ed8c957b","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94e2065e-fca2-4378-8149-4be2769b7c47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-94e2065e-fca2-4378-8149-4be2769b7c47"}
```
