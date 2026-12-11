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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-570151e6-c521-4c7f-8064-37b0d78b5741` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-5b8ab87d-2a4a-473b-be18-7962d9fdd01f` |
| 3 | `POST /v1/auth/token` | 200 | 11 | `qa-6ae4a441-0d1c-4652-af91-b13d6ef8a985` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-600e85e9-9c56-44e6-8f09-1eb1fa8402cc` |
| 5 | `POST /v1/credits/purchases` | 422 | 12 | `qa-9bbab96a-5b8c-4d20-b06b-2a8d398a035a` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-e8efcea0-66a9-4849-ba21-eebef1040ba4` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-e2314a64-5d19-4667-a571-80d275f4564c` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-df9238bd-3a48-4d07-b2b2-af446e14718c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-6c238f16-e8b9-4702-829f-9990aa5d6b10` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-614c42a5-fe66-49c2-93a1-4cfd5fca6baa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-570151e6-c521-4c7f-8064-37b0d78b5741

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-570151e6-c521-4c7f-8064-37b0d78b5741
Content-Type: application/json

--- request body ---
{"handle":"qa-f02d690111bb","displayName":"QA f02d690111bb","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-570151e6-c521-4c7f-8064-37b0d78b5741
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 7
Location: /v1/accounts/qa-f02d690111bb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_70e13567-0d2a-483f-905d-3289a0ecb60d","handle":"qa-f02d690111bb","displayName":"QA f02d690111bb","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.884665918Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5b8ab87d-2a4a-473b-be18-7962d9fdd01f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b8ab87d-2a4a-473b-be18-7962d9fdd01f
Content-Type: application/json

--- request body ---
{"handle":"qa-6c2924e164cc","displayName":"QA 6c2924e164cc","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b8ab87d-2a4a-473b-be18-7962d9fdd01f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 7
Location: /v1/accounts/qa-6c2924e164cc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b66c4bd5-ca18-43c1-b763-afb722d47d9f","handle":"qa-6c2924e164cc","displayName":"QA 6c2924e164cc","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.919767635Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6ae4a441-0d1c-4652-af91-b13d6ef8a985

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ae4a441-0d1c-4652-af91-b13d6ef8a985
Content-Type: application/json

--- request body ---
{"handle":"qa-f02d690111bb","password":"****"}

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ae4a441-0d1c-4652-af91-b13d6ef8a985
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_70e13567-0d2a-483f-905d-3289a0ecb60d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-600e85e9-9c56-44e6-8f09-1eb1fa8402cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-600e85e9-9c56-44e6-8f09-1eb1fa8402cc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6c2924e164cc","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-600e85e9-9c56-44e6-8f09-1eb1fa8402cc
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
Location: /v1/conversations/cnv_fc2be79a-946d-467d-b0be-e167bbd84c15
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fc2be79a-946d-467d-b0be-e167bbd84c15","subject":"Error contract","status":"open","region":"eu","participants":["qa-f02d690111bb","qa-6c2924e164cc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.951201748Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9bbab96a-5b8c-4d20-b06b-2a8d398a035a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7740e0105a8941639971c80905c60abf
X-Correlation-Id: qa-9bbab96a-5b8c-4d20-b06b-2a8d398a035a
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9bbab96a-5b8c-4d20-b06b-2a8d398a035a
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-9bbab96a-5b8c-4d20-b06b-2a8d398a035a","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e8efcea0-66a9-4849-ba21-eebef1040ba4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8efcea0-66a9-4849-ba21-eebef1040ba4
Content-Type: application/json

--- request body ---
{"handle":"qa-6c2924e164cc","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8efcea0-66a9-4849-ba21-eebef1040ba4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b66c4bd5-ca18-43c1-b763-afb722d47d9f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e2314a64-5d19-4667-a571-80d275f4564c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2314a64-5d19-4667-a571-80d275f4564c
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e2314a64-5d19-4667-a571-80d275f4564c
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
correlation: qa-df9238bd-3a48-4d07-b2b2-af446e14718c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df9238bd-3a48-4d07-b2b2-af446e14718c
Content-Type: application/json

--- request body ---
{"handle":"qa-6c2924e164cc","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df9238bd-3a48-4d07-b2b2-af446e14718c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-df9238bd-3a48-4d07-b2b2-af446e14718c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6c238f16-e8b9-4702-829f-9990aa5d6b10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c238f16-e8b9-4702-829f-9990aa5d6b10
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6c238f16-e8b9-4702-829f-9990aa5d6b10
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
correlation: qa-614c42a5-fe66-49c2-93a1-4cfd5fca6baa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-614c42a5-fe66-49c2-93a1-4cfd5fca6baa
Content-Type: application/json

--- request body ---
{"handle":"qa-f02d690111bb","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-614c42a5-fe66-49c2-93a1-4cfd5fca6baa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-614c42a5-fe66-49c2-93a1-4cfd5fca6baa"}
```
