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
| 1 | `POST /v1/accounts` | 201 | 51 | `qa-ab19a68b-5b4c-4bcd-9dd1-91378435b122` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-3110500a-0b30-44d6-ba4a-be6f8f6ca67d` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-ba816656-5277-4421-82c2-facd2b6c9faf` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-f9a46181-0a38-4369-a921-fa7db9ca33d0` |
| 5 | `GET /v1/admin/stats` | 503 | 10 | `qa-efc12b7b-3620-4eea-9a8c-d796f4b695fe` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-d903cbbc-70d1-4ab8-aeed-6b9fe040c2cb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-2e0df8b2-4816-4243-bac0-2b3fdc7e0ca8` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-866f99d2-95f4-4ab0-8999-6aa2e442b0f5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-90479a85-86e7-47a6-9054-4c185933d4df` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-08033cf1-e82d-481b-bf35-a4cbc9c1a3d6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ab19a68b-5b4c-4bcd-9dd1-91378435b122

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab19a68b-5b4c-4bcd-9dd1-91378435b122
Content-Type: application/json

--- request body ---
{"handle":"qa-18fe90c9e345","displayName":"QA 18fe90c9e345","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab19a68b-5b4c-4bcd-9dd1-91378435b122
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 6
Location: /v1/accounts/qa-18fe90c9e345
X-Served-Region: eu
Content-Length: 181

{"id":"acc_18a9fbb9-721b-4f9c-b99e-ac168120bfeb","handle":"qa-18fe90c9e345","displayName":"QA 18fe90c9e345","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.927018517Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3110500a-0b30-44d6-ba4a-be6f8f6ca67d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3110500a-0b30-44d6-ba4a-be6f8f6ca67d
Content-Type: application/json

--- request body ---
{"handle":"qa-f669ae57c804","displayName":"QA f669ae57c804","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-3110500a-0b30-44d6-ba4a-be6f8f6ca67d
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
Location: /v1/accounts/qa-f669ae57c804
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e2217dc-cdbc-4d9d-a808-34b38d6f3672","handle":"qa-f669ae57c804","displayName":"QA f669ae57c804","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.978583751Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ba816656-5277-4421-82c2-facd2b6c9faf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba816656-5277-4421-82c2-facd2b6c9faf
Content-Type: application/json

--- request body ---
{"handle":"qa-18fe90c9e345","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba816656-5277-4421-82c2-facd2b6c9faf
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18a9fbb9-721b-4f9c-b99e-ac168120bfeb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f9a46181-0a38-4369-a921-fa7db9ca33d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9a46181-0a38-4369-a921-fa7db9ca33d0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f669ae57c804","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9a46181-0a38-4369-a921-fa7db9ca33d0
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
Location: /v1/conversations/cnv_bf1fb9f2-9761-4330-a31c-0d926b8948c2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bf1fb9f2-9761-4330-a31c-0d926b8948c2","subject":"Error contract","status":"open","region":"eu","participants":["qa-18fe90c9e345","qa-f669ae57c804"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:42.044747889Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-efc12b7b-3620-4eea-9a8c-d796f4b695fe

--- request headers ---
Accept: application/json
X-Fault-Key: d5bbe256-61ee-43d2-bac3-9ba4e8320a03
X-Fault: unavailable-once
X-Correlation-Id: qa-efc12b7b-3620-4eea-9a8c-d796f4b695fe
Content-Type: application/json

--- response: 503 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-efc12b7b-3620-4eea-9a8c-d796f4b695fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-efc12b7b-3620-4eea-9a8c-d796f4b695fe"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d903cbbc-70d1-4ab8-aeed-6b9fe040c2cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d903cbbc-70d1-4ab8-aeed-6b9fe040c2cb
Content-Type: application/json

--- request body ---
{"handle":"qa-f669ae57c804","password":"****"}

--- response: 200 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d903cbbc-70d1-4ab8-aeed-6b9fe040c2cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e2217dc-cdbc-4d9d-a808-34b38d6f3672"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2e0df8b2-4816-4243-bac0-2b3fdc7e0ca8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e0df8b2-4816-4243-bac0-2b3fdc7e0ca8
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2e0df8b2-4816-4243-bac0-2b3fdc7e0ca8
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
correlation: qa-866f99d2-95f4-4ab0-8999-6aa2e442b0f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-866f99d2-95f4-4ab0-8999-6aa2e442b0f5
Content-Type: application/json

--- request body ---
{"handle":"qa-f669ae57c804","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-866f99d2-95f4-4ab0-8999-6aa2e442b0f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-866f99d2-95f4-4ab0-8999-6aa2e442b0f5"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-90479a85-86e7-47a6-9054-4c185933d4df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90479a85-86e7-47a6-9054-4c185933d4df
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-90479a85-86e7-47a6-9054-4c185933d4df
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
correlation: qa-08033cf1-e82d-481b-bf35-a4cbc9c1a3d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08033cf1-e82d-481b-bf35-a4cbc9c1a3d6
Content-Type: application/json

--- request body ---
{"handle":"qa-18fe90c9e345","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-08033cf1-e82d-481b-bf35-a4cbc9c1a3d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-08033cf1-e82d-481b-bf35-a4cbc9c1a3d6"}
```
