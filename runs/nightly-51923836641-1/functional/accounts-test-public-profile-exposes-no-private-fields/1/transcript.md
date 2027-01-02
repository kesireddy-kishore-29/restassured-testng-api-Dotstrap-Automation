# Transcript: Anyone signed in sees a public profile with no private fields

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#publicProfileExposesNoPrivateFields` |
| Features | FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-9da28bb4-d503-4e57-81d1-85e680842366` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-93a51b44-eff5-4ec2-b63a-eb06bde8f318` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-add9cac3-df58-4d8f-8ea9-03b49971e251` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 10 | `qa-40421590-5542-4bec-a80b-3ed0e14a66a5` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 15 | `qa-09c1409b-f4ed-4449-b17f-8e4a1ad6851e` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 12 | `qa-85c1bb06-15e0-4c83-a9f9-6cb0b5eb8fdd` |
| 7 | `POST /v1/auth/token` | 200 | 10 | `qa-33c25d13-609e-478c-be37-b68a0d9f0fae` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-d281e448-e720-4fdd-a50e-194080aa3dd6` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-06824828-fffd-49bb-a57c-bd6fb962c4de` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-474f8eca-26f6-4961-be51-9bdcdc273cc1` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-5ac51aa6-4f25-4da4-98f9-2f30fcb23662` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9da28bb4-d503-4e57-81d1-85e680842366

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9da28bb4-d503-4e57-81d1-85e680842366
Content-Type: application/json

--- request body ---
{"handle":"qa-f4bd44f3cb15","displayName":"QA f4bd44f3cb15","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-9da28bb4-d503-4e57-81d1-85e680842366
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Location: /v1/accounts/qa-f4bd44f3cb15
X-Served-Region: eu
Content-Length: 181

{"id":"acc_da2114f6-80d5-40b5-a843-91d7c9642108","handle":"qa-f4bd44f3cb15","displayName":"QA f4bd44f3cb15","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.465417875Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-93a51b44-eff5-4ec2-b63a-eb06bde8f318

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93a51b44-eff5-4ec2-b63a-eb06bde8f318
Content-Type: application/json

--- request body ---
{"handle":"qa-70efb557b0a1","displayName":"QA 70efb557b0a1","password":"****","region":"us"}

--- response: 201 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-93a51b44-eff5-4ec2-b63a-eb06bde8f318
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-70efb557b0a1
X-Served-Region: us
Content-Length: 181

{"id":"acc_9989fa8b-520a-4395-8add-62fe23da2a7e","handle":"qa-70efb557b0a1","displayName":"QA 70efb557b0a1","region":"us","role":"user","createdAt":"2026-12-26T08:47:52.485394058Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-add9cac3-df58-4d8f-8ea9-03b49971e251

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-add9cac3-df58-4d8f-8ea9-03b49971e251
Content-Type: application/json

--- request body ---
{"handle":"qa-f4bd44f3cb15","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-add9cac3-df58-4d8f-8ea9-03b49971e251
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_da2114f6-80d5-40b5-a843-91d7c9642108"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-70efb557b0a1
correlation: qa-40421590-5542-4bec-a80b-3ed0e14a66a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40421590-5542-4bec-a80b-3ed0e14a66a5
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-40421590-5542-4bec-a80b-3ed0e14a66a5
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
Content-Length: 74

{"handle":"qa-70efb557b0a1","displayName":"QA 70efb557b0a1","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-70efb557b0a1
correlation: qa-09c1409b-f4ed-4449-b17f-8e4a1ad6851e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09c1409b-f4ed-4449-b17f-8e4a1ad6851e
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-09c1409b-f4ed-4449-b17f-8e4a1ad6851e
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

{"handle":"qa-70efb557b0a1","displayName":"QA 70efb557b0a1","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-70efb557b0a1
correlation: qa-85c1bb06-15e0-4c83-a9f9-6cb0b5eb8fdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85c1bb06-15e0-4c83-a9f9-6cb0b5eb8fdd
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-85c1bb06-15e0-4c83-a9f9-6cb0b5eb8fdd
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
Content-Length: 74

{"handle":"qa-70efb557b0a1","displayName":"QA 70efb557b0a1","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-33c25d13-609e-478c-be37-b68a0d9f0fae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33c25d13-609e-478c-be37-b68a0d9f0fae
Content-Type: application/json

--- request body ---
{"handle":"qa-70efb557b0a1","password":"****"}

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-33c25d13-609e-478c-be37-b68a0d9f0fae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9989fa8b-520a-4395-8add-62fe23da2a7e"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d281e448-e720-4fdd-a50e-194080aa3dd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d281e448-e720-4fdd-a50e-194080aa3dd6
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d281e448-e720-4fdd-a50e-194080aa3dd6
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
correlation: qa-06824828-fffd-49bb-a57c-bd6fb962c4de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06824828-fffd-49bb-a57c-bd6fb962c4de
Content-Type: application/json

--- request body ---
{"handle":"qa-70efb557b0a1","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06824828-fffd-49bb-a57c-bd6fb962c4de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-06824828-fffd-49bb-a57c-bd6fb962c4de"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-474f8eca-26f6-4961-be51-9bdcdc273cc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-474f8eca-26f6-4961-be51-9bdcdc273cc1
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-474f8eca-26f6-4961-be51-9bdcdc273cc1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-5ac51aa6-4f25-4da4-98f9-2f30fcb23662

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ac51aa6-4f25-4da4-98f9-2f30fcb23662
Content-Type: application/json

--- request body ---
{"handle":"qa-f4bd44f3cb15","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5ac51aa6-4f25-4da4-98f9-2f30fcb23662
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5ac51aa6-4f25-4da4-98f9-2f30fcb23662"}
```
