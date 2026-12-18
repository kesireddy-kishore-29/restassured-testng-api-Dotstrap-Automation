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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-3588e17e-0d4e-4b7d-b72d-d19439fabec2` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-540511c9-aed5-4eb2-91a7-ac274e81f25a` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-f2c63320-357c-424d-b458-b72b506ea8ed` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-4e2d50c3-9703-497d-84a6-9d9b7d25f896` |
| 5 | `DELETE /v1/accounts/me` | 503 | 11 | `qa-b78178e4-776f-4d55-9165-5516ba950ddf` |
| 6 | `POST /v1/auth/token` | 200 | 45 | `qa-7b4d48b9-c07a-485c-a9c0-8d63a465814c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-a84b8f36-0e88-481a-a4b3-f9d18b509f36` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-b06e68fe-09da-467d-9434-112bfdd5d756` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-d65555f7-b710-491a-8a24-d3e71402c2ed` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-ed9e9bf1-61ef-4d32-acd9-61fb9ad2f68c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3588e17e-0d4e-4b7d-b72d-d19439fabec2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3588e17e-0d4e-4b7d-b72d-d19439fabec2
Content-Type: application/json

--- request body ---
{"handle":"qa-370851675356","displayName":"QA 370851675356","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-3588e17e-0d4e-4b7d-b72d-d19439fabec2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 7
Location: /v1/accounts/qa-370851675356
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8b58f4b9-922c-4794-8945-334caf568bde","handle":"qa-370851675356","displayName":"QA 370851675356","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.468508113Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-540511c9-aed5-4eb2-91a7-ac274e81f25a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-540511c9-aed5-4eb2-91a7-ac274e81f25a
Content-Type: application/json

--- request body ---
{"handle":"qa-eba4b007e12e","displayName":"QA eba4b007e12e","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-540511c9-aed5-4eb2-91a7-ac274e81f25a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 7
Location: /v1/accounts/qa-eba4b007e12e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_39a712e1-b1f8-4c3b-9d82-488daa6da99a","handle":"qa-eba4b007e12e","displayName":"QA eba4b007e12e","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.542681645Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f2c63320-357c-424d-b458-b72b506ea8ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2c63320-357c-424d-b458-b72b506ea8ed
Content-Type: application/json

--- request body ---
{"handle":"qa-370851675356","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2c63320-357c-424d-b458-b72b506ea8ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8b58f4b9-922c-4794-8945-334caf568bde"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4e2d50c3-9703-497d-84a6-9d9b7d25f896

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e2d50c3-9703-497d-84a6-9d9b7d25f896
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-eba4b007e12e","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e2d50c3-9703-497d-84a6-9d9b7d25f896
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
Location: /v1/conversations/cnv_4bc99e7b-9f2f-4dae-a661-580f5400ffca
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4bc99e7b-9f2f-4dae-a661-580f5400ffca","subject":"Error contract","status":"open","region":"eu","participants":["qa-370851675356","qa-eba4b007e12e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:21.645304258Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b78178e4-776f-4d55-9165-5516ba950ddf

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 1458192e-5a12-40f5-af56-fc8f3e7e3fa1
X-Correlation-Id: qa-b78178e4-776f-4d55-9165-5516ba950ddf
Content-Type: application/json

--- response: 503 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b78178e4-776f-4d55-9165-5516ba950ddf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-b78178e4-776f-4d55-9165-5516ba950ddf"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7b4d48b9-c07a-485c-a9c0-8d63a465814c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b4d48b9-c07a-485c-a9c0-8d63a465814c
Content-Type: application/json

--- request body ---
{"handle":"qa-eba4b007e12e","password":"****"}

--- response: 200 in 45 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b4d48b9-c07a-485c-a9c0-8d63a465814c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_39a712e1-b1f8-4c3b-9d82-488daa6da99a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a84b8f36-0e88-481a-a4b3-f9d18b509f36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a84b8f36-0e88-481a-a4b3-f9d18b509f36
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a84b8f36-0e88-481a-a4b3-f9d18b509f36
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
correlation: qa-b06e68fe-09da-467d-9434-112bfdd5d756

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b06e68fe-09da-467d-9434-112bfdd5d756
Content-Type: application/json

--- request body ---
{"handle":"qa-eba4b007e12e","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b06e68fe-09da-467d-9434-112bfdd5d756
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b06e68fe-09da-467d-9434-112bfdd5d756"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d65555f7-b710-491a-8a24-d3e71402c2ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d65555f7-b710-491a-8a24-d3e71402c2ed
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d65555f7-b710-491a-8a24-d3e71402c2ed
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
correlation: qa-ed9e9bf1-61ef-4d32-acd9-61fb9ad2f68c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed9e9bf1-61ef-4d32-acd9-61fb9ad2f68c
Content-Type: application/json

--- request body ---
{"handle":"qa-370851675356","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed9e9bf1-61ef-4d32-acd9-61fb9ad2f68c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ed9e9bf1-61ef-4d32-acd9-61fb9ad2f68c"}
```
