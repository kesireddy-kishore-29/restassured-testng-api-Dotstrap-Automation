# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 592 | `qa-9a256999-d0bb-46a8-99d4-9ea44f5d137f` |
| 2 | `POST /v1/accounts` | 201 | 75 | `qa-bbe3d07e-8fb3-47b4-bac9-f72a3ede100a` |
| 3 | `POST /v1/auth/token` | 200 | 73 | `qa-3c0d6dd4-83e5-4484-8051-ea8703f67616` |
| 4 | `POST /v1/conversations` | 201 | 56 | `qa-5bca3f09-8f29-4b49-837b-ca24bfd17724` |
| 5 | `POST /v1/auth/token` | 400 | 20 | `qa-b492f87d-8722-40cd-a6a5-c1f9c62f4cfe` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-06753cf5-e269-4a2c-bd0f-384d5fb369dd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-ad0bf807-b11f-4e95-a560-3d7a90b1267f` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-5be7f6cd-3364-4927-abaf-83b5c5c851e4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-e5d126a2-0fe2-4191-ada4-060c7a0ea709` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-01ce4a90-1538-462b-a89f-7b11b9f22516` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9a256999-d0bb-46a8-99d4-9ea44f5d137f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a256999-d0bb-46a8-99d4-9ea44f5d137f
Content-Type: application/json

--- request body ---
{"handle":"qa-73899b8afcea","displayName":"QA 73899b8afcea","password":"****","region":"eu"}

--- response: 201 in 592 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a256999-d0bb-46a8-99d4-9ea44f5d137f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 11
Location: /v1/accounts/qa-73899b8afcea
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7e05f021-3348-4013-8440-5ae8173015f1","handle":"qa-73899b8afcea","displayName":"QA 73899b8afcea","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.208132415Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bbe3d07e-8fb3-47b4-bac9-f72a3ede100a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbe3d07e-8fb3-47b4-bac9-f72a3ede100a
Content-Type: application/json

--- request body ---
{"handle":"qa-13b1f4662344","displayName":"QA 13b1f4662344","password":"****","region":"eu"}

--- response: 201 in 75 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbe3d07e-8fb3-47b4-bac9-f72a3ede100a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-13b1f4662344
X-Served-Region: eu
Content-Length: 181

{"id":"acc_689b9749-04f0-4123-8859-5cfe9f820f75","handle":"qa-13b1f4662344","displayName":"QA 13b1f4662344","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.672103348Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3c0d6dd4-83e5-4484-8051-ea8703f67616

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c0d6dd4-83e5-4484-8051-ea8703f67616
Content-Type: application/json

--- request body ---
{"handle":"qa-73899b8afcea","password":"****"}

--- response: 200 in 73 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c0d6dd4-83e5-4484-8051-ea8703f67616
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e05f021-3348-4013-8440-5ae8173015f1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5bca3f09-8f29-4b49-837b-ca24bfd17724

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bca3f09-8f29-4b49-837b-ca24bfd17724
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-13b1f4662344","subject":"Error contract","message":"Hi"}

--- response: 201 in 56 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bca3f09-8f29-4b49-837b-ca24bfd17724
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
Location: /v1/conversations/cnv_d89a0ec2-27fe-4ceb-99a9-51a87e612358
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d89a0ec2-27fe-4ceb-99a9-51a87e612358","subject":"Error contract","status":"open","region":"eu","participants":["qa-73899b8afcea","qa-13b1f4662344"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:20.874052351Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-b492f87d-8722-40cd-a6a5-c1f9c62f4cfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b492f87d-8722-40cd-a6a5-c1f9c62f4cfe
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b492f87d-8722-40cd-a6a5-c1f9c62f4cfe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 10
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-b492f87d-8722-40cd-a6a5-c1f9c62f4cfe"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-06753cf5-e269-4a2c-bd0f-384d5fb369dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06753cf5-e269-4a2c-bd0f-384d5fb369dd
Content-Type: application/json

--- request body ---
{"handle":"qa-13b1f4662344","password":"****"}

--- response: 200 in 36 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-06753cf5-e269-4a2c-bd0f-384d5fb369dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_689b9749-04f0-4123-8859-5cfe9f820f75"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ad0bf807-b11f-4e95-a560-3d7a90b1267f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad0bf807-b11f-4e95-a560-3d7a90b1267f
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ad0bf807-b11f-4e95-a560-3d7a90b1267f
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
correlation: qa-5be7f6cd-3364-4927-abaf-83b5c5c851e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5be7f6cd-3364-4927-abaf-83b5c5c851e4
Content-Type: application/json

--- request body ---
{"handle":"qa-13b1f4662344","password":"****"}

--- response: 401 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5be7f6cd-3364-4927-abaf-83b5c5c851e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5be7f6cd-3364-4927-abaf-83b5c5c851e4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e5d126a2-0fe2-4191-ada4-060c7a0ea709

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5d126a2-0fe2-4191-ada4-060c7a0ea709
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e5d126a2-0fe2-4191-ada4-060c7a0ea709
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
correlation: qa-01ce4a90-1538-462b-a89f-7b11b9f22516

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01ce4a90-1538-462b-a89f-7b11b9f22516
Content-Type: application/json

--- request body ---
{"handle":"qa-73899b8afcea","password":"****"}

--- response: 401 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-01ce4a90-1538-462b-a89f-7b11b9f22516
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-01ce4a90-1538-462b-a89f-7b11b9f22516"}
```
