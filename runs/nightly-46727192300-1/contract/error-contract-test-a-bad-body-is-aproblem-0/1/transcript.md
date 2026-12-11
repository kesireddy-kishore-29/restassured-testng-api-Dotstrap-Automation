# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-1f026b2f-767e-4ba9-b157-da6b2f90e3fb` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-3c7f9f71-4524-4572-8085-a0e136c635b1` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-79a63d87-a5fd-4b0a-acf7-add16d0a0505` |
| 4 | `POST /v1/conversations` | 201 | 30 | `qa-62cbdced-e607-447d-b3e9-d61e0f51466b` |
| 5 | `POST /v1/auth/token` | 400 | 9 | `qa-edc85a7b-2f69-4e52-bf10-6ce2dec2b2cc` |
| 6 | `POST /v1/auth/token` | 200 | 58 | `qa-53117e23-6d38-4da7-8fa1-cd7f5d8f2a98` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-2dde0dbd-f6ed-4c14-bc07-6e01ab4f2c69` |
| 8 | `POST /v1/auth/token` | 401 | 43 | `qa-7ba545a6-6f31-4e5e-a50c-c2d178301061` |
| 9 | `DELETE /v1/accounts/me` | 204 | 49 | `qa-1fd27519-f714-4dfd-8acf-8847a0b41c0f` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-bdf5bfb1-7a70-4e73-b824-55c1bd3795e7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1f026b2f-767e-4ba9-b157-da6b2f90e3fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f026b2f-767e-4ba9-b157-da6b2f90e3fb
Content-Type: application/json

--- request body ---
{"handle":"qa-8a380913542e","displayName":"QA 8a380913542e","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f026b2f-767e-4ba9-b157-da6b2f90e3fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-8a380913542e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_46abb21d-3d1b-457d-931c-4278f466a154","handle":"qa-8a380913542e","displayName":"QA 8a380913542e","region":"eu","role":"user","createdAt":"2026-12-01T19:31:39.979753860Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3c7f9f71-4524-4572-8085-a0e136c635b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c7f9f71-4524-4572-8085-a0e136c635b1
Content-Type: application/json

--- request body ---
{"handle":"qa-696d5c63acaf","displayName":"QA 696d5c63acaf","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c7f9f71-4524-4572-8085-a0e136c635b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 9
Location: /v1/accounts/qa-696d5c63acaf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bce3a0a8-e2d9-49db-b03a-cbf8edd17ceb","handle":"qa-696d5c63acaf","displayName":"QA 696d5c63acaf","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.051530577Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-79a63d87-a5fd-4b0a-acf7-add16d0a0505

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79a63d87-a5fd-4b0a-acf7-add16d0a0505
Content-Type: application/json

--- request body ---
{"handle":"qa-8a380913542e","password":"****"}

--- response: 200 in 29 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-79a63d87-a5fd-4b0a-acf7-add16d0a0505
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_46abb21d-3d1b-457d-931c-4278f466a154"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-62cbdced-e607-447d-b3e9-d61e0f51466b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62cbdced-e607-447d-b3e9-d61e0f51466b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-696d5c63acaf","subject":"Error contract","message":"Hi"}

--- response: 201 in 30 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-62cbdced-e607-447d-b3e9-d61e0f51466b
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
Location: /v1/conversations/cnv_bdf884f4-4059-48e6-92cc-321e1cb90d9d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bdf884f4-4059-48e6-92cc-321e1cb90d9d","subject":"Error contract","status":"open","region":"eu","participants":["qa-8a380913542e","qa-696d5c63acaf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:40.160885611Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-edc85a7b-2f69-4e52-bf10-6ce2dec2b2cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edc85a7b-2f69-4e52-bf10-6ce2dec2b2cc
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-edc85a7b-2f69-4e52-bf10-6ce2dec2b2cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-edc85a7b-2f69-4e52-bf10-6ce2dec2b2cc"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-53117e23-6d38-4da7-8fa1-cd7f5d8f2a98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53117e23-6d38-4da7-8fa1-cd7f5d8f2a98
Content-Type: application/json

--- request body ---
{"handle":"qa-696d5c63acaf","password":"****"}

--- response: 200 in 58 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-53117e23-6d38-4da7-8fa1-cd7f5d8f2a98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bce3a0a8-e2d9-49db-b03a-cbf8edd17ceb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2dde0dbd-f6ed-4c14-bc07-6e01ab4f2c69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dde0dbd-f6ed-4c14-bc07-6e01ab4f2c69
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2dde0dbd-f6ed-4c14-bc07-6e01ab4f2c69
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
correlation: qa-7ba545a6-6f31-4e5e-a50c-c2d178301061

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ba545a6-6f31-4e5e-a50c-c2d178301061
Content-Type: application/json

--- request body ---
{"handle":"qa-696d5c63acaf","password":"****"}

--- response: 401 in 43 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ba545a6-6f31-4e5e-a50c-c2d178301061
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7ba545a6-6f31-4e5e-a50c-c2d178301061"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1fd27519-f714-4dfd-8acf-8847a0b41c0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fd27519-f714-4dfd-8acf-8847a0b41c0f
Content-Type: application/json

--- response: 204 in 49 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1fd27519-f714-4dfd-8acf-8847a0b41c0f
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
correlation: qa-bdf5bfb1-7a70-4e73-b824-55c1bd3795e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdf5bfb1-7a70-4e73-b824-55c1bd3795e7
Content-Type: application/json

--- request body ---
{"handle":"qa-8a380913542e","password":"****"}

--- response: 401 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bdf5bfb1-7a70-4e73-b824-55c1bd3795e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bdf5bfb1-7a70-4e73-b824-55c1bd3795e7"}
```
