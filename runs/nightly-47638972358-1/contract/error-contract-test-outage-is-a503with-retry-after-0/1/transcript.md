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
| 1 | `POST /v1/accounts` | 201 | 45 | `qa-c94a4734-6ae2-4644-bf43-3240334f4bb6` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-558280d7-d048-4801-9d5d-e0bb6358e381` |
| 3 | `POST /v1/auth/token` | 200 | 51 | `qa-a200d78a-877d-4d44-b8a4-47ab1c82f17e` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-427a1112-fa4c-4b17-b48e-a34ff8133ba4` |
| 5 | `POST /v1/auth/token` | 503 | 11 | `qa-37753e1d-5971-4b97-aad9-ebc96220a524` |
| 6 | `POST /v1/auth/token` | 200 | 53 | `qa-240e4291-364f-4a15-801e-1899247bcae8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-2796dac5-0294-4356-b6a9-f063dc429b3f` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-25dc4d1c-e7cd-425d-a8e9-517731f53b41` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-f6ac257d-6973-4a55-8742-c35d34e69940` |
| 10 | `POST /v1/auth/token` | 401 | 30 | `qa-b26c8857-27f5-472c-b3c6-44ed6a4a2f11` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c94a4734-6ae2-4644-bf43-3240334f4bb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c94a4734-6ae2-4644-bf43-3240334f4bb6
Content-Type: application/json

--- request body ---
{"handle":"qa-656df1a9b6d4","displayName":"QA 656df1a9b6d4","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c94a4734-6ae2-4644-bf43-3240334f4bb6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Location: /v1/accounts/qa-656df1a9b6d4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_600362be-39e4-4414-94d4-2eedb96d23ae","handle":"qa-656df1a9b6d4","displayName":"QA 656df1a9b6d4","region":"eu","role":"user","createdAt":"2026-12-06T10:33:00.963524345Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-558280d7-d048-4801-9d5d-e0bb6358e381

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-558280d7-d048-4801-9d5d-e0bb6358e381
Content-Type: application/json

--- request body ---
{"handle":"qa-9aad7e7287ce","displayName":"QA 9aad7e7287ce","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-558280d7-d048-4801-9d5d-e0bb6358e381
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 10
Location: /v1/accounts/qa-9aad7e7287ce
X-Served-Region: eu
Content-Length: 181

{"id":"acc_16a9c60f-a85e-468f-aa62-015ab0d7cd1a","handle":"qa-9aad7e7287ce","displayName":"QA 9aad7e7287ce","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.030500354Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a200d78a-877d-4d44-b8a4-47ab1c82f17e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a200d78a-877d-4d44-b8a4-47ab1c82f17e
Content-Type: application/json

--- request body ---
{"handle":"qa-656df1a9b6d4","password":"****"}

--- response: 200 in 51 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-a200d78a-877d-4d44-b8a4-47ab1c82f17e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_600362be-39e4-4414-94d4-2eedb96d23ae"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-427a1112-fa4c-4b17-b48e-a34ff8133ba4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-427a1112-fa4c-4b17-b48e-a34ff8133ba4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9aad7e7287ce","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-427a1112-fa4c-4b17-b48e-a34ff8133ba4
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
Location: /v1/conversations/cnv_6aabac4e-0338-4128-841f-6c1b6e4c6670
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6aabac4e-0338-4128-841f-6c1b6e4c6670","subject":"Error contract","status":"open","region":"eu","participants":["qa-656df1a9b6d4","qa-9aad7e7287ce"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:01.122974454Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-37753e1d-5971-4b97-aad9-ebc96220a524

--- request headers ---
Accept: application/json
X-Fault-Key: 8e1c9240-9d3a-42b9-8553-38345109c933
X-Fault: unavailable-once
X-Correlation-Id: qa-37753e1d-5971-4b97-aad9-ebc96220a524
Content-Type: application/json

--- request body ---
{"handle":"qa-656df1a9b6d4","password":"****"}

--- response: 503 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-37753e1d-5971-4b97-aad9-ebc96220a524
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-37753e1d-5971-4b97-aad9-ebc96220a524"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-240e4291-364f-4a15-801e-1899247bcae8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-240e4291-364f-4a15-801e-1899247bcae8
Content-Type: application/json

--- request body ---
{"handle":"qa-9aad7e7287ce","password":"****"}

--- response: 200 in 53 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-240e4291-364f-4a15-801e-1899247bcae8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_16a9c60f-a85e-468f-aa62-015ab0d7cd1a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2796dac5-0294-4356-b6a9-f063dc429b3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2796dac5-0294-4356-b6a9-f063dc429b3f
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2796dac5-0294-4356-b6a9-f063dc429b3f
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
correlation: qa-25dc4d1c-e7cd-425d-a8e9-517731f53b41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25dc4d1c-e7cd-425d-a8e9-517731f53b41
Content-Type: application/json

--- request body ---
{"handle":"qa-9aad7e7287ce","password":"****"}

--- response: 401 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25dc4d1c-e7cd-425d-a8e9-517731f53b41
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-25dc4d1c-e7cd-425d-a8e9-517731f53b41"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f6ac257d-6973-4a55-8742-c35d34e69940

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6ac257d-6973-4a55-8742-c35d34e69940
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f6ac257d-6973-4a55-8742-c35d34e69940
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
correlation: qa-b26c8857-27f5-472c-b3c6-44ed6a4a2f11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b26c8857-27f5-472c-b3c6-44ed6a4a2f11
Content-Type: application/json

--- request body ---
{"handle":"qa-656df1a9b6d4","password":"****"}

--- response: 401 in 30 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b26c8857-27f5-472c-b3c6-44ed6a4a2f11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b26c8857-27f5-472c-b3c6-44ed6a4a2f11"}
```
