# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 461 | `qa-efead023-0987-43a6-a6e5-b7fa3ba3c594` |
| 2 | `POST /v1/accounts` | 201 | 56 | `qa-ed74bbd8-380c-48e0-b512-67eb05832aac` |
| 3 | `POST /v1/accounts` | 201 | 41 | `qa-f537377d-b108-4c4b-ba97-b5853bfd64d7` |
| 4 | `POST /v1/auth/token` | 200 | 31 | `qa-8a076409-be2b-4efe-b448-3049dbf4795b` |
| 5 | `POST /v1/conversations` | 201 | 48 | `qa-7c5a7c4c-33c4-4097-8bdc-c268b8bd2542` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-4a723f27-141c-422d-92c1-cab891e4c769` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 26 | `qa-2ba54f45-3fed-49d2-bea5-c78d12e16b35` |
| 8 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-0ef86db8-4250-4c6c-82c6-1250453ecf8e` |
| 9 | `POST /v1/auth/token` | 401 | 21 | `qa-8b2629b5-1af1-4eb8-a89b-b43ce5dbf538` |
| 10 | `POST /v1/auth/token` | 200 | 30 | `qa-b1d1526a-e1d3-4ac0-b8db-5aa27fa6ab5a` |
| 11 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-c086db47-d955-409a-8c2a-f52df32c10ef` |
| 12 | `POST /v1/auth/token` | 401 | 4 | `qa-a0aaa5de-edaa-4395-970c-3632f86709ed` |
| 13 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-6de22289-3b83-48a4-b654-9addd0c851d4` |
| 14 | `POST /v1/auth/token` | 401 | 23 | `qa-1cfbcd2e-b0ba-42fd-9851-7ec3fc43317c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-efead023-0987-43a6-a6e5-b7fa3ba3c594

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efead023-0987-43a6-a6e5-b7fa3ba3c594
Content-Type: application/json

--- request body ---
{"handle":"qa-cc4c15a5ba40","displayName":"QA cc4c15a5ba40","password":"****","region":"eu"}

--- response: 201 in 461 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-efead023-0987-43a6-a6e5-b7fa3ba3c594
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Location: /v1/accounts/qa-cc4c15a5ba40
X-Served-Region: eu
Content-Length: 181

{"id":"acc_09d707de-7d5b-4fc3-8485-9094f7789369","handle":"qa-cc4c15a5ba40","displayName":"QA cc4c15a5ba40","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.962608752Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ed74bbd8-380c-48e0-b512-67eb05832aac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed74bbd8-380c-48e0-b512-67eb05832aac
Content-Type: application/json

--- request body ---
{"handle":"qa-5401027c844e","displayName":"QA 5401027c844e","password":"****","region":"eu"}

--- response: 201 in 56 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed74bbd8-380c-48e0-b512-67eb05832aac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Location: /v1/accounts/qa-5401027c844e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4d7e89fc-98e3-420f-bd3c-96c4907c9b46","handle":"qa-5401027c844e","displayName":"QA 5401027c844e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.379297479Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-f537377d-b108-4c4b-ba97-b5853bfd64d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f537377d-b108-4c4b-ba97-b5853bfd64d7
Content-Type: application/json

--- request body ---
{"handle":"qa-fbfa1e28fe49","displayName":"QA fbfa1e28fe49","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f537377d-b108-4c4b-ba97-b5853bfd64d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Location: /v1/accounts/qa-fbfa1e28fe49
X-Served-Region: eu
Content-Length: 181

{"id":"acc_99fb223b-300c-40df-8bed-6596ebcacf77","handle":"qa-fbfa1e28fe49","displayName":"QA fbfa1e28fe49","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.450709021Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-8a076409-be2b-4efe-b448-3049dbf4795b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a076409-be2b-4efe-b448-3049dbf4795b
Content-Type: application/json

--- request body ---
{"handle":"qa-cc4c15a5ba40","password":"****"}

--- response: 200 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a076409-be2b-4efe-b448-3049dbf4795b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_09d707de-7d5b-4fc3-8485-9094f7789369"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-7c5a7c4c-33c4-4097-8bdc-c268b8bd2542

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c5a7c4c-33c4-4097-8bdc-c268b8bd2542
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5401027c844e","subject":"Error contract","message":"Hi"}

--- response: 201 in 48 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c5a7c4c-33c4-4097-8bdc-c268b8bd2542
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
Location: /v1/conversations/cnv_5d938ff7-bbc8-439e-aec7-de0860464d74
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5d938ff7-bbc8-439e-aec7-de0860464d74","subject":"Error contract","status":"open","region":"eu","participants":["qa-cc4c15a5ba40","qa-5401027c844e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:23.551658977Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4a723f27-141c-422d-92c1-cab891e4c769

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a723f27-141c-422d-92c1-cab891e4c769
Content-Type: application/json

--- request body ---
{"handle":"qa-fbfa1e28fe49","password":"****"}

--- response: 200 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a723f27-141c-422d-92c1-cab891e4c769
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_99fb223b-300c-40df-8bed-6596ebcacf77"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_5d938ff7-bbc8-439e-aec7-de0860464d74/messages
correlation: qa-2ba54f45-3fed-49d2-bea5-c78d12e16b35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ba54f45-3fed-49d2-bea5-c78d12e16b35
Content-Type: application/json

--- response: 403 in 26 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2ba54f45-3fed-49d2-bea5-c78d12e16b35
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_5d938ff7-bbc8-439e-aec7-de0860464d74/messages","correlationId":"qa-2ba54f45-3fed-49d2-bea5-c78d12e16b35"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0ef86db8-4250-4c6c-82c6-1250453ecf8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ef86db8-4250-4c6c-82c6-1250453ecf8e
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0ef86db8-4250-4c6c-82c6-1250453ecf8e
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-8b2629b5-1af1-4eb8-a89b-b43ce5dbf538

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b2629b5-1af1-4eb8-a89b-b43ce5dbf538
Content-Type: application/json

--- request body ---
{"handle":"qa-fbfa1e28fe49","password":"****"}

--- response: 401 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b2629b5-1af1-4eb8-a89b-b43ce5dbf538
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8b2629b5-1af1-4eb8-a89b-b43ce5dbf538"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b1d1526a-e1d3-4ac0-b8db-5aa27fa6ab5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1d1526a-e1d3-4ac0-b8db-5aa27fa6ab5a
Content-Type: application/json

--- request body ---
{"handle":"qa-5401027c844e","password":"****"}

--- response: 200 in 30 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1d1526a-e1d3-4ac0-b8db-5aa27fa6ab5a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4d7e89fc-98e3-420f-bd3c-96c4907c9b46"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c086db47-d955-409a-8c2a-f52df32c10ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c086db47-d955-409a-8c2a-f52df32c10ef
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c086db47-d955-409a-8c2a-f52df32c10ef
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-a0aaa5de-edaa-4395-970c-3632f86709ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0aaa5de-edaa-4395-970c-3632f86709ed
Content-Type: application/json

--- request body ---
{"handle":"qa-5401027c844e","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a0aaa5de-edaa-4395-970c-3632f86709ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a0aaa5de-edaa-4395-970c-3632f86709ed"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6de22289-3b83-48a4-b654-9addd0c851d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6de22289-3b83-48a4-b654-9addd0c851d4
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6de22289-3b83-48a4-b654-9addd0c851d4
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-1cfbcd2e-b0ba-42fd-9851-7ec3fc43317c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cfbcd2e-b0ba-42fd-9851-7ec3fc43317c
Content-Type: application/json

--- request body ---
{"handle":"qa-cc4c15a5ba40","password":"****"}

--- response: 401 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1cfbcd2e-b0ba-42fd-9851-7ec3fc43317c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1cfbcd2e-b0ba-42fd-9851-7ec3fc43317c"}
```
