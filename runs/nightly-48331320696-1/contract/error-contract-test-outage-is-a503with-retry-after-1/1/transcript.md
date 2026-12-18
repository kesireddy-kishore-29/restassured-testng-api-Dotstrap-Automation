# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-d394bfc2-e417-4ecc-a5e4-ed243b1fbe46` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-c25f28c0-a813-4adb-bbd2-858f3cd6b6fb` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-ad6abf66-1339-45f6-98ed-3987b08baa12` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-014ca9d3-d850-47bd-8ea6-154e7b72bfed` |
| 5 | `POST /v1/accounts` | 503 | 7 | `qa-0b5606af-ec21-4eaa-8963-75eff61e8d33` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-c878308e-e270-4e98-8d81-ffad7fa5190a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-b9d6d669-59ca-40fc-89ae-ed519c76d0cc` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-d6e82a4b-07d8-48d7-b738-c6d0d12e5229` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-ccc37443-3ec6-4bac-b1ba-a7c3209b3031` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-d5509663-ae3d-421b-bf92-e00f460ef81e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d394bfc2-e417-4ecc-a5e4-ed243b1fbe46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d394bfc2-e417-4ecc-a5e4-ed243b1fbe46
Content-Type: application/json

--- request body ---
{"handle":"qa-dfd8045e502e","displayName":"QA dfd8045e502e","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-d394bfc2-e417-4ecc-a5e4-ed243b1fbe46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Location: /v1/accounts/qa-dfd8045e502e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_98e6749b-91f0-4c7c-8abe-76020e5e0fc0","handle":"qa-dfd8045e502e","displayName":"QA dfd8045e502e","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.944097144Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c25f28c0-a813-4adb-bbd2-858f3cd6b6fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c25f28c0-a813-4adb-bbd2-858f3cd6b6fb
Content-Type: application/json

--- request body ---
{"handle":"qa-3b341509a8eb","displayName":"QA 3b341509a8eb","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c25f28c0-a813-4adb-bbd2-858f3cd6b6fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 10
Location: /v1/accounts/qa-3b341509a8eb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c942ffe4-ca57-408c-a514-c5616c6adde1","handle":"qa-3b341509a8eb","displayName":"QA 3b341509a8eb","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.002176713Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ad6abf66-1339-45f6-98ed-3987b08baa12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad6abf66-1339-45f6-98ed-3987b08baa12
Content-Type: application/json

--- request body ---
{"handle":"qa-dfd8045e502e","password":"****"}

--- response: 200 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad6abf66-1339-45f6-98ed-3987b08baa12
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_98e6749b-91f0-4c7c-8abe-76020e5e0fc0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-014ca9d3-d850-47bd-8ea6-154e7b72bfed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-014ca9d3-d850-47bd-8ea6-154e7b72bfed
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3b341509a8eb","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-014ca9d3-d850-47bd-8ea6-154e7b72bfed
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
Location: /v1/conversations/cnv_dd0f705b-2fd2-42d0-ba82-41f1e8c06176
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_dd0f705b-2fd2-42d0-ba82-41f1e8c06176","subject":"Error contract","status":"open","region":"eu","participants":["qa-dfd8045e502e","qa-3b341509a8eb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:19.080667543Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-0b5606af-ec21-4eaa-8963-75eff61e8d33

--- request headers ---
Accept: application/json
X-Fault-Key: 0b87244b-ad8d-4e0d-b460-72fbcd19e1a3
X-Fault: unavailable-once
X-Correlation-Id: qa-0b5606af-ec21-4eaa-8963-75eff61e8d33
Content-Type: application/json

--- request body ---
{"handle":"qa-282754f18812","displayName":"QA 282754f18812","password":"****","region":"eu"}

--- response: 503 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b5606af-ec21-4eaa-8963-75eff61e8d33
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-0b5606af-ec21-4eaa-8963-75eff61e8d33"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c878308e-e270-4e98-8d81-ffad7fa5190a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c878308e-e270-4e98-8d81-ffad7fa5190a
Content-Type: application/json

--- request body ---
{"handle":"qa-3b341509a8eb","password":"****"}

--- response: 200 in 39 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c878308e-e270-4e98-8d81-ffad7fa5190a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c942ffe4-ca57-408c-a514-c5616c6adde1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b9d6d669-59ca-40fc-89ae-ed519c76d0cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9d6d669-59ca-40fc-89ae-ed519c76d0cc
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b9d6d669-59ca-40fc-89ae-ed519c76d0cc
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
correlation: qa-d6e82a4b-07d8-48d7-b738-c6d0d12e5229

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6e82a4b-07d8-48d7-b738-c6d0d12e5229
Content-Type: application/json

--- request body ---
{"handle":"qa-3b341509a8eb","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d6e82a4b-07d8-48d7-b738-c6d0d12e5229
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d6e82a4b-07d8-48d7-b738-c6d0d12e5229"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ccc37443-3ec6-4bac-b1ba-a7c3209b3031

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccc37443-3ec6-4bac-b1ba-a7c3209b3031
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ccc37443-3ec6-4bac-b1ba-a7c3209b3031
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
correlation: qa-d5509663-ae3d-421b-bf92-e00f460ef81e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5509663-ae3d-421b-bf92-e00f460ef81e
Content-Type: application/json

--- request body ---
{"handle":"qa-dfd8045e502e","password":"****"}

--- response: 401 in 26 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d5509663-ae3d-421b-bf92-e00f460ef81e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d5509663-ae3d-421b-bf92-e00f460ef81e"}
```
