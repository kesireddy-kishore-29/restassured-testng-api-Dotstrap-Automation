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
| 1 | `POST /v1/accounts` | 201 | 51 | `qa-3d936f9d-90c6-490a-b33d-cc383dc380b6` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-0984ca1c-6421-46af-b31e-1cec77ae2201` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-af7ac797-5f7c-4800-b967-c2e9409f6a00` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-8fd27145-2c6e-4094-8c00-05b6a29d9aee` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 9 | `qa-d55889ae-68f4-4e1e-b92d-6aa58a2a50c0` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-074e0e5b-6195-4241-b21f-e74f552656d1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-87407e15-2164-4f28-bb6e-13fa99328667` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-618ce202-82af-4dba-ade5-0ae42a366976` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-66524ec9-4a26-46af-9c08-33384144869a` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-3529c61c-fccb-4854-8061-bc4947fac57b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3d936f9d-90c6-490a-b33d-cc383dc380b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d936f9d-90c6-490a-b33d-cc383dc380b6
Content-Type: application/json

--- request body ---
{"handle":"qa-9695b379e54e","displayName":"QA 9695b379e54e","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d936f9d-90c6-490a-b33d-cc383dc380b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 8
Location: /v1/accounts/qa-9695b379e54e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_946b62ff-5cca-4cf0-87c0-679561edf7ae","handle":"qa-9695b379e54e","displayName":"QA 9695b379e54e","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.388278792Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0984ca1c-6421-46af-b31e-1cec77ae2201

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0984ca1c-6421-46af-b31e-1cec77ae2201
Content-Type: application/json

--- request body ---
{"handle":"qa-97e56a5848d4","displayName":"QA 97e56a5848d4","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-0984ca1c-6421-46af-b31e-1cec77ae2201
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 8
Location: /v1/accounts/qa-97e56a5848d4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_36963b26-ae4f-4e25-a44e-cc97ad2d299c","handle":"qa-97e56a5848d4","displayName":"QA 97e56a5848d4","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.441163341Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-af7ac797-5f7c-4800-b967-c2e9409f6a00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af7ac797-5f7c-4800-b967-c2e9409f6a00
Content-Type: application/json

--- request body ---
{"handle":"qa-9695b379e54e","password":"****"}

--- response: 200 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-af7ac797-5f7c-4800-b967-c2e9409f6a00
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_946b62ff-5cca-4cf0-87c0-679561edf7ae"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8fd27145-2c6e-4094-8c00-05b6a29d9aee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fd27145-2c6e-4094-8c00-05b6a29d9aee
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-97e56a5848d4","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-8fd27145-2c6e-4094-8c00-05b6a29d9aee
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
Location: /v1/conversations/cnv_3cb369b1-f176-42c6-b594-7d6cf9d08778
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3cb369b1-f176-42c6-b594-7d6cf9d08778","subject":"Error contract","status":"open","region":"eu","participants":["qa-9695b379e54e","qa-97e56a5848d4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.500275312Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-9695b379e54e
correlation: qa-d55889ae-68f4-4e1e-b92d-6aa58a2a50c0

--- request headers ---
Accept: application/json
X-Fault-Key: 5e471c10-9a37-446a-86b0-95cdc2817402
X-Fault: unavailable-once
X-Correlation-Id: qa-d55889ae-68f4-4e1e-b92d-6aa58a2a50c0
Content-Type: application/json

--- response: 503 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d55889ae-68f4-4e1e-b92d-6aa58a2a50c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-9695b379e54e","correlationId":"qa-d55889ae-68f4-4e1e-b92d-6aa58a2a50c0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-074e0e5b-6195-4241-b21f-e74f552656d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-074e0e5b-6195-4241-b21f-e74f552656d1
Content-Type: application/json

--- request body ---
{"handle":"qa-97e56a5848d4","password":"****"}

--- response: 200 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-074e0e5b-6195-4241-b21f-e74f552656d1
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_36963b26-ae4f-4e25-a44e-cc97ad2d299c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-87407e15-2164-4f28-bb6e-13fa99328667

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87407e15-2164-4f28-bb6e-13fa99328667
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-87407e15-2164-4f28-bb6e-13fa99328667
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
correlation: qa-618ce202-82af-4dba-ade5-0ae42a366976

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-618ce202-82af-4dba-ade5-0ae42a366976
Content-Type: application/json

--- request body ---
{"handle":"qa-97e56a5848d4","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-618ce202-82af-4dba-ade5-0ae42a366976
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-618ce202-82af-4dba-ade5-0ae42a366976"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-66524ec9-4a26-46af-9c08-33384144869a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66524ec9-4a26-46af-9c08-33384144869a
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-66524ec9-4a26-46af-9c08-33384144869a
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
correlation: qa-3529c61c-fccb-4854-8061-bc4947fac57b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3529c61c-fccb-4854-8061-bc4947fac57b
Content-Type: application/json

--- request body ---
{"handle":"qa-9695b379e54e","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3529c61c-fccb-4854-8061-bc4947fac57b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3529c61c-fccb-4854-8061-bc4947fac57b"}
```
