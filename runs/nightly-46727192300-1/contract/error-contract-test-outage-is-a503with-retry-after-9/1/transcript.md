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
| 1 | `POST /v1/accounts` | 201 | 59 | `qa-f574a0f8-4beb-4d32-8000-a5aa0099d462` |
| 2 | `POST /v1/accounts` | 201 | 54 | `qa-c6143a8c-fd98-42e5-8cc1-6fe25fef8828` |
| 3 | `POST /v1/auth/token` | 200 | 54 | `qa-75b1ddf2-db02-4295-82d9-906c508973af` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-10e3ecc9-0e97-4aec-a079-1ef3a87ca4f5` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 29 | `qa-af8c3b8b-e3d2-4fe6-a6ff-bcd874a297fe` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-41871969-52f6-4b2e-8e03-794d529d7ef1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 41 | `qa-28e9c254-e418-4963-be2a-659611e3078b` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-92e587b6-fa91-4e33-9d10-97a73d153892` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-583ad2df-edc5-45e1-8dc7-d9aba2f13441` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-719b873c-5d07-4952-b836-55156b7cb983` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f574a0f8-4beb-4d32-8000-a5aa0099d462

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f574a0f8-4beb-4d32-8000-a5aa0099d462
Content-Type: application/json

--- request body ---
{"handle":"qa-850136c6551a","displayName":"QA 850136c6551a","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f574a0f8-4beb-4d32-8000-a5aa0099d462
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 7
Location: /v1/accounts/qa-850136c6551a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_52aed998-0ec2-4440-ab85-e67879b6b2e5","handle":"qa-850136c6551a","displayName":"QA 850136c6551a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.473870912Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c6143a8c-fd98-42e5-8cc1-6fe25fef8828

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6143a8c-fd98-42e5-8cc1-6fe25fef8828
Content-Type: application/json

--- request body ---
{"handle":"qa-96f45d65b7a8","displayName":"QA 96f45d65b7a8","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6143a8c-fd98-42e5-8cc1-6fe25fef8828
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
Location: /v1/accounts/qa-96f45d65b7a8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a93e7dfb-c0ab-4cea-98f8-74a2f0e9c02a","handle":"qa-96f45d65b7a8","displayName":"QA 96f45d65b7a8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.546562366Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-75b1ddf2-db02-4295-82d9-906c508973af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75b1ddf2-db02-4295-82d9-906c508973af
Content-Type: application/json

--- request body ---
{"handle":"qa-850136c6551a","password":"****"}

--- response: 200 in 54 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-75b1ddf2-db02-4295-82d9-906c508973af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_52aed998-0ec2-4440-ab85-e67879b6b2e5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-10e3ecc9-0e97-4aec-a079-1ef3a87ca4f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10e3ecc9-0e97-4aec-a079-1ef3a87ca4f5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-96f45d65b7a8","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-10e3ecc9-0e97-4aec-a079-1ef3a87ca4f5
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
Location: /v1/conversations/cnv_a613a82a-3efd-4278-8b24-e659b70963e6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a613a82a-3efd-4278-8b24-e659b70963e6","subject":"Error contract","status":"open","region":"eu","participants":["qa-850136c6551a","qa-96f45d65b7a8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.668754765Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_a613a82a-3efd-4278-8b24-e659b70963e6/messages
correlation: qa-af8c3b8b-e3d2-4fe6-a6ff-bcd874a297fe

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 5a68c88d-e342-49ab-861c-a4edf7cb3d77
X-Correlation-Id: qa-af8c3b8b-e3d2-4fe6-a6ff-bcd874a297fe
Content-Type: application/json

--- response: 503 in 29 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af8c3b8b-e3d2-4fe6-a6ff-bcd874a297fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_a613a82a-3efd-4278-8b24-e659b70963e6/messages","correlationId":"qa-af8c3b8b-e3d2-4fe6-a6ff-bcd874a297fe"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-41871969-52f6-4b2e-8e03-794d529d7ef1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41871969-52f6-4b2e-8e03-794d529d7ef1
Content-Type: application/json

--- request body ---
{"handle":"qa-96f45d65b7a8","password":"****"}

--- response: 200 in 34 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-41871969-52f6-4b2e-8e03-794d529d7ef1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a93e7dfb-c0ab-4cea-98f8-74a2f0e9c02a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-28e9c254-e418-4963-be2a-659611e3078b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28e9c254-e418-4963-be2a-659611e3078b
Content-Type: application/json

--- response: 204 in 41 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-28e9c254-e418-4963-be2a-659611e3078b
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
correlation: qa-92e587b6-fa91-4e33-9d10-97a73d153892

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92e587b6-fa91-4e33-9d10-97a73d153892
Content-Type: application/json

--- request body ---
{"handle":"qa-96f45d65b7a8","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-92e587b6-fa91-4e33-9d10-97a73d153892
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-92e587b6-fa91-4e33-9d10-97a73d153892"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-583ad2df-edc5-45e1-8dc7-d9aba2f13441

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-583ad2df-edc5-45e1-8dc7-d9aba2f13441
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-583ad2df-edc5-45e1-8dc7-d9aba2f13441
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
correlation: qa-719b873c-5d07-4952-b836-55156b7cb983

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-719b873c-5d07-4952-b836-55156b7cb983
Content-Type: application/json

--- request body ---
{"handle":"qa-850136c6551a","password":"****"}

--- response: 401 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-719b873c-5d07-4952-b836-55156b7cb983
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-719b873c-5d07-4952-b836-55156b7cb983"}
```
