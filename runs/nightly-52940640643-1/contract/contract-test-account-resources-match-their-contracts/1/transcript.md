# Transcript: Account, token and public profile match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#accountResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01, FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 261 | `qa-d3906219-0ca2-4831-bba5-17c00bb8e521` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-ed33aca4-3346-4d84-8435-ddbfb51f03ac` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-ac038ede-2101-4a23-90eb-0aeb5887fa30` |
| 4 | `POST /v1/auth/token` | 200 | 32 | `qa-d91e7da9-ac64-4fc4-8013-c3e7f31b4e90` |
| 5 | `GET /v1/accounts/me` | 200 | 11 | `qa-caa32908-1d33-47eb-957d-14183b6f2f2a` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 24 | `qa-427dcb04-d01e-4cff-8583-b934f278471b` |
| 7 | `POST /v1/auth/token` | 200 | 10 | `qa-dc854b73-c801-4737-a88a-cadd4cf4a8ef` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-db68e15a-31c2-4412-aef7-ab1e64e50320` |
| 9 | `POST /v1/auth/token` | 401 | 13 | `qa-64ac7375-deb5-4743-be5a-08fff84fc848` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-384b3e48-7d61-4957-8d8a-2f83260752f3` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-71a464f9-d682-4283-8b38-f9906d6a7754` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d3906219-0ca2-4831-bba5-17c00bb8e521

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3906219-0ca2-4831-bba5-17c00bb8e521
Content-Type: application/json

--- request body ---
{"handle":"qa-d387e33d285f","displayName":"QA d387e33d285f","password":"****","region":"eu"}

--- response: 201 in 261 ms ---
Date: Thu, 31 Dec 2026 09:35:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3906219-0ca2-4831-bba5-17c00bb8e521
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-d387e33d285f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cc67ff34-6954-4dc1-a67b-be398aaa5253","handle":"qa-d387e33d285f","displayName":"QA d387e33d285f","region":"eu","role":"user","createdAt":"2026-12-31T09:35:15.814664992Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ed33aca4-3346-4d84-8435-ddbfb51f03ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed33aca4-3346-4d84-8435-ddbfb51f03ac
Content-Type: application/json

--- request body ---
{"handle":"qa-214a36472638","displayName":"QA 214a36472638","password":"****","region":"us"}

--- response: 201 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed33aca4-3346-4d84-8435-ddbfb51f03ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-214a36472638
X-Served-Region: us
Content-Length: 181

{"id":"acc_0394a651-2f8e-46a8-b242-991701ddfd33","handle":"qa-214a36472638","displayName":"QA 214a36472638","region":"us","role":"user","createdAt":"2026-12-31T09:35:16.068936742Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ac038ede-2101-4a23-90eb-0aeb5887fa30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac038ede-2101-4a23-90eb-0aeb5887fa30
Content-Type: application/json

--- request body ---
{"handle":"qa-d387e33d285f","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac038ede-2101-4a23-90eb-0aeb5887fa30
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cc67ff34-6954-4dc1-a67b-be398aaa5253"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-d91e7da9-ac64-4fc4-8013-c3e7f31b4e90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d91e7da9-ac64-4fc4-8013-c3e7f31b4e90
Content-Type: application/json

--- request body ---
{"handle":"qa-d387e33d285f","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-d91e7da9-ac64-4fc4-8013-c3e7f31b4e90
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cc67ff34-6954-4dc1-a67b-be398aaa5253"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-caa32908-1d33-47eb-957d-14183b6f2f2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caa32908-1d33-47eb-957d-14183b6f2f2a
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-caa32908-1d33-47eb-957d-14183b6f2f2a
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
Content-Length: 181

{"id":"acc_cc67ff34-6954-4dc1-a67b-be398aaa5253","handle":"qa-d387e33d285f","displayName":"QA d387e33d285f","region":"eu","role":"user","createdAt":"2026-12-31T09:35:15.814664992Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-214a36472638
correlation: qa-427dcb04-d01e-4cff-8583-b934f278471b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-427dcb04-d01e-4cff-8583-b934f278471b
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-427dcb04-d01e-4cff-8583-b934f278471b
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
Content-Length: 74

{"handle":"qa-214a36472638","displayName":"QA 214a36472638","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-dc854b73-c801-4737-a88a-cadd4cf4a8ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc854b73-c801-4737-a88a-cadd4cf4a8ef
Content-Type: application/json

--- request body ---
{"handle":"qa-214a36472638","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc854b73-c801-4737-a88a-cadd4cf4a8ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0394a651-2f8e-46a8-b242-991701ddfd33"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db68e15a-31c2-4412-aef7-ab1e64e50320

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db68e15a-31c2-4412-aef7-ab1e64e50320
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db68e15a-31c2-4412-aef7-ab1e64e50320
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
X-Served-Region: us
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-64ac7375-deb5-4743-be5a-08fff84fc848

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64ac7375-deb5-4743-be5a-08fff84fc848
Content-Type: application/json

--- request body ---
{"handle":"qa-214a36472638","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-64ac7375-deb5-4743-be5a-08fff84fc848
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-64ac7375-deb5-4743-be5a-08fff84fc848"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-384b3e48-7d61-4957-8d8a-2f83260752f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-384b3e48-7d61-4957-8d8a-2f83260752f3
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-384b3e48-7d61-4957-8d8a-2f83260752f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-71a464f9-d682-4283-8b38-f9906d6a7754

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71a464f9-d682-4283-8b38-f9906d6a7754
Content-Type: application/json

--- request body ---
{"handle":"qa-d387e33d285f","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-71a464f9-d682-4283-8b38-f9906d6a7754
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-71a464f9-d682-4283-8b38-f9906d6a7754"}
```
