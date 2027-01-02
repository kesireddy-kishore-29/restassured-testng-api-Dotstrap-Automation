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
| 1 | `POST /v1/accounts` | 201 | 368 | `qa-53f597d9-4f5b-424e-b810-a28594a7599f` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-bc235748-4c53-4eb7-b879-a14be6261d1a` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-4552f7ca-259a-427a-8a26-ea23364faab8` |
| 4 | `POST /v1/conversations` | 201 | 53 | `qa-4fc9a2dd-9445-48ac-b725-b0d51715ad65` |
| 5 | `POST /v1/auth/token` | 503 | 26 | `qa-def5fff4-d175-4bdb-bf29-b7c2eab53c2f` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-2289677a-319d-4cab-9f50-20f3f51e5a82` |
| 7 | `DELETE /v1/accounts/me` | 204 | 66 | `qa-6dbb7385-b084-4de4-94d0-f0d849077be9` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-4cb73348-bf13-4988-9bcf-97d19d599503` |
| 9 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-839f1ff7-0e1a-4054-9f6c-e97da11c310c` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-479b80a1-41cd-42ae-8ec0-a8972034777c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-53f597d9-4f5b-424e-b810-a28594a7599f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53f597d9-4f5b-424e-b810-a28594a7599f
Content-Type: application/json

--- request body ---
{"handle":"qa-2c0612579534","displayName":"QA 2c0612579534","password":"****","region":"eu"}

--- response: 201 in 368 ms ---
Date: Sun, 27 Dec 2026 08:58:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-53f597d9-4f5b-424e-b810-a28594a7599f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-2c0612579534
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7ab3e978-2405-4ba5-82e2-4b1c04278861","handle":"qa-2c0612579534","displayName":"QA 2c0612579534","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.059280872Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bc235748-4c53-4eb7-b879-a14be6261d1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc235748-4c53-4eb7-b879-a14be6261d1a
Content-Type: application/json

--- request body ---
{"handle":"qa-6cdd5aee9d31","displayName":"QA 6cdd5aee9d31","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc235748-4c53-4eb7-b879-a14be6261d1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-6cdd5aee9d31
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2b73c484-b704-4036-bc18-31d126c69c16","handle":"qa-6cdd5aee9d31","displayName":"QA 6cdd5aee9d31","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.359982652Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4552f7ca-259a-427a-8a26-ea23364faab8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4552f7ca-259a-427a-8a26-ea23364faab8
Content-Type: application/json

--- request body ---
{"handle":"qa-2c0612579534","password":"****"}

--- response: 200 in 42 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-4552f7ca-259a-427a-8a26-ea23364faab8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7ab3e978-2405-4ba5-82e2-4b1c04278861"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4fc9a2dd-9445-48ac-b725-b0d51715ad65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fc9a2dd-9445-48ac-b725-b0d51715ad65
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6cdd5aee9d31","subject":"Error contract","message":"Hi"}

--- response: 201 in 53 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fc9a2dd-9445-48ac-b725-b0d51715ad65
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
Location: /v1/conversations/cnv_ab86ddf8-bd50-4d93-ac46-a4c73981b719
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ab86ddf8-bd50-4d93-ac46-a4c73981b719","subject":"Error contract","status":"open","region":"eu","participants":["qa-2c0612579534","qa-6cdd5aee9d31"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:58.539587742Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-def5fff4-d175-4bdb-bf29-b7c2eab53c2f

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 86bfbdee-9b91-491d-9450-10c9bb3b5a03
X-Correlation-Id: qa-def5fff4-d175-4bdb-bf29-b7c2eab53c2f
Content-Type: application/json

--- request body ---
{"handle":"qa-2c0612579534","password":"****"}

--- response: 503 in 26 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-def5fff4-d175-4bdb-bf29-b7c2eab53c2f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-def5fff4-d175-4bdb-bf29-b7c2eab53c2f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2289677a-319d-4cab-9f50-20f3f51e5a82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2289677a-319d-4cab-9f50-20f3f51e5a82
Content-Type: application/json

--- request body ---
{"handle":"qa-6cdd5aee9d31","password":"****"}

--- response: 200 in 43 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-2289677a-319d-4cab-9f50-20f3f51e5a82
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2b73c484-b704-4036-bc18-31d126c69c16"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6dbb7385-b084-4de4-94d0-f0d849077be9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dbb7385-b084-4de4-94d0-f0d849077be9
Content-Type: application/json

--- response: 204 in 66 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6dbb7385-b084-4de4-94d0-f0d849077be9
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
correlation: qa-4cb73348-bf13-4988-9bcf-97d19d599503

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cb73348-bf13-4988-9bcf-97d19d599503
Content-Type: application/json

--- request body ---
{"handle":"qa-6cdd5aee9d31","password":"****"}

--- response: 401 in 20 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4cb73348-bf13-4988-9bcf-97d19d599503
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4cb73348-bf13-4988-9bcf-97d19d599503"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-839f1ff7-0e1a-4054-9f6c-e97da11c310c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-839f1ff7-0e1a-4054-9f6c-e97da11c310c
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-839f1ff7-0e1a-4054-9f6c-e97da11c310c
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
correlation: qa-479b80a1-41cd-42ae-8ec0-a8972034777c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-479b80a1-41cd-42ae-8ec0-a8972034777c
Content-Type: application/json

--- request body ---
{"handle":"qa-2c0612579534","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-479b80a1-41cd-42ae-8ec0-a8972034777c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-479b80a1-41cd-42ae-8ec0-a8972034777c"}
```
