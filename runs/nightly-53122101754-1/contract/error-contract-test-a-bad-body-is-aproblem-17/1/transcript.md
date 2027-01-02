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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-daf6f3fa-6eb9-4144-8df7-4d810595ff36` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-ee2bce0e-7b32-4efb-855d-d7f7b17f8c2b` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-fe5a3b1b-5a19-4e3b-938c-1b87028efd06` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-7a582b97-fe95-467d-8226-20e200b32d52` |
| 5 | `POST /v1/credits/purchases` | 422 | 9 | `qa-0106a3bc-7630-41f5-8491-2a25790d1678` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-fe5d4812-986a-45f1-90ae-97547fd4d9da` |
| 7 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-cd64b2c1-0916-47c6-97eb-26a4f69a0969` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-ce686bac-8a8e-4440-9111-d8f6efb47f07` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-a186c215-d922-4ec4-a6af-593887247b89` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-3bf8ae98-b36c-41a1-b1c4-f3e60c763957` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-daf6f3fa-6eb9-4144-8df7-4d810595ff36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-daf6f3fa-6eb9-4144-8df7-4d810595ff36
Content-Type: application/json

--- request body ---
{"handle":"qa-a84ea6b10c76","displayName":"QA a84ea6b10c76","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-daf6f3fa-6eb9-4144-8df7-4d810595ff36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 6
Location: /v1/accounts/qa-a84ea6b10c76
X-Served-Region: eu
Content-Length: 181

{"id":"acc_831441bf-9e50-4658-bd51-307ba1d4ac76","handle":"qa-a84ea6b10c76","displayName":"QA a84ea6b10c76","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.736142578Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ee2bce0e-7b32-4efb-855d-d7f7b17f8c2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee2bce0e-7b32-4efb-855d-d7f7b17f8c2b
Content-Type: application/json

--- request body ---
{"handle":"qa-79ecbb015d0c","displayName":"QA 79ecbb015d0c","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee2bce0e-7b32-4efb-855d-d7f7b17f8c2b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 6
Location: /v1/accounts/qa-79ecbb015d0c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_85cc0dc6-5d7e-41fa-a667-e26cfe436a52","handle":"qa-79ecbb015d0c","displayName":"QA 79ecbb015d0c","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.768220139Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fe5a3b1b-5a19-4e3b-938c-1b87028efd06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe5a3b1b-5a19-4e3b-938c-1b87028efd06
Content-Type: application/json

--- request body ---
{"handle":"qa-a84ea6b10c76","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe5a3b1b-5a19-4e3b-938c-1b87028efd06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_831441bf-9e50-4658-bd51-307ba1d4ac76"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7a582b97-fe95-467d-8226-20e200b32d52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a582b97-fe95-467d-8226-20e200b32d52
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-79ecbb015d0c","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a582b97-fe95-467d-8226-20e200b32d52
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
Location: /v1/conversations/cnv_81dd2392-b80f-48a2-88ae-b170b38077e2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_81dd2392-b80f-48a2-88ae-b170b38077e2","subject":"Error contract","status":"open","region":"eu","participants":["qa-a84ea6b10c76","qa-79ecbb015d0c"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:12.820547032Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0106a3bc-7630-41f5-8491-2a25790d1678

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ccd1409e7a8d4563845f7303b743ce47
X-Correlation-Id: qa-0106a3bc-7630-41f5-8491-2a25790d1678
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0106a3bc-7630-41f5-8491-2a25790d1678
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-0106a3bc-7630-41f5-8491-2a25790d1678","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fe5d4812-986a-45f1-90ae-97547fd4d9da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe5d4812-986a-45f1-90ae-97547fd4d9da
Content-Type: application/json

--- request body ---
{"handle":"qa-79ecbb015d0c","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe5d4812-986a-45f1-90ae-97547fd4d9da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_85cc0dc6-5d7e-41fa-a667-e26cfe436a52"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cd64b2c1-0916-47c6-97eb-26a4f69a0969

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd64b2c1-0916-47c6-97eb-26a4f69a0969
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cd64b2c1-0916-47c6-97eb-26a4f69a0969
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
correlation: qa-ce686bac-8a8e-4440-9111-d8f6efb47f07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce686bac-8a8e-4440-9111-d8f6efb47f07
Content-Type: application/json

--- request body ---
{"handle":"qa-79ecbb015d0c","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce686bac-8a8e-4440-9111-d8f6efb47f07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce686bac-8a8e-4440-9111-d8f6efb47f07"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a186c215-d922-4ec4-a6af-593887247b89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a186c215-d922-4ec4-a6af-593887247b89
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a186c215-d922-4ec4-a6af-593887247b89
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
correlation: qa-3bf8ae98-b36c-41a1-b1c4-f3e60c763957

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bf8ae98-b36c-41a1-b1c4-f3e60c763957
Content-Type: application/json

--- request body ---
{"handle":"qa-a84ea6b10c76","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3bf8ae98-b36c-41a1-b1c4-f3e60c763957
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3bf8ae98-b36c-41a1-b1c4-f3e60c763957"}
```
