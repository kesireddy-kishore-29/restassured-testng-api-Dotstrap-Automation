# Transcript: Every operation answers an outage with a 503 problem and Retry-After [DELETE /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[4]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-e3e2fbe4-6f74-45ab-84ad-84a919c6a6c0` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-7a1d65ed-cef7-4ab7-964a-4003f38b2c88` |
| 3 | `POST /v1/auth/token` | 200 | 60 | `qa-ae4980ce-2808-4562-8f27-0638a943016a` |
| 4 | `POST /v1/conversations` | 201 | 41 | `qa-7334d145-7e11-42cb-bb86-8462dbc76600` |
| 5 | `DELETE /v1/accounts/me` | 503 | 22 | `qa-1932ec2e-dfc9-4e51-97d3-11fddb06bfe3` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-4461c463-effc-44d2-bc05-8ba763c3d0cd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-58d1d054-b89b-48e6-919f-9195375798bb` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-581c920b-9315-4ff6-af3a-7885e0e4e968` |
| 9 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-68e1a638-cc03-45e3-9592-a1592ae26e33` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-b8ac3249-3f7c-442f-93e3-c6f26c2adc98` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e3e2fbe4-6f74-45ab-84ad-84a919c6a6c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3e2fbe4-6f74-45ab-84ad-84a919c6a6c0
Content-Type: application/json

--- request body ---
{"handle":"qa-3de2d1b5cb83","displayName":"QA 3de2d1b5cb83","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3e2fbe4-6f74-45ab-84ad-84a919c6a6c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 7
Location: /v1/accounts/qa-3de2d1b5cb83
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ea4c1057-130b-4249-ab51-17739b247660","handle":"qa-3de2d1b5cb83","displayName":"QA 3de2d1b5cb83","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.572045994Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7a1d65ed-cef7-4ab7-964a-4003f38b2c88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a1d65ed-cef7-4ab7-964a-4003f38b2c88
Content-Type: application/json

--- request body ---
{"handle":"qa-ba9ac06ec88a","displayName":"QA ba9ac06ec88a","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a1d65ed-cef7-4ab7-964a-4003f38b2c88
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 7
Location: /v1/accounts/qa-ba9ac06ec88a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_37d3f54c-5b0b-4fad-a33a-a1f348f2c28e","handle":"qa-ba9ac06ec88a","displayName":"QA ba9ac06ec88a","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.684103530Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ae4980ce-2808-4562-8f27-0638a943016a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae4980ce-2808-4562-8f27-0638a943016a
Content-Type: application/json

--- request body ---
{"handle":"qa-3de2d1b5cb83","password":"****"}

--- response: 200 in 60 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae4980ce-2808-4562-8f27-0638a943016a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ea4c1057-130b-4249-ab51-17739b247660"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7334d145-7e11-42cb-bb86-8462dbc76600

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7334d145-7e11-42cb-bb86-8462dbc76600
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ba9ac06ec88a","subject":"Error contract","message":"Hi"}

--- response: 201 in 41 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-7334d145-7e11-42cb-bb86-8462dbc76600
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
Location: /v1/conversations/cnv_536d8e92-946b-4249-96ee-8ef434bed541
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_536d8e92-946b-4249-96ee-8ef434bed541","subject":"Error contract","status":"open","region":"eu","participants":["qa-3de2d1b5cb83","qa-ba9ac06ec88a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:54.821539043Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1932ec2e-dfc9-4e51-97d3-11fddb06bfe3

--- request headers ---
Accept: application/json
X-Fault-Key: 67e7e5a4-c4a6-4a1b-a008-c18433a6fe5e
X-Fault: unavailable-once
X-Correlation-Id: qa-1932ec2e-dfc9-4e51-97d3-11fddb06bfe3
Content-Type: application/json

--- response: 503 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1932ec2e-dfc9-4e51-97d3-11fddb06bfe3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-1932ec2e-dfc9-4e51-97d3-11fddb06bfe3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4461c463-effc-44d2-bc05-8ba763c3d0cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4461c463-effc-44d2-bc05-8ba763c3d0cd
Content-Type: application/json

--- request body ---
{"handle":"qa-ba9ac06ec88a","password":"****"}

--- response: 200 in 42 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-4461c463-effc-44d2-bc05-8ba763c3d0cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_37d3f54c-5b0b-4fad-a33a-a1f348f2c28e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-58d1d054-b89b-48e6-919f-9195375798bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58d1d054-b89b-48e6-919f-9195375798bb
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-58d1d054-b89b-48e6-919f-9195375798bb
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
correlation: qa-581c920b-9315-4ff6-af3a-7885e0e4e968

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-581c920b-9315-4ff6-af3a-7885e0e4e968
Content-Type: application/json

--- request body ---
{"handle":"qa-ba9ac06ec88a","password":"****"}

--- response: 401 in 23 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-581c920b-9315-4ff6-af3a-7885e0e4e968
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-581c920b-9315-4ff6-af3a-7885e0e4e968"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-68e1a638-cc03-45e3-9592-a1592ae26e33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68e1a638-cc03-45e3-9592-a1592ae26e33
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-68e1a638-cc03-45e3-9592-a1592ae26e33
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
correlation: qa-b8ac3249-3f7c-442f-93e3-c6f26c2adc98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8ac3249-3f7c-442f-93e3-c6f26c2adc98
Content-Type: application/json

--- request body ---
{"handle":"qa-3de2d1b5cb83","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8ac3249-3f7c-442f-93e3-c6f26c2adc98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b8ac3249-3f7c-442f-93e3-c6f26c2adc98"}
```
