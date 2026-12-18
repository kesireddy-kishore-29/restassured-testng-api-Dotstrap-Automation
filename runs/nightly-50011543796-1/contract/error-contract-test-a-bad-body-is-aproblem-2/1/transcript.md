# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 544 | `qa-aaa851eb-10ad-40b1-9679-d3c1b5349586` |
| 2 | `POST /v1/accounts` | 201 | 99 | `qa-8c500a00-38da-4735-b9c9-fe5fd85a3627` |
| 3 | `POST /v1/auth/token` | 200 | 101 | `qa-f2a31cf2-2461-4801-8286-5b936f9ce24e` |
| 4 | `POST /v1/conversations` | 201 | 71 | `qa-72e948c7-a7c8-40aa-9793-4afbefc4ad93` |
| 5 | `POST /v1/auth/token` | 422 | 85 | `qa-d0691c37-2e5f-4979-b0cc-2f2fea18ca6e` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-8b19999b-2602-45c9-a675-59c7c0d9506f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-20986600-15bc-4688-9f7c-c63a458c40e4` |
| 8 | `POST /v1/auth/token` | 401 | 34 | `qa-1e28f75f-f22e-4967-b73a-57608c0b6fe7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-491e5f71-51a1-4c88-9089-425e73191dc5` |
| 10 | `POST /v1/auth/token` | 401 | 35 | `qa-59609909-5804-4401-8d78-ebf56d2f3994` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-aaa851eb-10ad-40b1-9679-d3c1b5349586

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aaa851eb-10ad-40b1-9679-d3c1b5349586
Content-Type: application/json

--- request body ---
{"handle":"qa-32094f9ca407","displayName":"QA 32094f9ca407","password":"****","region":"eu"}

--- response: 201 in 544 ms ---
Date: Thu, 17 Dec 2026 08:35:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-aaa851eb-10ad-40b1-9679-d3c1b5349586
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-32094f9ca407
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c5612348-de47-4811-a46e-becde42b153a","handle":"qa-32094f9ca407","displayName":"QA 32094f9ca407","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.115283265Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8c500a00-38da-4735-b9c9-fe5fd85a3627

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c500a00-38da-4735-b9c9-fe5fd85a3627
Content-Type: application/json

--- request body ---
{"handle":"qa-bc451702aa9b","displayName":"QA bc451702aa9b","password":"****","region":"eu"}

--- response: 201 in 99 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c500a00-38da-4735-b9c9-fe5fd85a3627
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-bc451702aa9b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2461c85a-adc3-4eea-b1b1-6fbc8554cb1e","handle":"qa-bc451702aa9b","displayName":"QA bc451702aa9b","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.820476492Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f2a31cf2-2461-4801-8286-5b936f9ce24e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2a31cf2-2461-4801-8286-5b936f9ce24e
Content-Type: application/json

--- request body ---
{"handle":"qa-32094f9ca407","password":"****"}

--- response: 200 in 101 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2a31cf2-2461-4801-8286-5b936f9ce24e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c5612348-de47-4811-a46e-becde42b153a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-72e948c7-a7c8-40aa-9793-4afbefc4ad93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72e948c7-a7c8-40aa-9793-4afbefc4ad93
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bc451702aa9b","subject":"Error contract","message":"Hi"}

--- response: 201 in 71 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-72e948c7-a7c8-40aa-9793-4afbefc4ad93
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
Location: /v1/conversations/cnv_1edd0d53-74be-4ec3-be2f-db0eb496ee2a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1edd0d53-74be-4ec3-be2f-db0eb496ee2a","subject":"Error contract","status":"open","region":"eu","participants":["qa-32094f9ca407","qa-bc451702aa9b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:57.046084600Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-d0691c37-2e5f-4979-b0cc-2f2fea18ca6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0691c37-2e5f-4979-b0cc-2f2fea18ca6e
Content-Type: application/json

--- request body ---
{"handle":"qa-32094f9ca407","password":"****","ttlSeconds":0}

--- response: 422 in 85 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d0691c37-2e5f-4979-b0cc-2f2fea18ca6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 9
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-d0691c37-2e5f-4979-b0cc-2f2fea18ca6e","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8b19999b-2602-45c9-a675-59c7c0d9506f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b19999b-2602-45c9-a675-59c7c0d9506f
Content-Type: application/json

--- request body ---
{"handle":"qa-bc451702aa9b","password":"****"}

--- response: 200 in 40 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b19999b-2602-45c9-a675-59c7c0d9506f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2461c85a-adc3-4eea-b1b1-6fbc8554cb1e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-20986600-15bc-4688-9f7c-c63a458c40e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20986600-15bc-4688-9f7c-c63a458c40e4
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-20986600-15bc-4688-9f7c-c63a458c40e4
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
correlation: qa-1e28f75f-f22e-4967-b73a-57608c0b6fe7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e28f75f-f22e-4967-b73a-57608c0b6fe7
Content-Type: application/json

--- request body ---
{"handle":"qa-bc451702aa9b","password":"****"}

--- response: 401 in 34 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e28f75f-f22e-4967-b73a-57608c0b6fe7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1e28f75f-f22e-4967-b73a-57608c0b6fe7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-491e5f71-51a1-4c88-9089-425e73191dc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-491e5f71-51a1-4c88-9089-425e73191dc5
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-491e5f71-51a1-4c88-9089-425e73191dc5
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
correlation: qa-59609909-5804-4401-8d78-ebf56d2f3994

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59609909-5804-4401-8d78-ebf56d2f3994
Content-Type: application/json

--- request body ---
{"handle":"qa-32094f9ca407","password":"****"}

--- response: 401 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-59609909-5804-4401-8d78-ebf56d2f3994
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-59609909-5804-4401-8d78-ebf56d2f3994"}
```
