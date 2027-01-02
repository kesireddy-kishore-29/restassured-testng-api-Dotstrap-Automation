# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 561 | `qa-fa30998c-0e68-4e06-b4d0-fd1485bd724e` |
| 2 | `POST /v1/accounts` | 201 | 69 | `qa-2eddeaf4-18f2-48fd-a015-0173377cf7b2` |
| 3 | `POST /v1/accounts` | 201 | 50 | `qa-51c61adc-61f3-4051-82a3-c249c2ad0f1a` |
| 4 | `POST /v1/auth/token` | 200 | 42 | `qa-8d9f9567-22f6-464b-88c9-5cd1157d4a3e` |
| 5 | `POST /v1/conversations` | 201 | 19 | `qa-ccb7a671-ab6b-403e-a10b-639a3313c368` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-e10cb5aa-2e8e-4d7d-a328-c796e4c1fdab` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 17 | `qa-2ef9854e-6c38-4ab9-a8cf-4eba4f8a97eb` |
| 8 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-ea1388b2-9b22-40b4-8007-1c4883d9e944` |
| 9 | `POST /v1/auth/token` | 401 | 37 | `qa-146ba290-4cb2-4e2c-a71b-d31caaedaad5` |
| 10 | `POST /v1/auth/token` | 200 | 56 | `qa-04d18ed7-2846-4e92-8a85-94bdd243afed` |
| 11 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-56f1b1af-3ea4-43da-a64b-998d557c6761` |
| 12 | `POST /v1/auth/token` | 401 | 30 | `qa-68456eaf-b390-46b2-93be-68850c670d8c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 38 | `qa-3ab208ea-b558-4bdb-ab13-a1721360116c` |
| 14 | `POST /v1/auth/token` | 401 | 30 | `qa-c47c10f1-e8f4-40d4-9fe5-253c13bed083` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fa30998c-0e68-4e06-b4d0-fd1485bd724e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa30998c-0e68-4e06-b4d0-fd1485bd724e
Content-Type: application/json

--- request body ---
{"handle":"qa-f90fab581079","displayName":"QA f90fab581079","password":"****","region":"eu"}

--- response: 201 in 561 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa30998c-0e68-4e06-b4d0-fd1485bd724e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-f90fab581079
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d44f9aab-dcc3-4f23-afef-a5a7304bdded","handle":"qa-f90fab581079","displayName":"QA f90fab581079","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.214468625Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2eddeaf4-18f2-48fd-a015-0173377cf7b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2eddeaf4-18f2-48fd-a015-0173377cf7b2
Content-Type: application/json

--- request body ---
{"handle":"qa-0a97183dde90","displayName":"QA 0a97183dde90","password":"****","region":"eu"}

--- response: 201 in 69 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2eddeaf4-18f2-48fd-a015-0173377cf7b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-0a97183dde90
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e405a10d-4a2c-45c0-8b61-53e2cf88ce65","handle":"qa-0a97183dde90","displayName":"QA 0a97183dde90","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.666689769Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-51c61adc-61f3-4051-82a3-c249c2ad0f1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51c61adc-61f3-4051-82a3-c249c2ad0f1a
Content-Type: application/json

--- request body ---
{"handle":"qa-9e2eedd3737d","displayName":"QA 9e2eedd3737d","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-51c61adc-61f3-4051-82a3-c249c2ad0f1a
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
Location: /v1/accounts/qa-9e2eedd3737d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cbe9405a-5087-4337-9e59-56db5693f6e9","handle":"qa-9e2eedd3737d","displayName":"QA 9e2eedd3737d","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.782077074Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-8d9f9567-22f6-464b-88c9-5cd1157d4a3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d9f9567-22f6-464b-88c9-5cd1157d4a3e
Content-Type: application/json

--- request body ---
{"handle":"qa-f90fab581079","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d9f9567-22f6-464b-88c9-5cd1157d4a3e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d44f9aab-dcc3-4f23-afef-a5a7304bdded"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-ccb7a671-ab6b-403e-a10b-639a3313c368

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccb7a671-ab6b-403e-a10b-639a3313c368
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0a97183dde90","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccb7a671-ab6b-403e-a10b-639a3313c368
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
Location: /v1/conversations/cnv_20058eac-6d25-45d4-b086-eeaa2db8be6f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_20058eac-6d25-45d4-b086-eeaa2db8be6f","subject":"Error contract","status":"open","region":"eu","participants":["qa-f90fab581079","qa-0a97183dde90"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:20.897564437Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e10cb5aa-2e8e-4d7d-a328-c796e4c1fdab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e10cb5aa-2e8e-4d7d-a328-c796e4c1fdab
Content-Type: application/json

--- request body ---
{"handle":"qa-9e2eedd3737d","password":"****"}

--- response: 200 in 32 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e10cb5aa-2e8e-4d7d-a328-c796e4c1fdab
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cbe9405a-5087-4337-9e59-56db5693f6e9"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_20058eac-6d25-45d4-b086-eeaa2db8be6f/messages
correlation: qa-2ef9854e-6c38-4ab9-a8cf-4eba4f8a97eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ef9854e-6c38-4ab9-a8cf-4eba4f8a97eb
Content-Type: application/json

--- response: 403 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2ef9854e-6c38-4ab9-a8cf-4eba4f8a97eb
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_20058eac-6d25-45d4-b086-eeaa2db8be6f/messages","correlationId":"qa-2ef9854e-6c38-4ab9-a8cf-4eba4f8a97eb"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ea1388b2-9b22-40b4-8007-1c4883d9e944

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea1388b2-9b22-40b4-8007-1c4883d9e944
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ea1388b2-9b22-40b4-8007-1c4883d9e944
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-146ba290-4cb2-4e2c-a71b-d31caaedaad5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-146ba290-4cb2-4e2c-a71b-d31caaedaad5
Content-Type: application/json

--- request body ---
{"handle":"qa-9e2eedd3737d","password":"****"}

--- response: 401 in 37 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-146ba290-4cb2-4e2c-a71b-d31caaedaad5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-146ba290-4cb2-4e2c-a71b-d31caaedaad5"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-04d18ed7-2846-4e92-8a85-94bdd243afed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04d18ed7-2846-4e92-8a85-94bdd243afed
Content-Type: application/json

--- request body ---
{"handle":"qa-0a97183dde90","password":"****"}

--- response: 200 in 56 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-04d18ed7-2846-4e92-8a85-94bdd243afed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e405a10d-4a2c-45c0-8b61-53e2cf88ce65"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-56f1b1af-3ea4-43da-a64b-998d557c6761

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56f1b1af-3ea4-43da-a64b-998d557c6761
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-56f1b1af-3ea4-43da-a64b-998d557c6761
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-68456eaf-b390-46b2-93be-68850c670d8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68456eaf-b390-46b2-93be-68850c670d8c
Content-Type: application/json

--- request body ---
{"handle":"qa-0a97183dde90","password":"****"}

--- response: 401 in 30 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-68456eaf-b390-46b2-93be-68850c670d8c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-68456eaf-b390-46b2-93be-68850c670d8c"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3ab208ea-b558-4bdb-ab13-a1721360116c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ab208ea-b558-4bdb-ab13-a1721360116c
Content-Type: application/json

--- response: 204 in 38 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3ab208ea-b558-4bdb-ab13-a1721360116c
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-c47c10f1-e8f4-40d4-9fe5-253c13bed083

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c47c10f1-e8f4-40d4-9fe5-253c13bed083
Content-Type: application/json

--- request body ---
{"handle":"qa-f90fab581079","password":"****"}

--- response: 401 in 30 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c47c10f1-e8f4-40d4-9fe5-253c13bed083
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c47c10f1-e8f4-40d4-9fe5-253c13bed083"}
```
