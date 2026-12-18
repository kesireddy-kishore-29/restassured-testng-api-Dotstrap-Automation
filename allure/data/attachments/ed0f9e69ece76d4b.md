# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-48dfdd75-c96d-44f1-9c82-1e330b3d2746` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-9ee57e31-01f4-4092-ac84-36148bdb2c33` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-ff18ad98-1551-46a8-9f4b-e596748a42cf` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-03b0a820-6fb7-402f-8b3d-105b0cd4c0f4` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 23 | `qa-59d31109-1e09-4db1-913b-c0b2c1a447a5` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-8d0274a7-809f-49fb-92be-2509c03cdb5b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-628057c2-1194-48ba-aa87-87ac98a932cd` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-a1774674-29de-4b0e-b3dd-9eab572f4b89` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-32f44f00-e978-4f15-82bf-945230d5a1a0` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-daab9202-4a5b-4f2d-b6d8-13de64b8dd8f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-48dfdd75-c96d-44f1-9c82-1e330b3d2746

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48dfdd75-c96d-44f1-9c82-1e330b3d2746
Content-Type: application/json

--- request body ---
{"handle":"qa-bf576000b0aa","displayName":"QA bf576000b0aa","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-48dfdd75-c96d-44f1-9c82-1e330b3d2746
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 8
Location: /v1/accounts/qa-bf576000b0aa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_242e3c92-effb-41ce-ae90-2685022001f4","handle":"qa-bf576000b0aa","displayName":"QA bf576000b0aa","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.124009842Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9ee57e31-01f4-4092-ac84-36148bdb2c33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ee57e31-01f4-4092-ac84-36148bdb2c33
Content-Type: application/json

--- request body ---
{"handle":"qa-788ac41edd8b","displayName":"QA 788ac41edd8b","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ee57e31-01f4-4092-ac84-36148bdb2c33
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 8
Location: /v1/accounts/qa-788ac41edd8b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3e4370a3-d1ee-4619-823c-b024402493a7","handle":"qa-788ac41edd8b","displayName":"QA 788ac41edd8b","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.156230571Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ff18ad98-1551-46a8-9f4b-e596748a42cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff18ad98-1551-46a8-9f4b-e596748a42cf
Content-Type: application/json

--- request body ---
{"handle":"qa-bf576000b0aa","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff18ad98-1551-46a8-9f4b-e596748a42cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_242e3c92-effb-41ce-ae90-2685022001f4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-03b0a820-6fb7-402f-8b3d-105b0cd4c0f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03b0a820-6fb7-402f-8b3d-105b0cd4c0f4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-788ac41edd8b","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-03b0a820-6fb7-402f-8b3d-105b0cd4c0f4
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
Location: /v1/conversations/cnv_b4feb256-8c75-4c83-965e-d39e3e923410
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b4feb256-8c75-4c83-965e-d39e3e923410","subject":"Error contract","status":"open","region":"eu","participants":["qa-bf576000b0aa","qa-788ac41edd8b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.265010776Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_b4feb256-8c75-4c83-965e-d39e3e923410/read
correlation: qa-59d31109-1e09-4db1-913b-c0b2c1a447a5

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: ba3941ca-7d45-4191-a95d-4d6cec82e83d
X-Correlation-Id: qa-59d31109-1e09-4db1-913b-c0b2c1a447a5
Content-Type: application/json

--- response: 503 in 23 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-59d31109-1e09-4db1-913b-c0b2c1a447a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_b4feb256-8c75-4c83-965e-d39e3e923410/read","correlationId":"qa-59d31109-1e09-4db1-913b-c0b2c1a447a5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8d0274a7-809f-49fb-92be-2509c03cdb5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d0274a7-809f-49fb-92be-2509c03cdb5b
Content-Type: application/json

--- request body ---
{"handle":"qa-788ac41edd8b","password":"****"}

--- response: 200 in 33 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d0274a7-809f-49fb-92be-2509c03cdb5b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3e4370a3-d1ee-4619-823c-b024402493a7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-628057c2-1194-48ba-aa87-87ac98a932cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-628057c2-1194-48ba-aa87-87ac98a932cd
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-628057c2-1194-48ba-aa87-87ac98a932cd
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
correlation: qa-a1774674-29de-4b0e-b3dd-9eab572f4b89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1774674-29de-4b0e-b3dd-9eab572f4b89
Content-Type: application/json

--- request body ---
{"handle":"qa-788ac41edd8b","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a1774674-29de-4b0e-b3dd-9eab572f4b89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a1774674-29de-4b0e-b3dd-9eab572f4b89"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-32f44f00-e978-4f15-82bf-945230d5a1a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32f44f00-e978-4f15-82bf-945230d5a1a0
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-32f44f00-e978-4f15-82bf-945230d5a1a0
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
correlation: qa-daab9202-4a5b-4f2d-b6d8-13de64b8dd8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-daab9202-4a5b-4f2d-b6d8-13de64b8dd8f
Content-Type: application/json

--- request body ---
{"handle":"qa-bf576000b0aa","password":"****"}

--- response: 401 in 23 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-daab9202-4a5b-4f2d-b6d8-13de64b8dd8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-daab9202-4a5b-4f2d-b6d8-13de64b8dd8f"}
```
