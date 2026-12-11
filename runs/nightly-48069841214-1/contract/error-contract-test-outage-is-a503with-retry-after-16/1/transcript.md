# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-619e7414-f421-4d42-b5ae-454da5fa334c` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-d1cf1195-7de2-44f5-a626-37fb81c28e52` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-26b0fcc4-55f3-41fe-8034-ae6506785c51` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-c2013887-9836-4076-9045-aa3b58e7ebf6` |
| 5 | `GET /v1/admin/stats` | 503 | 17 | `qa-f57e7dbd-6b6c-4b0b-b805-6f365c336d5e` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-bf43f28e-3d50-4c22-903e-795508b1a15b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-b15f5a0d-dff5-46d1-9997-71a7d179e31d` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-14576e30-6549-45f5-80d7-3eed0f4fdcfc` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-0ecc59f5-8aa6-4de7-9c5f-1dedbdcc9377` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-29d26ab0-dd53-41aa-bfe0-16e27df2184a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-619e7414-f421-4d42-b5ae-454da5fa334c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-619e7414-f421-4d42-b5ae-454da5fa334c
Content-Type: application/json

--- request body ---
{"handle":"qa-34897f3e110a","displayName":"QA 34897f3e110a","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-619e7414-f421-4d42-b5ae-454da5fa334c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 6
Location: /v1/accounts/qa-34897f3e110a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_825114d1-783f-4ac9-8e15-108b6a1dcdd0","handle":"qa-34897f3e110a","displayName":"QA 34897f3e110a","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.780442692Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d1cf1195-7de2-44f5-a626-37fb81c28e52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1cf1195-7de2-44f5-a626-37fb81c28e52
Content-Type: application/json

--- request body ---
{"handle":"qa-96f15e69ba6e","displayName":"QA 96f15e69ba6e","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1cf1195-7de2-44f5-a626-37fb81c28e52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 6
Location: /v1/accounts/qa-96f15e69ba6e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e42c0706-d75c-4fcc-9613-50a7a3f73fc4","handle":"qa-96f15e69ba6e","displayName":"QA 96f15e69ba6e","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.827067927Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-26b0fcc4-55f3-41fe-8034-ae6506785c51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26b0fcc4-55f3-41fe-8034-ae6506785c51
Content-Type: application/json

--- request body ---
{"handle":"qa-34897f3e110a","password":"****"}

--- response: 200 in 29 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-26b0fcc4-55f3-41fe-8034-ae6506785c51
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_825114d1-783f-4ac9-8e15-108b6a1dcdd0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c2013887-9836-4076-9045-aa3b58e7ebf6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2013887-9836-4076-9045-aa3b58e7ebf6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-96f15e69ba6e","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2013887-9836-4076-9045-aa3b58e7ebf6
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
Location: /v1/conversations/cnv_a3fa49ef-d09a-4210-a445-03ffaa39b049
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a3fa49ef-d09a-4210-a445-03ffaa39b049","subject":"Error contract","status":"open","region":"eu","participants":["qa-34897f3e110a","qa-96f15e69ba6e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.907190528Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-f57e7dbd-6b6c-4b0b-b805-6f365c336d5e

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 0ff8d979-296a-4dec-9ad9-0823dfc1b8e8
X-Correlation-Id: qa-f57e7dbd-6b6c-4b0b-b805-6f365c336d5e
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f57e7dbd-6b6c-4b0b-b805-6f365c336d5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-f57e7dbd-6b6c-4b0b-b805-6f365c336d5e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bf43f28e-3d50-4c22-903e-795508b1a15b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf43f28e-3d50-4c22-903e-795508b1a15b
Content-Type: application/json

--- request body ---
{"handle":"qa-96f15e69ba6e","password":"****"}

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf43f28e-3d50-4c22-903e-795508b1a15b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e42c0706-d75c-4fcc-9613-50a7a3f73fc4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b15f5a0d-dff5-46d1-9997-71a7d179e31d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b15f5a0d-dff5-46d1-9997-71a7d179e31d
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b15f5a0d-dff5-46d1-9997-71a7d179e31d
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
correlation: qa-14576e30-6549-45f5-80d7-3eed0f4fdcfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14576e30-6549-45f5-80d7-3eed0f4fdcfc
Content-Type: application/json

--- request body ---
{"handle":"qa-96f15e69ba6e","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14576e30-6549-45f5-80d7-3eed0f4fdcfc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-14576e30-6549-45f5-80d7-3eed0f4fdcfc"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0ecc59f5-8aa6-4de7-9c5f-1dedbdcc9377

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ecc59f5-8aa6-4de7-9c5f-1dedbdcc9377
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0ecc59f5-8aa6-4de7-9c5f-1dedbdcc9377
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
correlation: qa-29d26ab0-dd53-41aa-bfe0-16e27df2184a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29d26ab0-dd53-41aa-bfe0-16e27df2184a
Content-Type: application/json

--- request body ---
{"handle":"qa-34897f3e110a","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-29d26ab0-dd53-41aa-bfe0-16e27df2184a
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-29d26ab0-dd53-41aa-bfe0-16e27df2184a"}
```
