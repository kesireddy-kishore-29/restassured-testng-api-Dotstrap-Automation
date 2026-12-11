# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-b03208e7-5575-45d5-b976-7d3bc96a6857` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-c7e446ac-1143-4a1c-86d8-a2f95844063f` |
| 3 | `POST /v1/auth/token` | 200 | 59 | `qa-8591472e-ab38-4811-8eb4-98ec7e5699b8` |
| 4 | `POST /v1/conversations` | 201 | 26 | `qa-a541c113-8c12-4831-955c-b81cc950d807` |
| 5 | `PATCH /v1/accounts/me` | 503 | 25 | `qa-0b0ff269-20e2-46db-831f-b99cd9cddaeb` |
| 6 | `POST /v1/auth/token` | 200 | 53 | `qa-7d76ab9f-e8b0-470e-8557-2775b8611f43` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-52e3907e-7422-4b64-8e6a-b642fb3eaf2c` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-be8cf0af-e3c3-44e3-be9d-21bd082cbfce` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-00d9ea2d-dde1-45c4-ac6e-469d568b4a40` |
| 10 | `POST /v1/auth/token` | 401 | 34 | `qa-72130535-bfd2-482c-9eb0-74790cfda9c1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b03208e7-5575-45d5-b976-7d3bc96a6857

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b03208e7-5575-45d5-b976-7d3bc96a6857
Content-Type: application/json

--- request body ---
{"handle":"qa-b3bc658c3289","displayName":"QA b3bc658c3289","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b03208e7-5575-45d5-b976-7d3bc96a6857
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Location: /v1/accounts/qa-b3bc658c3289
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3e07f73e-70f5-4aad-835b-9f519258dc94","handle":"qa-b3bc658c3289","displayName":"QA b3bc658c3289","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.861899949Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c7e446ac-1143-4a1c-86d8-a2f95844063f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7e446ac-1143-4a1c-86d8-a2f95844063f
Content-Type: application/json

--- request body ---
{"handle":"qa-a0b1de53a695","displayName":"QA a0b1de53a695","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7e446ac-1143-4a1c-86d8-a2f95844063f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Location: /v1/accounts/qa-a0b1de53a695
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e21edb6c-73cc-42d8-a6ed-4daee5c09954","handle":"qa-a0b1de53a695","displayName":"QA a0b1de53a695","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.917105518Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8591472e-ab38-4811-8eb4-98ec7e5699b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8591472e-ab38-4811-8eb4-98ec7e5699b8
Content-Type: application/json

--- request body ---
{"handle":"qa-b3bc658c3289","password":"****"}

--- response: 200 in 59 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-8591472e-ab38-4811-8eb4-98ec7e5699b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3e07f73e-70f5-4aad-835b-9f519258dc94"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a541c113-8c12-4831-955c-b81cc950d807

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a541c113-8c12-4831-955c-b81cc950d807
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a0b1de53a695","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-a541c113-8c12-4831-955c-b81cc950d807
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
Location: /v1/conversations/cnv_8200efe6-1f20-412c-b913-c9dea12bdb7e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8200efe6-1f20-412c-b913-c9dea12bdb7e","subject":"Error contract","status":"open","region":"eu","participants":["qa-b3bc658c3289","qa-a0b1de53a695"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:53.045534762Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-0b0ff269-20e2-46db-831f-b99cd9cddaeb

--- request headers ---
Accept: application/json
X-Fault-Key: af950541-e44d-4328-ac2d-a5212fdef498
X-Fault: unavailable-once
X-Correlation-Id: qa-0b0ff269-20e2-46db-831f-b99cd9cddaeb
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b0ff269-20e2-46db-831f-b99cd9cddaeb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-0b0ff269-20e2-46db-831f-b99cd9cddaeb"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7d76ab9f-e8b0-470e-8557-2775b8611f43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d76ab9f-e8b0-470e-8557-2775b8611f43
Content-Type: application/json

--- request body ---
{"handle":"qa-a0b1de53a695","password":"****"}

--- response: 200 in 53 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d76ab9f-e8b0-470e-8557-2775b8611f43
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e21edb6c-73cc-42d8-a6ed-4daee5c09954"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-52e3907e-7422-4b64-8e6a-b642fb3eaf2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52e3907e-7422-4b64-8e6a-b642fb3eaf2c
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-52e3907e-7422-4b64-8e6a-b642fb3eaf2c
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
correlation: qa-be8cf0af-e3c3-44e3-be9d-21bd082cbfce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be8cf0af-e3c3-44e3-be9d-21bd082cbfce
Content-Type: application/json

--- request body ---
{"handle":"qa-a0b1de53a695","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be8cf0af-e3c3-44e3-be9d-21bd082cbfce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-be8cf0af-e3c3-44e3-be9d-21bd082cbfce"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-00d9ea2d-dde1-45c4-ac6e-469d568b4a40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00d9ea2d-dde1-45c4-ac6e-469d568b4a40
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-00d9ea2d-dde1-45c4-ac6e-469d568b4a40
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
correlation: qa-72130535-bfd2-482c-9eb0-74790cfda9c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72130535-bfd2-482c-9eb0-74790cfda9c1
Content-Type: application/json

--- request body ---
{"handle":"qa-b3bc658c3289","password":"****"}

--- response: 401 in 34 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72130535-bfd2-482c-9eb0-74790cfda9c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-72130535-bfd2-482c-9eb0-74790cfda9c1"}
```
