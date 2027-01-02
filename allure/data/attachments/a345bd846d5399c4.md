# Transcript: Keys are scoped per account

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#theSameKeyFromTwoAccountsMakesTwoPurchases` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 7 | `qa-55697f82-a72b-458e-9a9a-37a73f7d60b4` |
| 2 | `POST /v1/accounts` | 201 | 9 | `qa-2050a59c-817a-43a2-8e45-38ea09e2c980` |
| 3 | `POST /v1/auth/token` | 200 | 7 | `qa-91013e1c-fa0c-4c32-be9f-ea231fd094cd` |
| 4 | `POST /v1/credits/purchases` | 201 | 4 | `qa-3ce701ee-df69-4732-b7ee-10102ec68fd6` |
| 5 | `POST /v1/auth/token` | 200 | 5 | `qa-35a5f507-5335-4cfc-9463-6276af44a477` |
| 6 | `POST /v1/credits/purchases` | 201 | 3 | `qa-7f678b26-4286-496e-a523-1200f2e9898f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-ba4e98f7-c829-4887-85a0-7397e5f98496` |
| 8 | `POST /v1/auth/token` | 401 | 3 | `qa-7048c1cc-ca4c-4e40-812c-3aadf2496989` |
| 9 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-028ba65d-2390-4c03-9349-9e0d157cc4ef` |
| 10 | `POST /v1/auth/token` | 401 | 3 | `qa-42f1f1dc-a8cb-4048-818a-3cb834218dd5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-55697f82-a72b-458e-9a9a-37a73f7d60b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55697f82-a72b-458e-9a9a-37a73f7d60b4
Content-Type: application/json

--- request body ---
{"handle":"qa-9978e51bab9d","displayName":"QA 9978e51bab9d","password":"****","region":"eu"}

--- response: 201 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-55697f82-a72b-458e-9a9a-37a73f7d60b4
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
Location: /v1/accounts/qa-9978e51bab9d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ddf5bb71-9535-440d-bae1-8fdadb4f0b07","handle":"qa-9978e51bab9d","displayName":"QA 9978e51bab9d","region":"eu","role":"user","createdAt":"2027-01-02T09:19:47.713271074Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2050a59c-817a-43a2-8e45-38ea09e2c980

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2050a59c-817a-43a2-8e45-38ea09e2c980
Content-Type: application/json

--- request body ---
{"handle":"qa-c66d5926580f","displayName":"QA c66d5926580f","password":"****","region":"us"}

--- response: 201 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-2050a59c-817a-43a2-8e45-38ea09e2c980
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-c66d5926580f
X-Served-Region: us
Content-Length: 181

{"id":"acc_f67aba37-6227-4c16-84c1-99132946570d","handle":"qa-c66d5926580f","displayName":"QA c66d5926580f","region":"us","role":"user","createdAt":"2027-01-02T09:19:47.727383861Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-91013e1c-fa0c-4c32-be9f-ea231fd094cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91013e1c-fa0c-4c32-be9f-ea231fd094cd
Content-Type: application/json

--- request body ---
{"handle":"qa-9978e51bab9d","password":"****"}

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-91013e1c-fa0c-4c32-be9f-ea231fd094cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ddf5bb71-9535-440d-bae1-8fdadb4f0b07"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3ce701ee-df69-4732-b7ee-10102ec68fd6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-61ac5c500e2c4b3b955519a090f3f849
X-Correlation-Id: qa-3ce701ee-df69-4732-b7ee-10102ec68fd6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ce701ee-df69-4732-b7ee-10102ec68fd6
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
Location: /v1/credits/purchases/pur_f08c108f-914c-4cf8-b6f3-512d244b46f9
Content-Length: 144

{"id":"pur_f08c108f-914c-4cf8-b6f3-512d244b46f9","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-02T09:19:47.745534102Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-35a5f507-5335-4cfc-9463-6276af44a477

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35a5f507-5335-4cfc-9463-6276af44a477
Content-Type: application/json

--- request body ---
{"handle":"qa-c66d5926580f","password":"****"}

--- response: 200 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-35a5f507-5335-4cfc-9463-6276af44a477
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f67aba37-6227-4c16-84c1-99132946570d"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7f678b26-4286-496e-a523-1200f2e9898f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-61ac5c500e2c4b3b955519a090f3f849
X-Correlation-Id: qa-7f678b26-4286-496e-a523-1200f2e9898f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 3 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f678b26-4286-496e-a523-1200f2e9898f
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_b066373e-46bb-4398-a9ad-ca3dcf7a8050
Content-Length: 144

{"id":"pur_b066373e-46bb-4398-a9ad-ca3dcf7a8050","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-02T09:19:47.762296575Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ba4e98f7-c829-4887-85a0-7397e5f98496

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba4e98f7-c829-4887-85a0-7397e5f98496
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ba4e98f7-c829-4887-85a0-7397e5f98496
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
X-Served-Region: us
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-7048c1cc-ca4c-4e40-812c-3aadf2496989

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7048c1cc-ca4c-4e40-812c-3aadf2496989
Content-Type: application/json

--- request body ---
{"handle":"qa-c66d5926580f","password":"****"}

--- response: 401 in 3 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7048c1cc-ca4c-4e40-812c-3aadf2496989
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7048c1cc-ca4c-4e40-812c-3aadf2496989"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-028ba65d-2390-4c03-9349-9e0d157cc4ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-028ba65d-2390-4c03-9349-9e0d157cc4ef
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-028ba65d-2390-4c03-9349-9e0d157cc4ef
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
correlation: qa-42f1f1dc-a8cb-4048-818a-3cb834218dd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42f1f1dc-a8cb-4048-818a-3cb834218dd5
Content-Type: application/json

--- request body ---
{"handle":"qa-9978e51bab9d","password":"****"}

--- response: 401 in 3 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-42f1f1dc-a8cb-4048-818a-3cb834218dd5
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-42f1f1dc-a8cb-4048-818a-3cb834218dd5"}
```
