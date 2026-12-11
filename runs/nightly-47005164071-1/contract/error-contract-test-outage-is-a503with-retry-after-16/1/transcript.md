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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-e42d6fea-eb37-498c-af15-b5f3b9c2bb24` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-b08c34e1-656d-4181-b400-52cb71946297` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-4114c893-eb72-417f-9c12-0b0403b18dce` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-19b51da5-e3d5-4206-a5c6-038088e71bcf` |
| 5 | `GET /v1/admin/stats` | 503 | 11 | `qa-d4c41250-5b8e-4bd4-9053-2a893f35f10d` |
| 6 | `POST /v1/auth/token` | 200 | 10 | `qa-4128b6c8-fabc-45aa-a48d-bc99eba7c717` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-e7c5f4f7-983a-4dd4-8431-e60d02edd580` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-ef1b98eb-b18b-41b3-8154-3be01ade856c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-e655d8b0-bd66-4e7a-84dd-2034f3234c66` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-bd219d7a-e992-47ef-ab64-ea46dd581040` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e42d6fea-eb37-498c-af15-b5f3b9c2bb24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e42d6fea-eb37-498c-af15-b5f3b9c2bb24
Content-Type: application/json

--- request body ---
{"handle":"qa-5bf45469045e","displayName":"QA 5bf45469045e","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-e42d6fea-eb37-498c-af15-b5f3b9c2bb24
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 7
Location: /v1/accounts/qa-5bf45469045e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1df07a29-9864-4be4-9406-4007e5395b42","handle":"qa-5bf45469045e","displayName":"QA 5bf45469045e","region":"eu","role":"user","createdAt":"2026-12-03T00:40:42.105249870Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b08c34e1-656d-4181-b400-52cb71946297

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b08c34e1-656d-4181-b400-52cb71946297
Content-Type: application/json

--- request body ---
{"handle":"qa-4e21110ea082","displayName":"QA 4e21110ea082","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-b08c34e1-656d-4181-b400-52cb71946297
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 7
Location: /v1/accounts/qa-4e21110ea082
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a5f7b7a3-6fb3-4e1d-950e-57435dc33c9a","handle":"qa-4e21110ea082","displayName":"QA 4e21110ea082","region":"eu","role":"user","createdAt":"2026-12-03T00:40:42.135305916Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4114c893-eb72-417f-9c12-0b0403b18dce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4114c893-eb72-417f-9c12-0b0403b18dce
Content-Type: application/json

--- request body ---
{"handle":"qa-5bf45469045e","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-4114c893-eb72-417f-9c12-0b0403b18dce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1df07a29-9864-4be4-9406-4007e5395b42"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-19b51da5-e3d5-4206-a5c6-038088e71bcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19b51da5-e3d5-4206-a5c6-038088e71bcf
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4e21110ea082","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-19b51da5-e3d5-4206-a5c6-038088e71bcf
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
Location: /v1/conversations/cnv_b263485c-26ea-419e-ba72-2a69dbb7ad7d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b263485c-26ea-419e-ba72-2a69dbb7ad7d","subject":"Error contract","status":"open","region":"eu","participants":["qa-5bf45469045e","qa-4e21110ea082"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:42.196407520Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-d4c41250-5b8e-4bd4-9053-2a893f35f10d

--- request headers ---
Accept: application/json
X-Fault-Key: 0a982eda-005f-4790-8f80-4784fa0b587f
X-Fault: unavailable-once
X-Correlation-Id: qa-d4c41250-5b8e-4bd4-9053-2a893f35f10d
Content-Type: application/json

--- response: 503 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d4c41250-5b8e-4bd4-9053-2a893f35f10d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-d4c41250-5b8e-4bd4-9053-2a893f35f10d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4128b6c8-fabc-45aa-a48d-bc99eba7c717

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4128b6c8-fabc-45aa-a48d-bc99eba7c717
Content-Type: application/json

--- request body ---
{"handle":"qa-4e21110ea082","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-4128b6c8-fabc-45aa-a48d-bc99eba7c717
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a5f7b7a3-6fb3-4e1d-950e-57435dc33c9a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e7c5f4f7-983a-4dd4-8431-e60d02edd580

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7c5f4f7-983a-4dd4-8431-e60d02edd580
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e7c5f4f7-983a-4dd4-8431-e60d02edd580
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
correlation: qa-ef1b98eb-b18b-41b3-8154-3be01ade856c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef1b98eb-b18b-41b3-8154-3be01ade856c
Content-Type: application/json

--- request body ---
{"handle":"qa-4e21110ea082","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef1b98eb-b18b-41b3-8154-3be01ade856c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ef1b98eb-b18b-41b3-8154-3be01ade856c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e655d8b0-bd66-4e7a-84dd-2034f3234c66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e655d8b0-bd66-4e7a-84dd-2034f3234c66
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e655d8b0-bd66-4e7a-84dd-2034f3234c66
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
correlation: qa-bd219d7a-e992-47ef-ab64-ea46dd581040

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd219d7a-e992-47ef-ab64-ea46dd581040
Content-Type: application/json

--- request body ---
{"handle":"qa-5bf45469045e","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd219d7a-e992-47ef-ab64-ea46dd581040
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bd219d7a-e992-47ef-ab64-ea46dd581040"}
```
