# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-6d120aee-696c-4df8-97d2-ccfaf28a3050` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-4dfcef7f-2ebd-4737-accf-fa06513a2d06` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-21bf95ee-7adc-4b18-b7c4-0727943182c5` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-8d088b5d-efed-45ae-98f1-836581c6f5d0` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 12 | `qa-06442699-013f-493c-93d2-cf9c602d9597` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-b2663dd8-bb7e-42fc-b934-46963a3e1d22` |
| 7 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-a9513b23-83ec-491c-b9ad-53116eee7dd5` |
| 8 | `POST /v1/auth/token` | 401 | 62 | `qa-e2333125-2dca-4601-8531-95e06704e4da` |
| 9 | `DELETE /v1/accounts/me` | 204 | 59 | `qa-6693a9ae-472b-463e-bb8a-603eb6028bfd` |
| 10 | `POST /v1/auth/token` | 401 | 50 | `qa-acc8cd26-3912-4d6a-ac7a-9934fa21d105` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6d120aee-696c-4df8-97d2-ccfaf28a3050

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d120aee-696c-4df8-97d2-ccfaf28a3050
Content-Type: application/json

--- request body ---
{"handle":"qa-408880703277","displayName":"QA 408880703277","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d120aee-696c-4df8-97d2-ccfaf28a3050
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 8
Location: /v1/accounts/qa-408880703277
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f1dd5c4d-fd98-4783-9c80-319e32c213e7","handle":"qa-408880703277","displayName":"QA 408880703277","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.163381025Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4dfcef7f-2ebd-4737-accf-fa06513a2d06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4dfcef7f-2ebd-4737-accf-fa06513a2d06
Content-Type: application/json

--- request body ---
{"handle":"qa-84ed035993c6","displayName":"QA 84ed035993c6","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-4dfcef7f-2ebd-4737-accf-fa06513a2d06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 8
Location: /v1/accounts/qa-84ed035993c6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7be84662-0b3e-4460-b061-0d58bcb1a116","handle":"qa-84ed035993c6","displayName":"QA 84ed035993c6","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.220326748Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-21bf95ee-7adc-4b18-b7c4-0727943182c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21bf95ee-7adc-4b18-b7c4-0727943182c5
Content-Type: application/json

--- request body ---
{"handle":"qa-408880703277","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-21bf95ee-7adc-4b18-b7c4-0727943182c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1dd5c4d-fd98-4783-9c80-319e32c213e7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8d088b5d-efed-45ae-98f1-836581c6f5d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d088b5d-efed-45ae-98f1-836581c6f5d0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-84ed035993c6","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d088b5d-efed-45ae-98f1-836581c6f5d0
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
Location: /v1/conversations/cnv_9e8a8dcf-b840-4a6c-9812-e7900a14e206
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9e8a8dcf-b840-4a6c-9812-e7900a14e206","subject":"Error contract","status":"open","region":"eu","participants":["qa-408880703277","qa-84ed035993c6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:14.306454987Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_9e8a8dcf-b840-4a6c-9812-e7900a14e206/messages
correlation: qa-06442699-013f-493c-93d2-cf9c602d9597

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: e5277b3c-009c-4bb4-aa45-32667fb19871
X-Correlation-Id: qa-06442699-013f-493c-93d2-cf9c602d9597
Content-Type: application/json

--- response: 503 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06442699-013f-493c-93d2-cf9c602d9597
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_9e8a8dcf-b840-4a6c-9812-e7900a14e206/messages","correlationId":"qa-06442699-013f-493c-93d2-cf9c602d9597"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b2663dd8-bb7e-42fc-b934-46963a3e1d22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2663dd8-bb7e-42fc-b934-46963a3e1d22
Content-Type: application/json

--- request body ---
{"handle":"qa-84ed035993c6","password":"****"}

--- response: 200 in 34 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2663dd8-bb7e-42fc-b934-46963a3e1d22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7be84662-0b3e-4460-b061-0d58bcb1a116"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a9513b23-83ec-491c-b9ad-53116eee7dd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9513b23-83ec-491c-b9ad-53116eee7dd5
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a9513b23-83ec-491c-b9ad-53116eee7dd5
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
correlation: qa-e2333125-2dca-4601-8531-95e06704e4da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2333125-2dca-4601-8531-95e06704e4da
Content-Type: application/json

--- request body ---
{"handle":"qa-84ed035993c6","password":"****"}

--- response: 401 in 62 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e2333125-2dca-4601-8531-95e06704e4da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e2333125-2dca-4601-8531-95e06704e4da"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6693a9ae-472b-463e-bb8a-603eb6028bfd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6693a9ae-472b-463e-bb8a-603eb6028bfd
Content-Type: application/json

--- response: 204 in 59 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6693a9ae-472b-463e-bb8a-603eb6028bfd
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
correlation: qa-acc8cd26-3912-4d6a-ac7a-9934fa21d105

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acc8cd26-3912-4d6a-ac7a-9934fa21d105
Content-Type: application/json

--- request body ---
{"handle":"qa-408880703277","password":"****"}

--- response: 401 in 50 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-acc8cd26-3912-4d6a-ac7a-9934fa21d105
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-acc8cd26-3912-4d6a-ac7a-9934fa21d105"}
```
