# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 465 | `qa-e8e27689-42b8-4796-b5d9-8044119f4e79` |
| 2 | `POST /v1/accounts` | 201 | 63 | `qa-b4853e28-51e1-4be9-90d3-5dfd61b3925b` |
| 3 | `POST /v1/auth/token` | 200 | 102 | `qa-7f797cd5-a6ad-4323-9bbb-855b67acb172` |
| 4 | `POST /v1/conversations` | 201 | 73 | `qa-2465a4bb-80d0-43b3-a7fb-7839ea8c8a26` |
| 5 | `POST /v1/accounts` | 503 | 33 | `qa-85c15bc0-f40b-4e12-9db1-6f275823d857` |
| 6 | `POST /v1/auth/token` | 200 | 63 | `qa-8945c234-17d7-40ae-b76c-b789a48efeda` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-dc5384b0-76fa-45e9-9085-54bbc3e38d59` |
| 8 | `POST /v1/auth/token` | 401 | 28 | `qa-48b2c989-d7d8-429d-b613-35c2d4cc3749` |
| 9 | `DELETE /v1/accounts/me` | 204 | 38 | `qa-294b94fe-2307-4bfe-9786-ef106f6c51fb` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-2c347881-3b48-470d-96e2-503faaa84731` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e8e27689-42b8-4796-b5d9-8044119f4e79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8e27689-42b8-4796-b5d9-8044119f4e79
Content-Type: application/json

--- request body ---
{"handle":"qa-e2cab14d85d9","displayName":"QA e2cab14d85d9","password":"****","region":"eu"}

--- response: 201 in 465 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8e27689-42b8-4796-b5d9-8044119f4e79
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-e2cab14d85d9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_35675c4e-ea84-4b17-9179-c27a61a0ff40","handle":"qa-e2cab14d85d9","displayName":"QA e2cab14d85d9","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.459843659Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b4853e28-51e1-4be9-90d3-5dfd61b3925b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4853e28-51e1-4be9-90d3-5dfd61b3925b
Content-Type: application/json

--- request body ---
{"handle":"qa-80d453a0569a","displayName":"QA 80d453a0569a","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4853e28-51e1-4be9-90d3-5dfd61b3925b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-80d453a0569a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_264b9e29-fb95-4310-a16f-45c21ec1fe9b","handle":"qa-80d453a0569a","displayName":"QA 80d453a0569a","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.931370323Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7f797cd5-a6ad-4323-9bbb-855b67acb172

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f797cd5-a6ad-4323-9bbb-855b67acb172
Content-Type: application/json

--- request body ---
{"handle":"qa-e2cab14d85d9","password":"****"}

--- response: 200 in 102 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f797cd5-a6ad-4323-9bbb-855b67acb172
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_35675c4e-ea84-4b17-9179-c27a61a0ff40"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2465a4bb-80d0-43b3-a7fb-7839ea8c8a26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2465a4bb-80d0-43b3-a7fb-7839ea8c8a26
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-80d453a0569a","subject":"Error contract","message":"Hi"}

--- response: 201 in 73 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-2465a4bb-80d0-43b3-a7fb-7839ea8c8a26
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
Location: /v1/conversations/cnv_e4033dc6-8749-4701-906a-be2a0b201a2c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e4033dc6-8749-4701-906a-be2a0b201a2c","subject":"Error contract","status":"open","region":"eu","participants":["qa-e2cab14d85d9","qa-80d453a0569a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:12.183835325Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-85c15bc0-f40b-4e12-9db1-6f275823d857

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 1bd7280a-d657-468d-b77f-ede044d4d565
X-Correlation-Id: qa-85c15bc0-f40b-4e12-9db1-6f275823d857
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f0dba418ab","displayName":"QA e3f0dba418ab","password":"****","region":"eu"}

--- response: 503 in 33 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-85c15bc0-f40b-4e12-9db1-6f275823d857
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-85c15bc0-f40b-4e12-9db1-6f275823d857"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8945c234-17d7-40ae-b76c-b789a48efeda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8945c234-17d7-40ae-b76c-b789a48efeda
Content-Type: application/json

--- request body ---
{"handle":"qa-80d453a0569a","password":"****"}

--- response: 200 in 63 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-8945c234-17d7-40ae-b76c-b789a48efeda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_264b9e29-fb95-4310-a16f-45c21ec1fe9b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dc5384b0-76fa-45e9-9085-54bbc3e38d59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc5384b0-76fa-45e9-9085-54bbc3e38d59
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dc5384b0-76fa-45e9-9085-54bbc3e38d59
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
correlation: qa-48b2c989-d7d8-429d-b613-35c2d4cc3749

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48b2c989-d7d8-429d-b613-35c2d4cc3749
Content-Type: application/json

--- request body ---
{"handle":"qa-80d453a0569a","password":"****"}

--- response: 401 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-48b2c989-d7d8-429d-b613-35c2d4cc3749
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-48b2c989-d7d8-429d-b613-35c2d4cc3749"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-294b94fe-2307-4bfe-9786-ef106f6c51fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-294b94fe-2307-4bfe-9786-ef106f6c51fb
Content-Type: application/json

--- response: 204 in 38 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-294b94fe-2307-4bfe-9786-ef106f6c51fb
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
correlation: qa-2c347881-3b48-470d-96e2-503faaa84731

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c347881-3b48-470d-96e2-503faaa84731
Content-Type: application/json

--- request body ---
{"handle":"qa-e2cab14d85d9","password":"****"}

--- response: 401 in 25 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c347881-3b48-470d-96e2-503faaa84731
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2c347881-3b48-470d-96e2-503faaa84731"}
```
