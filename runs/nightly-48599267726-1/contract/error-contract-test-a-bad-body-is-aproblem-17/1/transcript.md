# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-25422913-9ef3-45e7-a827-2974c7d08eb7` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-c4aebac3-c14d-426a-8449-2471e989ef6a` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-523ddf5d-9a57-4ff9-b7c8-f8f3151e2823` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-37e5d8d0-bb3f-48f1-8c19-591b48877199` |
| 5 | `POST /v1/credits/purchases` | 422 | 3 | `qa-36c50332-ca06-451d-82ce-f1bdaf9ed528` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-a98e58b9-4956-42d8-8d79-9b69579d57b2` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-e23cf72b-70e4-4343-b479-126c3d603d99` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-1e21b81e-f4ee-468e-8533-8f3e26d7cef8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-aa3c892a-649c-4ab5-9585-3a5370bf6355` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-7a425505-df44-46b3-8051-b771ba5beffc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-25422913-9ef3-45e7-a827-2974c7d08eb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25422913-9ef3-45e7-a827-2974c7d08eb7
Content-Type: application/json

--- request body ---
{"handle":"qa-4d4e8501be7c","displayName":"QA 4d4e8501be7c","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-25422913-9ef3-45e7-a827-2974c7d08eb7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 6
Location: /v1/accounts/qa-4d4e8501be7c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0bb6c205-b276-42b0-938e-36b22a2e5003","handle":"qa-4d4e8501be7c","displayName":"QA 4d4e8501be7c","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.126558960Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c4aebac3-c14d-426a-8449-2471e989ef6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4aebac3-c14d-426a-8449-2471e989ef6a
Content-Type: application/json

--- request body ---
{"handle":"qa-e191a8e90dac","displayName":"QA e191a8e90dac","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4aebac3-c14d-426a-8449-2471e989ef6a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 6
Location: /v1/accounts/qa-e191a8e90dac
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b6f1956d-2b1f-4c23-8ede-7a4a0c262b1d","handle":"qa-e191a8e90dac","displayName":"QA e191a8e90dac","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.155544853Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-523ddf5d-9a57-4ff9-b7c8-f8f3151e2823

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-523ddf5d-9a57-4ff9-b7c8-f8f3151e2823
Content-Type: application/json

--- request body ---
{"handle":"qa-4d4e8501be7c","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-523ddf5d-9a57-4ff9-b7c8-f8f3151e2823
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0bb6c205-b276-42b0-938e-36b22a2e5003"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-37e5d8d0-bb3f-48f1-8c19-591b48877199

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37e5d8d0-bb3f-48f1-8c19-591b48877199
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e191a8e90dac","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-37e5d8d0-bb3f-48f1-8c19-591b48877199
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
Location: /v1/conversations/cnv_96a84e3b-0105-4f02-aed8-f706df5f5058
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_96a84e3b-0105-4f02-aed8-f706df5f5058","subject":"Error contract","status":"open","region":"eu","participants":["qa-4d4e8501be7c","qa-e191a8e90dac"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:23.210691248Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-36c50332-ca06-451d-82ce-f1bdaf9ed528

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cdf98d160c8a488d9d7788297b0ef850
X-Correlation-Id: qa-36c50332-ca06-451d-82ce-f1bdaf9ed528
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36c50332-ca06-451d-82ce-f1bdaf9ed528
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-36c50332-ca06-451d-82ce-f1bdaf9ed528","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a98e58b9-4956-42d8-8d79-9b69579d57b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a98e58b9-4956-42d8-8d79-9b69579d57b2
Content-Type: application/json

--- request body ---
{"handle":"qa-e191a8e90dac","password":"****"}

--- response: 200 in 34 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a98e58b9-4956-42d8-8d79-9b69579d57b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b6f1956d-2b1f-4c23-8ede-7a4a0c262b1d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e23cf72b-70e4-4343-b479-126c3d603d99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e23cf72b-70e4-4343-b479-126c3d603d99
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e23cf72b-70e4-4343-b479-126c3d603d99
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
correlation: qa-1e21b81e-f4ee-468e-8533-8f3e26d7cef8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e21b81e-f4ee-468e-8533-8f3e26d7cef8
Content-Type: application/json

--- request body ---
{"handle":"qa-e191a8e90dac","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e21b81e-f4ee-468e-8533-8f3e26d7cef8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1e21b81e-f4ee-468e-8533-8f3e26d7cef8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aa3c892a-649c-4ab5-9585-3a5370bf6355

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa3c892a-649c-4ab5-9585-3a5370bf6355
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aa3c892a-649c-4ab5-9585-3a5370bf6355
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-7a425505-df44-46b3-8051-b771ba5beffc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a425505-df44-46b3-8051-b771ba5beffc
Content-Type: application/json

--- request body ---
{"handle":"qa-4d4e8501be7c","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a425505-df44-46b3-8051-b771ba5beffc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7a425505-df44-46b3-8051-b771ba5beffc"}
```
