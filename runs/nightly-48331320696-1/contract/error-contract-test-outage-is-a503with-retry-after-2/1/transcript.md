# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-3e279caa-3aee-47a0-8243-ecb89b2349ba` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-35a86046-7f55-4445-847c-a2b131b5d5c7` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-a53a88be-db3e-4d67-b0c1-f32fd5876b7c` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-5213b3cf-0dd8-4967-9c6c-e4d30e3a8f02` |
| 5 | `GET /v1/accounts/me` | 503 | 14 | `qa-8964ffb7-76be-4d36-864d-fbdd37f9a741` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-f4ba56d1-3b55-49b7-9afd-1037c5267743` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-ada00205-4c52-4acd-89a3-4ebe9617ffd6` |
| 8 | `POST /v1/auth/token` | 401 | 39 | `qa-a1f7ce68-ce3b-4741-82cb-4595ff68c7d7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-fd2796ca-2bf5-467c-9517-e8fb9c332acb` |
| 10 | `POST /v1/auth/token` | 401 | 35 | `qa-20a0c2d8-641b-40e6-b427-df7b711b6e36` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3e279caa-3aee-47a0-8243-ecb89b2349ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e279caa-3aee-47a0-8243-ecb89b2349ba
Content-Type: application/json

--- request body ---
{"handle":"qa-a15cffedc03c","displayName":"QA a15cffedc03c","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e279caa-3aee-47a0-8243-ecb89b2349ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Location: /v1/accounts/qa-a15cffedc03c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_90774ce3-0662-4735-b13f-f3453b2a2c89","handle":"qa-a15cffedc03c","displayName":"QA a15cffedc03c","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.946450694Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-35a86046-7f55-4445-847c-a2b131b5d5c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35a86046-7f55-4445-847c-a2b131b5d5c7
Content-Type: application/json

--- request body ---
{"handle":"qa-adab66ca4052","displayName":"QA adab66ca4052","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-35a86046-7f55-4445-847c-a2b131b5d5c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Location: /v1/accounts/qa-adab66ca4052
X-Served-Region: eu
Content-Length: 181

{"id":"acc_33455909-caba-422e-9a9c-31d93ca8ccbe","handle":"qa-adab66ca4052","displayName":"QA adab66ca4052","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.986315806Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a53a88be-db3e-4d67-b0c1-f32fd5876b7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a53a88be-db3e-4d67-b0c1-f32fd5876b7c
Content-Type: application/json

--- request body ---
{"handle":"qa-a15cffedc03c","password":"****"}

--- response: 200 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a53a88be-db3e-4d67-b0c1-f32fd5876b7c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_90774ce3-0662-4735-b13f-f3453b2a2c89"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5213b3cf-0dd8-4967-9c6c-e4d30e3a8f02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5213b3cf-0dd8-4967-9c6c-e4d30e3a8f02
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-adab66ca4052","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5213b3cf-0dd8-4967-9c6c-e4d30e3a8f02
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
Location: /v1/conversations/cnv_ffba130e-b023-44b2-b93a-4bf75ca443e7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ffba130e-b023-44b2-b93a-4bf75ca443e7","subject":"Error contract","status":"open","region":"eu","participants":["qa-a15cffedc03c","qa-adab66ca4052"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:19.067478796Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-8964ffb7-76be-4d36-864d-fbdd37f9a741

--- request headers ---
Accept: application/json
X-Fault-Key: 53000dea-8a51-4df7-ba44-e5f1e6bb2e76
X-Fault: unavailable-once
X-Correlation-Id: qa-8964ffb7-76be-4d36-864d-fbdd37f9a741
Content-Type: application/json

--- response: 503 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8964ffb7-76be-4d36-864d-fbdd37f9a741
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-8964ffb7-76be-4d36-864d-fbdd37f9a741"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f4ba56d1-3b55-49b7-9afd-1037c5267743

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4ba56d1-3b55-49b7-9afd-1037c5267743
Content-Type: application/json

--- request body ---
{"handle":"qa-adab66ca4052","password":"****"}

--- response: 200 in 39 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4ba56d1-3b55-49b7-9afd-1037c5267743
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_33455909-caba-422e-9a9c-31d93ca8ccbe"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ada00205-4c52-4acd-89a3-4ebe9617ffd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ada00205-4c52-4acd-89a3-4ebe9617ffd6
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ada00205-4c52-4acd-89a3-4ebe9617ffd6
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
correlation: qa-a1f7ce68-ce3b-4741-82cb-4595ff68c7d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1f7ce68-ce3b-4741-82cb-4595ff68c7d7
Content-Type: application/json

--- request body ---
{"handle":"qa-adab66ca4052","password":"****"}

--- response: 401 in 39 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a1f7ce68-ce3b-4741-82cb-4595ff68c7d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a1f7ce68-ce3b-4741-82cb-4595ff68c7d7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fd2796ca-2bf5-467c-9517-e8fb9c332acb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd2796ca-2bf5-467c-9517-e8fb9c332acb
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fd2796ca-2bf5-467c-9517-e8fb9c332acb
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
correlation: qa-20a0c2d8-641b-40e6-b427-df7b711b6e36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20a0c2d8-641b-40e6-b427-df7b711b6e36
Content-Type: application/json

--- request body ---
{"handle":"qa-a15cffedc03c","password":"****"}

--- response: 401 in 35 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-20a0c2d8-641b-40e6-b427-df7b711b6e36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-20a0c2d8-641b-40e6-b427-df7b711b6e36"}
```
