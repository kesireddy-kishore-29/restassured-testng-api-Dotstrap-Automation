# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 538 | `qa-529017e4-3f49-4ff2-8ef4-a9c62a6e1e83` |
| 2 | `POST /v1/accounts` | 201 | 101 | `qa-bee1f38c-d0f2-4fb2-ad38-a930530b92b6` |
| 3 | `POST /v1/auth/token` | 200 | 65 | `qa-e84c0ef9-53b6-47ab-9032-36f702e939cc` |
| 4 | `POST /v1/conversations` | 201 | 51 | `qa-43d5ce9e-49fa-4e8d-9f81-e801b16e5b40` |
| 5 | `POST /v1/auth/token` | 503 | 24 | `qa-0ea483e6-d86c-4e25-8160-6508142e8afb` |
| 6 | `POST /v1/auth/token` | 200 | 59 | `qa-c140d19c-bd5f-4c72-8369-d11bdb97b99f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-7d93b224-9b4d-4a8e-a546-2439aab0d0e1` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-a3d775d0-7acd-40e1-90ce-3233ab6919a8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-7a91047f-bebe-49ca-894e-8bd53317e621` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-87e03273-7d2f-4690-bc2a-0f136c6ccf81` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-529017e4-3f49-4ff2-8ef4-a9c62a6e1e83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-529017e4-3f49-4ff2-8ef4-a9c62a6e1e83
Content-Type: application/json

--- request body ---
{"handle":"qa-77c750918d59","displayName":"QA 77c750918d59","password":"****","region":"eu"}

--- response: 201 in 538 ms ---
Date: Thu, 17 Dec 2026 08:35:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-529017e4-3f49-4ff2-8ef4-a9c62a6e1e83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-77c750918d59
X-Served-Region: eu
Content-Length: 181

{"id":"acc_33ee62a3-5699-4e1a-9d57-b884d2b2a494","handle":"qa-77c750918d59","displayName":"QA 77c750918d59","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.039595813Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bee1f38c-d0f2-4fb2-ad38-a930530b92b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bee1f38c-d0f2-4fb2-ad38-a930530b92b6
Content-Type: application/json

--- request body ---
{"handle":"qa-cd31760ee047","displayName":"QA cd31760ee047","password":"****","region":"eu"}

--- response: 201 in 101 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-bee1f38c-d0f2-4fb2-ad38-a930530b92b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-cd31760ee047
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5463595b-956a-4f7f-bd4a-7b018eb924fe","handle":"qa-cd31760ee047","displayName":"QA cd31760ee047","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.819179955Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e84c0ef9-53b6-47ab-9032-36f702e939cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e84c0ef9-53b6-47ab-9032-36f702e939cc
Content-Type: application/json

--- request body ---
{"handle":"qa-77c750918d59","password":"****"}

--- response: 200 in 65 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-e84c0ef9-53b6-47ab-9032-36f702e939cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_33ee62a3-5699-4e1a-9d57-b884d2b2a494"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-43d5ce9e-49fa-4e8d-9f81-e801b16e5b40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43d5ce9e-49fa-4e8d-9f81-e801b16e5b40
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cd31760ee047","subject":"Error contract","message":"Hi"}

--- response: 201 in 51 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-43d5ce9e-49fa-4e8d-9f81-e801b16e5b40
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
Location: /v1/conversations/cnv_3046a683-eb6b-4f1c-b099-621d21e24a9a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3046a683-eb6b-4f1c-b099-621d21e24a9a","subject":"Error contract","status":"open","region":"eu","participants":["qa-77c750918d59","qa-cd31760ee047"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:57.050924673Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-0ea483e6-d86c-4e25-8160-6508142e8afb

--- request headers ---
Accept: application/json
X-Fault-Key: 7efb6f54-8d90-4d91-b754-13fdf5fe804a
X-Fault: unavailable-once
X-Correlation-Id: qa-0ea483e6-d86c-4e25-8160-6508142e8afb
Content-Type: application/json

--- request body ---
{"handle":"qa-77c750918d59","password":"****"}

--- response: 503 in 24 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ea483e6-d86c-4e25-8160-6508142e8afb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-0ea483e6-d86c-4e25-8160-6508142e8afb"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c140d19c-bd5f-4c72-8369-d11bdb97b99f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c140d19c-bd5f-4c72-8369-d11bdb97b99f
Content-Type: application/json

--- request body ---
{"handle":"qa-cd31760ee047","password":"****"}

--- response: 200 in 59 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-c140d19c-bd5f-4c72-8369-d11bdb97b99f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5463595b-956a-4f7f-bd4a-7b018eb924fe"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7d93b224-9b4d-4a8e-a546-2439aab0d0e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d93b224-9b4d-4a8e-a546-2439aab0d0e1
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7d93b224-9b4d-4a8e-a546-2439aab0d0e1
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
correlation: qa-a3d775d0-7acd-40e1-90ce-3233ab6919a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3d775d0-7acd-40e1-90ce-3233ab6919a8
Content-Type: application/json

--- request body ---
{"handle":"qa-cd31760ee047","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3d775d0-7acd-40e1-90ce-3233ab6919a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a3d775d0-7acd-40e1-90ce-3233ab6919a8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7a91047f-bebe-49ca-894e-8bd53317e621

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a91047f-bebe-49ca-894e-8bd53317e621
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7a91047f-bebe-49ca-894e-8bd53317e621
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
correlation: qa-87e03273-7d2f-4690-bc2a-0f136c6ccf81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87e03273-7d2f-4690-bc2a-0f136c6ccf81
Content-Type: application/json

--- request body ---
{"handle":"qa-77c750918d59","password":"****"}

--- response: 401 in 23 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87e03273-7d2f-4690-bc2a-0f136c6ccf81
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-87e03273-7d2f-4690-bc2a-0f136c6ccf81"}
```
