# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-f0f5db14-e7a0-4873-9c13-be0215697e96` |
| 2 | `POST /v1/accounts` | 201 | 52 | `qa-c3ee9e37-b74b-4c61-a227-5fc764a29f07` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-fac91c6a-60e4-4128-ae0e-e02f745d5723` |
| 4 | `POST /v1/conversations` | 201 | 35 | `qa-009a289a-27d7-4139-aeb9-2415082b3d54` |
| 5 | `POST /v1/auth/token` | 503 | 15 | `qa-07f0c237-c564-4c67-8832-e961a119e451` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-b3795176-85e1-43c5-a476-2d678475fe64` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-48624929-80c2-4ea2-b48f-d73f35c24484` |
| 8 | `POST /v1/auth/token` | 401 | 36 | `qa-d15b46e4-4ab8-4f79-aa49-d9443d13190e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-214aa75f-194d-4183-9148-dce51a759129` |
| 10 | `POST /v1/auth/token` | 401 | 55 | `qa-d9de00e1-4ea3-461c-83c1-6ce044251968` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f0f5db14-e7a0-4873-9c13-be0215697e96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0f5db14-e7a0-4873-9c13-be0215697e96
Content-Type: application/json

--- request body ---
{"handle":"qa-5f0b72898567","displayName":"QA 5f0b72898567","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0f5db14-e7a0-4873-9c13-be0215697e96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Location: /v1/accounts/qa-5f0b72898567
X-Served-Region: eu
Content-Length: 181

{"id":"acc_103e7c9b-a795-41db-8501-0fdaf5ea5124","handle":"qa-5f0b72898567","displayName":"QA 5f0b72898567","region":"eu","role":"user","createdAt":"2026-12-01T19:31:39.990486027Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c3ee9e37-b74b-4c61-a227-5fc764a29f07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3ee9e37-b74b-4c61-a227-5fc764a29f07
Content-Type: application/json

--- request body ---
{"handle":"qa-599c54a5f146","displayName":"QA 599c54a5f146","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3ee9e37-b74b-4c61-a227-5fc764a29f07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Location: /v1/accounts/qa-599c54a5f146
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ad147395-0fd3-4bb1-8046-4123f822c613","handle":"qa-599c54a5f146","displayName":"QA 599c54a5f146","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.090337345Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fac91c6a-60e4-4128-ae0e-e02f745d5723

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fac91c6a-60e4-4128-ae0e-e02f745d5723
Content-Type: application/json

--- request body ---
{"handle":"qa-5f0b72898567","password":"****"}

--- response: 200 in 49 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-fac91c6a-60e4-4128-ae0e-e02f745d5723
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_103e7c9b-a795-41db-8501-0fdaf5ea5124"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-009a289a-27d7-4139-aeb9-2415082b3d54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-009a289a-27d7-4139-aeb9-2415082b3d54
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-599c54a5f146","subject":"Error contract","message":"Hi"}

--- response: 201 in 35 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-009a289a-27d7-4139-aeb9-2415082b3d54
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
Location: /v1/conversations/cnv_a3d4b849-5208-41ac-b743-285010a1886a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a3d4b849-5208-41ac-b743-285010a1886a","subject":"Error contract","status":"open","region":"eu","participants":["qa-5f0b72898567","qa-599c54a5f146"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:40.237421612Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-07f0c237-c564-4c67-8832-e961a119e451

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 4ee23620-7669-4cda-afd0-3325b8ea2a78
X-Correlation-Id: qa-07f0c237-c564-4c67-8832-e961a119e451
Content-Type: application/json

--- request body ---
{"handle":"qa-5f0b72898567","password":"****"}

--- response: 503 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07f0c237-c564-4c67-8832-e961a119e451
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-07f0c237-c564-4c67-8832-e961a119e451"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b3795176-85e1-43c5-a476-2d678475fe64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3795176-85e1-43c5-a476-2d678475fe64
Content-Type: application/json

--- request body ---
{"handle":"qa-599c54a5f146","password":"****"}

--- response: 200 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3795176-85e1-43c5-a476-2d678475fe64
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ad147395-0fd3-4bb1-8046-4123f822c613"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-48624929-80c2-4ea2-b48f-d73f35c24484

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48624929-80c2-4ea2-b48f-d73f35c24484
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-48624929-80c2-4ea2-b48f-d73f35c24484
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
correlation: qa-d15b46e4-4ab8-4f79-aa49-d9443d13190e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d15b46e4-4ab8-4f79-aa49-d9443d13190e
Content-Type: application/json

--- request body ---
{"handle":"qa-599c54a5f146","password":"****"}

--- response: 401 in 36 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d15b46e4-4ab8-4f79-aa49-d9443d13190e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d15b46e4-4ab8-4f79-aa49-d9443d13190e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-214aa75f-194d-4183-9148-dce51a759129

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-214aa75f-194d-4183-9148-dce51a759129
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-214aa75f-194d-4183-9148-dce51a759129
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
correlation: qa-d9de00e1-4ea3-461c-83c1-6ce044251968

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9de00e1-4ea3-461c-83c1-6ce044251968
Content-Type: application/json

--- request body ---
{"handle":"qa-5f0b72898567","password":"****"}

--- response: 401 in 55 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d9de00e1-4ea3-461c-83c1-6ce044251968
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d9de00e1-4ea3-461c-83c1-6ce044251968"}
```
