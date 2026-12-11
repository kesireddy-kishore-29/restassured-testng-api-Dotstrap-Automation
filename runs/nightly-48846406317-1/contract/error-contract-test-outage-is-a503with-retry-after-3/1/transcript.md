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
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-f6fb2d9b-a8d9-4b38-845a-9853b099eeda` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-7f24e50e-ded3-4419-b872-5559cbee2954` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-102e0f0d-35c9-4690-9c39-cc37cf30b6ce` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-a02d09c8-da8b-4927-ac38-0c416028603d` |
| 5 | `PATCH /v1/accounts/me` | 503 | 15 | `qa-704bb83b-96b1-4ade-aeef-efe4d7e737f4` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-99373fe2-dae3-4b6a-a65d-cd2fb6a77649` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-b1d6488a-76c9-45b4-95cb-d6963dd4db45` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-8fae9c8d-79db-4d96-a621-0a8d44dd2c79` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-526a9917-82e6-4ac2-88da-872e724e5b4e` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-8717b322-ce83-4648-b510-5cc4bad24fea` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f6fb2d9b-a8d9-4b38-845a-9853b099eeda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6fb2d9b-a8d9-4b38-845a-9853b099eeda
Content-Type: application/json

--- request body ---
{"handle":"qa-cf2cf120a234","displayName":"QA cf2cf120a234","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6fb2d9b-a8d9-4b38-845a-9853b099eeda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Location: /v1/accounts/qa-cf2cf120a234
X-Served-Region: eu
Content-Length: 181

{"id":"acc_42d5054c-6041-4874-83ad-168ce55d6c8f","handle":"qa-cf2cf120a234","displayName":"QA cf2cf120a234","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.765858488Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7f24e50e-ded3-4419-b872-5559cbee2954

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f24e50e-ded3-4419-b872-5559cbee2954
Content-Type: application/json

--- request body ---
{"handle":"qa-59d0fe4a5a17","displayName":"QA 59d0fe4a5a17","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f24e50e-ded3-4419-b872-5559cbee2954
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Location: /v1/accounts/qa-59d0fe4a5a17
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0bb17262-357e-42d9-83e8-6d6c286692df","handle":"qa-59d0fe4a5a17","displayName":"QA 59d0fe4a5a17","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.840072097Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-102e0f0d-35c9-4690-9c39-cc37cf30b6ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-102e0f0d-35c9-4690-9c39-cc37cf30b6ce
Content-Type: application/json

--- request body ---
{"handle":"qa-cf2cf120a234","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-102e0f0d-35c9-4690-9c39-cc37cf30b6ce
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_42d5054c-6041-4874-83ad-168ce55d6c8f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a02d09c8-da8b-4927-ac38-0c416028603d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a02d09c8-da8b-4927-ac38-0c416028603d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-59d0fe4a5a17","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-a02d09c8-da8b-4927-ac38-0c416028603d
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
Location: /v1/conversations/cnv_a76f5c98-38c3-4b32-97fb-811fc4da6b0b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a76f5c98-38c3-4b32-97fb-811fc4da6b0b","subject":"Error contract","status":"open","region":"eu","participants":["qa-cf2cf120a234","qa-59d0fe4a5a17"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:15.948599258Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-704bb83b-96b1-4ade-aeef-efe4d7e737f4

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: e917dc01-eb6b-498b-b45e-8293e6c86135
X-Correlation-Id: qa-704bb83b-96b1-4ade-aeef-efe4d7e737f4
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-704bb83b-96b1-4ade-aeef-efe4d7e737f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-704bb83b-96b1-4ade-aeef-efe4d7e737f4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-99373fe2-dae3-4b6a-a65d-cd2fb6a77649

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99373fe2-dae3-4b6a-a65d-cd2fb6a77649
Content-Type: application/json

--- request body ---
{"handle":"qa-59d0fe4a5a17","password":"****"}

--- response: 200 in 43 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-99373fe2-dae3-4b6a-a65d-cd2fb6a77649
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0bb17262-357e-42d9-83e8-6d6c286692df"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b1d6488a-76c9-45b4-95cb-d6963dd4db45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1d6488a-76c9-45b4-95cb-d6963dd4db45
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b1d6488a-76c9-45b4-95cb-d6963dd4db45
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
correlation: qa-8fae9c8d-79db-4d96-a621-0a8d44dd2c79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fae9c8d-79db-4d96-a621-0a8d44dd2c79
Content-Type: application/json

--- request body ---
{"handle":"qa-59d0fe4a5a17","password":"****"}

--- response: 401 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8fae9c8d-79db-4d96-a621-0a8d44dd2c79
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8fae9c8d-79db-4d96-a621-0a8d44dd2c79"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-526a9917-82e6-4ac2-88da-872e724e5b4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-526a9917-82e6-4ac2-88da-872e724e5b4e
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-526a9917-82e6-4ac2-88da-872e724e5b4e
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
correlation: qa-8717b322-ce83-4648-b510-5cc4bad24fea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8717b322-ce83-4648-b510-5cc4bad24fea
Content-Type: application/json

--- request body ---
{"handle":"qa-cf2cf120a234","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8717b322-ce83-4648-b510-5cc4bad24fea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8717b322-ce83-4648-b510-5cc4bad24fea"}
```
