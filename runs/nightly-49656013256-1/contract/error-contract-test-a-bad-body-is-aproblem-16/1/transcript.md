# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-087cd002-ce3e-472c-a160-2d31b0f1f462` |
| 2 | `POST /v1/accounts` | 201 | 52 | `qa-d05e5214-de80-4366-a5fb-1e192079e8c0` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-d0c19d13-0439-4718-be67-805d8f36b5d7` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-bdbf065c-8679-4586-a868-fa92e218faf3` |
| 5 | `POST /v1/credits/purchases` | 415 | 10 | `qa-47a748e6-6aba-4df7-976e-1bd17488c792` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-9650887f-5d23-48cc-a503-683dc9110d2a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-c8280d4e-4d99-42eb-bac4-d34c99772e2f` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-0b278759-837c-433e-a0f8-5b7b9d28ad2f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-a40c17d8-7427-428b-8203-68b16abbae13` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-55e143b0-1810-405d-a808-e044749cfc13` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-087cd002-ce3e-472c-a160-2d31b0f1f462

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-087cd002-ce3e-472c-a160-2d31b0f1f462
Content-Type: application/json

--- request body ---
{"handle":"qa-2cb57e4c408d","displayName":"QA 2cb57e4c408d","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-087cd002-ce3e-472c-a160-2d31b0f1f462
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 6
Location: /v1/accounts/qa-2cb57e4c408d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d6b62e1d-c894-42bf-9891-97f88da66481","handle":"qa-2cb57e4c408d","displayName":"QA 2cb57e4c408d","region":"eu","role":"user","createdAt":"2026-12-15T21:50:33.102281670Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d05e5214-de80-4366-a5fb-1e192079e8c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d05e5214-de80-4366-a5fb-1e192079e8c0
Content-Type: application/json

--- request body ---
{"handle":"qa-4ab12851f6ed","displayName":"QA 4ab12851f6ed","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-d05e5214-de80-4366-a5fb-1e192079e8c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 6
Location: /v1/accounts/qa-4ab12851f6ed
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0dc31cb1-8a53-46ac-8d71-00380508e455","handle":"qa-4ab12851f6ed","displayName":"QA 4ab12851f6ed","region":"eu","role":"user","createdAt":"2026-12-15T21:50:33.187892122Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d0c19d13-0439-4718-be67-805d8f36b5d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0c19d13-0439-4718-be67-805d8f36b5d7
Content-Type: application/json

--- request body ---
{"handle":"qa-2cb57e4c408d","password":"****"}

--- response: 200 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0c19d13-0439-4718-be67-805d8f36b5d7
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d6b62e1d-c894-42bf-9891-97f88da66481"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bdbf065c-8679-4586-a868-fa92e218faf3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdbf065c-8679-4586-a868-fa92e218faf3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4ab12851f6ed","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdbf065c-8679-4586-a868-fa92e218faf3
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
Location: /v1/conversations/cnv_8d04bd6c-eb75-46bd-8f24-230715ca32e7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8d04bd6c-eb75-46bd-8f24-230715ca32e7","subject":"Error contract","status":"open","region":"eu","participants":["qa-2cb57e4c408d","qa-4ab12851f6ed"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:33.235220822Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-47a748e6-6aba-4df7-976e-1bd17488c792

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8eb7ee9ebaea4f99a6ca59d8a916b2ba
X-Correlation-Id: qa-47a748e6-6aba-4df7-976e-1bd17488c792
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-47a748e6-6aba-4df7-976e-1bd17488c792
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-47a748e6-6aba-4df7-976e-1bd17488c792"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9650887f-5d23-48cc-a503-683dc9110d2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9650887f-5d23-48cc-a503-683dc9110d2a
Content-Type: application/json

--- request body ---
{"handle":"qa-4ab12851f6ed","password":"****"}

--- response: 200 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-9650887f-5d23-48cc-a503-683dc9110d2a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0dc31cb1-8a53-46ac-8d71-00380508e455"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c8280d4e-4d99-42eb-bac4-d34c99772e2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8280d4e-4d99-42eb-bac4-d34c99772e2f
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c8280d4e-4d99-42eb-bac4-d34c99772e2f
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
correlation: qa-0b278759-837c-433e-a0f8-5b7b9d28ad2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b278759-837c-433e-a0f8-5b7b9d28ad2f
Content-Type: application/json

--- request body ---
{"handle":"qa-4ab12851f6ed","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b278759-837c-433e-a0f8-5b7b9d28ad2f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0b278759-837c-433e-a0f8-5b7b9d28ad2f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a40c17d8-7427-428b-8203-68b16abbae13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a40c17d8-7427-428b-8203-68b16abbae13
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a40c17d8-7427-428b-8203-68b16abbae13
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
correlation: qa-55e143b0-1810-405d-a808-e044749cfc13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55e143b0-1810-405d-a808-e044749cfc13
Content-Type: application/json

--- request body ---
{"handle":"qa-2cb57e4c408d","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55e143b0-1810-405d-a808-e044749cfc13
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-55e143b0-1810-405d-a808-e044749cfc13"}
```
