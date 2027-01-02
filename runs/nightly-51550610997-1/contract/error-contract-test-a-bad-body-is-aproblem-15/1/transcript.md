# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[15]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-2963992e-92aa-4b6b-b36f-2dff67ca3204` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-025f7a82-7b25-4209-96a8-672c5768f395` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-55edc58a-13c5-484c-b322-cc63d5da4922` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-75aa2dcf-a52c-4eb8-b2e1-eba1d723fa57` |
| 5 | `POST /v1/credits/purchases` | 400 | 18 | `qa-88ae0f47-a788-4853-ae33-2f42e9ff8ab2` |
| 6 | `POST /v1/auth/token` | 200 | 76 | `qa-9aa7eb2e-3473-4c7f-978c-0beb2294898b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-3b0ab2cd-7358-4907-bde8-840549d59014` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-be56b8e5-3440-4180-8486-72546ae9136c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-432ab782-4a03-43ee-9ec5-22489ed8531f` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-847638dc-4da5-4c1e-ba1c-4cd20cd7646b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2963992e-92aa-4b6b-b36f-2dff67ca3204

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2963992e-92aa-4b6b-b36f-2dff67ca3204
Content-Type: application/json

--- request body ---
{"handle":"qa-08f75caa994f","displayName":"QA 08f75caa994f","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2963992e-92aa-4b6b-b36f-2dff67ca3204
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 7
Location: /v1/accounts/qa-08f75caa994f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_26ed4547-1006-4d12-879c-8cb974ce5776","handle":"qa-08f75caa994f","displayName":"QA 08f75caa994f","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.907315340Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-025f7a82-7b25-4209-96a8-672c5768f395

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-025f7a82-7b25-4209-96a8-672c5768f395
Content-Type: application/json

--- request body ---
{"handle":"qa-7962cc9e314b","displayName":"QA 7962cc9e314b","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-025f7a82-7b25-4209-96a8-672c5768f395
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 7
Location: /v1/accounts/qa-7962cc9e314b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e727258a-0ce0-484c-a957-18a94120bff6","handle":"qa-7962cc9e314b","displayName":"QA 7962cc9e314b","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.957663203Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-55edc58a-13c5-484c-b322-cc63d5da4922

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55edc58a-13c5-484c-b322-cc63d5da4922
Content-Type: application/json

--- request body ---
{"handle":"qa-08f75caa994f","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-55edc58a-13c5-484c-b322-cc63d5da4922
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_26ed4547-1006-4d12-879c-8cb974ce5776"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-75aa2dcf-a52c-4eb8-b2e1-eba1d723fa57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75aa2dcf-a52c-4eb8-b2e1-eba1d723fa57
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7962cc9e314b","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-75aa2dcf-a52c-4eb8-b2e1-eba1d723fa57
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
Location: /v1/conversations/cnv_a70d5f30-0857-4e09-bfae-9f37232f9bf6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a70d5f30-0857-4e09-bfae-9f37232f9bf6","subject":"Error contract","status":"open","region":"eu","participants":["qa-08f75caa994f","qa-7962cc9e314b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:21.012957968Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-88ae0f47-a788-4853-ae33-2f42e9ff8ab2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2a2dc0d456d24e77ad264512b0ba80fa
X-Correlation-Id: qa-88ae0f47-a788-4853-ae33-2f42e9ff8ab2
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88ae0f47-a788-4853-ae33-2f42e9ff8ab2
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
Content-Length: 262

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-88ae0f47-a788-4853-ae33-2f42e9ff8ab2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9aa7eb2e-3473-4c7f-978c-0beb2294898b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9aa7eb2e-3473-4c7f-978c-0beb2294898b
Content-Type: application/json

--- request body ---
{"handle":"qa-7962cc9e314b","password":"****"}

--- response: 200 in 76 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-9aa7eb2e-3473-4c7f-978c-0beb2294898b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e727258a-0ce0-484c-a957-18a94120bff6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3b0ab2cd-7358-4907-bde8-840549d59014

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b0ab2cd-7358-4907-bde8-840549d59014
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3b0ab2cd-7358-4907-bde8-840549d59014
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
correlation: qa-be56b8e5-3440-4180-8486-72546ae9136c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be56b8e5-3440-4180-8486-72546ae9136c
Content-Type: application/json

--- request body ---
{"handle":"qa-7962cc9e314b","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be56b8e5-3440-4180-8486-72546ae9136c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-be56b8e5-3440-4180-8486-72546ae9136c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-432ab782-4a03-43ee-9ec5-22489ed8531f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-432ab782-4a03-43ee-9ec5-22489ed8531f
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-432ab782-4a03-43ee-9ec5-22489ed8531f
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
correlation: qa-847638dc-4da5-4c1e-ba1c-4cd20cd7646b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-847638dc-4da5-4c1e-ba1c-4cd20cd7646b
Content-Type: application/json

--- request body ---
{"handle":"qa-08f75caa994f","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-847638dc-4da5-4c1e-ba1c-4cd20cd7646b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-847638dc-4da5-4c1e-ba1c-4cd20cd7646b"}
```
