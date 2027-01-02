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
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-a4d0e757-81d0-4b73-a657-e023044c5861` |
| 2 | `POST /v1/accounts` | 201 | 10 | `qa-a1ea477e-a824-4b30-9676-a43066df74f3` |
| 3 | `POST /v1/auth/token` | 200 | 9 | `qa-21326ea1-91f8-4c5f-ba90-441e7baa5db0` |
| 4 | `POST /v1/auth/token` | 200 | 9 | `qa-00f76aa5-00c4-4107-87ac-abc52fde80fb` |
| 5 | `GET /v1/accounts/me` | 200 | 4 | `qa-49ecb2ec-60d7-4966-b84a-74a96d439282` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 10 | `qa-2ae41d36-e346-4951-9ae6-f97a36577c4e` |
| 7 | `POST /v1/auth/token` | 200 | 15 | `qa-d609d808-ffe1-40ae-b889-7797922a3cbf` |
| 8 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-7978d6ad-bb59-4ea0-9d18-b45e23a9aa5e` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-ce47e198-c4d8-4053-8cec-dbac6d896c7c` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-35d43fb0-98b3-486a-8ac3-856764b30701` |
| 11 | `POST /v1/auth/token` | 401 | 11 | `qa-9b833c85-67f2-4fba-bf59-ab27552ae1c0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a4d0e757-81d0-4b73-a657-e023044c5861

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4d0e757-81d0-4b73-a657-e023044c5861
Content-Type: application/json

--- request body ---
{"handle":"qa-a19c9e7f5ce8","displayName":"QA a19c9e7f5ce8","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4d0e757-81d0-4b73-a657-e023044c5861
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 7
Location: /v1/accounts/qa-a19c9e7f5ce8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb1b603b-cbbc-43aa-9fec-0c46f0eaafd5","handle":"qa-a19c9e7f5ce8","displayName":"QA a19c9e7f5ce8","region":"eu","role":"user","createdAt":"2027-01-02T09:20:02.052705275Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a1ea477e-a824-4b30-9676-a43066df74f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1ea477e-a824-4b30-9676-a43066df74f3
Content-Type: application/json

--- request body ---
{"handle":"qa-9b0f8076498a","displayName":"QA 9b0f8076498a","password":"****","region":"us"}

--- response: 201 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1ea477e-a824-4b30-9676-a43066df74f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 7
Location: /v1/accounts/qa-9b0f8076498a
X-Served-Region: us
Content-Length: 181

{"id":"acc_7c593138-d5ec-4ee7-9481-2c8bc5780a33","handle":"qa-9b0f8076498a","displayName":"QA 9b0f8076498a","region":"us","role":"user","createdAt":"2027-01-02T09:20:02.067604699Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-21326ea1-91f8-4c5f-ba90-441e7baa5db0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21326ea1-91f8-4c5f-ba90-441e7baa5db0
Content-Type: application/json

--- request body ---
{"handle":"qa-a19c9e7f5ce8","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-21326ea1-91f8-4c5f-ba90-441e7baa5db0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eb1b603b-cbbc-43aa-9fec-0c46f0eaafd5"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-00f76aa5-00c4-4107-87ac-abc52fde80fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00f76aa5-00c4-4107-87ac-abc52fde80fb
Content-Type: application/json

--- request body ---
{"handle":"qa-a19c9e7f5ce8","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-00f76aa5-00c4-4107-87ac-abc52fde80fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eb1b603b-cbbc-43aa-9fec-0c46f0eaafd5"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-49ecb2ec-60d7-4966-b84a-74a96d439282

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49ecb2ec-60d7-4966-b84a-74a96d439282
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-49ecb2ec-60d7-4966-b84a-74a96d439282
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

{"id":"acc_eb1b603b-cbbc-43aa-9fec-0c46f0eaafd5","handle":"qa-a19c9e7f5ce8","displayName":"QA a19c9e7f5ce8","region":"eu","role":"user","createdAt":"2027-01-02T09:20:02.052705275Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-9b0f8076498a
correlation: qa-2ae41d36-e346-4951-9ae6-f97a36577c4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ae41d36-e346-4951-9ae6-f97a36577c4e
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ae41d36-e346-4951-9ae6-f97a36577c4e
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

{"handle":"qa-9b0f8076498a","displayName":"QA 9b0f8076498a","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-d609d808-ffe1-40ae-b889-7797922a3cbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d609d808-ffe1-40ae-b889-7797922a3cbf
Content-Type: application/json

--- request body ---
{"handle":"qa-9b0f8076498a","password":"****"}

--- response: 200 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-d609d808-ffe1-40ae-b889-7797922a3cbf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7c593138-d5ec-4ee7-9481-2c8bc5780a33"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7978d6ad-bb59-4ea0-9d18-b45e23a9aa5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7978d6ad-bb59-4ea0-9d18-b45e23a9aa5e
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7978d6ad-bb59-4ea0-9d18-b45e23a9aa5e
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
correlation: qa-ce47e198-c4d8-4053-8cec-dbac6d896c7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce47e198-c4d8-4053-8cec-dbac6d896c7c
Content-Type: application/json

--- request body ---
{"handle":"qa-9b0f8076498a","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce47e198-c4d8-4053-8cec-dbac6d896c7c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce47e198-c4d8-4053-8cec-dbac6d896c7c"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-35d43fb0-98b3-486a-8ac3-856764b30701

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35d43fb0-98b3-486a-8ac3-856764b30701
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-35d43fb0-98b3-486a-8ac3-856764b30701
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
correlation: qa-9b833c85-67f2-4fba-bf59-ab27552ae1c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b833c85-67f2-4fba-bf59-ab27552ae1c0
Content-Type: application/json

--- request body ---
{"handle":"qa-a19c9e7f5ce8","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b833c85-67f2-4fba-bf59-ab27552ae1c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9b833c85-67f2-4fba-bf59-ab27552ae1c0"}
```
