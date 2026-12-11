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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-88456856-4fba-4423-8e96-75bf97f9a310` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-c42c805a-d407-4261-93f6-550d478ab465` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-1f896fc7-88a9-4f7b-8679-eb727325afd0` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-16361a61-41dc-49dd-a6f8-60faf2645574` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 14 | `qa-c8d283b8-4523-4e3c-8e1f-8dc23c212ce7` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-bf9cab69-4b35-4da9-bc1f-9ce3bf80593c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-0dce591a-9a66-46a7-a877-9bf9f3336042` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-713439fd-34f8-4b03-8eaa-7543bb7af3f3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-a894dec7-965e-43da-851f-5a8e70a13226` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-bdd453a5-3ec5-4a82-9c0b-8bd81a252914` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-88456856-4fba-4423-8e96-75bf97f9a310

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88456856-4fba-4423-8e96-75bf97f9a310
Content-Type: application/json

--- request body ---
{"handle":"qa-156cd71b0cf8","displayName":"QA 156cd71b0cf8","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-88456856-4fba-4423-8e96-75bf97f9a310
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 8
Location: /v1/accounts/qa-156cd71b0cf8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8fe29f64-043c-424b-8632-f30f1f9334f0","handle":"qa-156cd71b0cf8","displayName":"QA 156cd71b0cf8","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.812560300Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c42c805a-d407-4261-93f6-550d478ab465

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c42c805a-d407-4261-93f6-550d478ab465
Content-Type: application/json

--- request body ---
{"handle":"qa-8c0c393f086a","displayName":"QA 8c0c393f086a","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-c42c805a-d407-4261-93f6-550d478ab465
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 8
Location: /v1/accounts/qa-8c0c393f086a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_937e8082-9e94-4502-a8d4-352423fa1bf9","handle":"qa-8c0c393f086a","displayName":"QA 8c0c393f086a","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.842934598Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1f896fc7-88a9-4f7b-8679-eb727325afd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f896fc7-88a9-4f7b-8679-eb727325afd0
Content-Type: application/json

--- request body ---
{"handle":"qa-156cd71b0cf8","password":"****"}

--- response: 200 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f896fc7-88a9-4f7b-8679-eb727325afd0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8fe29f64-043c-424b-8632-f30f1f9334f0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-16361a61-41dc-49dd-a6f8-60faf2645574

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16361a61-41dc-49dd-a6f8-60faf2645574
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8c0c393f086a","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-16361a61-41dc-49dd-a6f8-60faf2645574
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
Location: /v1/conversations/cnv_3f7a50b5-544e-4455-a61b-964079536225
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3f7a50b5-544e-4455-a61b-964079536225","subject":"Error contract","status":"open","region":"eu","participants":["qa-156cd71b0cf8","qa-8c0c393f086a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.907433915Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_3f7a50b5-544e-4455-a61b-964079536225/read
correlation: qa-c8d283b8-4523-4e3c-8e1f-8dc23c212ce7

--- request headers ---
Accept: application/json
X-Fault-Key: cd65f876-6e8e-4c9f-9eb0-b2129ba42db3
X-Fault: unavailable-once
X-Correlation-Id: qa-c8d283b8-4523-4e3c-8e1f-8dc23c212ce7
Content-Type: application/json

--- response: 503 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c8d283b8-4523-4e3c-8e1f-8dc23c212ce7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_3f7a50b5-544e-4455-a61b-964079536225/read","correlationId":"qa-c8d283b8-4523-4e3c-8e1f-8dc23c212ce7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bf9cab69-4b35-4da9-bc1f-9ce3bf80593c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf9cab69-4b35-4da9-bc1f-9ce3bf80593c
Content-Type: application/json

--- request body ---
{"handle":"qa-8c0c393f086a","password":"****"}

--- response: 200 in 37 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf9cab69-4b35-4da9-bc1f-9ce3bf80593c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_937e8082-9e94-4502-a8d4-352423fa1bf9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0dce591a-9a66-46a7-a877-9bf9f3336042

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dce591a-9a66-46a7-a877-9bf9f3336042
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0dce591a-9a66-46a7-a877-9bf9f3336042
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
correlation: qa-713439fd-34f8-4b03-8eaa-7543bb7af3f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-713439fd-34f8-4b03-8eaa-7543bb7af3f3
Content-Type: application/json

--- request body ---
{"handle":"qa-8c0c393f086a","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-713439fd-34f8-4b03-8eaa-7543bb7af3f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-713439fd-34f8-4b03-8eaa-7543bb7af3f3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a894dec7-965e-43da-851f-5a8e70a13226

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a894dec7-965e-43da-851f-5a8e70a13226
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a894dec7-965e-43da-851f-5a8e70a13226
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
correlation: qa-bdd453a5-3ec5-4a82-9c0b-8bd81a252914

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdd453a5-3ec5-4a82-9c0b-8bd81a252914
Content-Type: application/json

--- request body ---
{"handle":"qa-156cd71b0cf8","password":"****"}

--- response: 401 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bdd453a5-3ec5-4a82-9c0b-8bd81a252914
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bdd453a5-3ec5-4a82-9c0b-8bd81a252914"}
```
