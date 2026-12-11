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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-a65fd601-1db4-47c2-91c0-7070345481e8` |
| 2 | `POST /v1/accounts` | 201 | 12 | `qa-a448dd07-275c-4a43-b9d5-d24c6cd2bb2c` |
| 3 | `POST /v1/auth/token` | 200 | 15 | `qa-e62ec9f4-e152-4a50-91ac-2181e2926247` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 13 | `qa-de915fa0-1512-418b-9b83-260f56895090` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 8 | `qa-fc92d461-e6a4-401e-8953-5d7b3542f9c2` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 14 | `qa-1cad98e9-97cf-4353-b57e-5b3e61045faf` |
| 7 | `POST /v1/auth/token` | 200 | 17 | `qa-beaf22ad-338a-4c06-b168-e7a70cce56b5` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-15cba286-901c-4ce1-9e34-16112ed5ebed` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-4cf49b89-cd92-403d-b925-2f0be0235008` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-797011b5-8d9e-4f38-a98c-d89dcee48030` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-a758dec2-559b-4b17-bc0c-fb676d89db82` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a65fd601-1db4-47c2-91c0-7070345481e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a65fd601-1db4-47c2-91c0-7070345481e8
Content-Type: application/json

--- request body ---
{"handle":"qa-20624bd4c06f","displayName":"QA 20624bd4c06f","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-a65fd601-1db4-47c2-91c0-7070345481e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-20624bd4c06f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e6212de3-b956-48e6-8063-115e35d713b4","handle":"qa-20624bd4c06f","displayName":"QA 20624bd4c06f","region":"eu","role":"user","createdAt":"2026-12-11T18:22:09.351756837Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a448dd07-275c-4a43-b9d5-d24c6cd2bb2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a448dd07-275c-4a43-b9d5-d24c6cd2bb2c
Content-Type: application/json

--- request body ---
{"handle":"qa-44b66361d249","displayName":"QA 44b66361d249","password":"****","region":"us"}

--- response: 201 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-a448dd07-275c-4a43-b9d5-d24c6cd2bb2c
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
Location: /v1/accounts/qa-44b66361d249
X-Served-Region: us
Content-Length: 181

{"id":"acc_2620875f-f77e-480b-ace9-d2aadf2cb703","handle":"qa-44b66361d249","displayName":"QA 44b66361d249","region":"us","role":"user","createdAt":"2026-12-11T18:22:09.374990223Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e62ec9f4-e152-4a50-91ac-2181e2926247

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e62ec9f4-e152-4a50-91ac-2181e2926247
Content-Type: application/json

--- request body ---
{"handle":"qa-20624bd4c06f","password":"****"}

--- response: 200 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-e62ec9f4-e152-4a50-91ac-2181e2926247
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e6212de3-b956-48e6-8063-115e35d713b4"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-44b66361d249
correlation: qa-de915fa0-1512-418b-9b83-260f56895090

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de915fa0-1512-418b-9b83-260f56895090
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-de915fa0-1512-418b-9b83-260f56895090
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

{"handle":"qa-44b66361d249","displayName":"QA 44b66361d249","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-44b66361d249
correlation: qa-fc92d461-e6a4-401e-8953-5d7b3542f9c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc92d461-e6a4-401e-8953-5d7b3542f9c2
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc92d461-e6a4-401e-8953-5d7b3542f9c2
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

{"handle":"qa-44b66361d249","displayName":"QA 44b66361d249","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-44b66361d249
correlation: qa-1cad98e9-97cf-4353-b57e-5b3e61045faf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cad98e9-97cf-4353-b57e-5b3e61045faf
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-1cad98e9-97cf-4353-b57e-5b3e61045faf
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

{"handle":"qa-44b66361d249","displayName":"QA 44b66361d249","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-beaf22ad-338a-4c06-b168-e7a70cce56b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-beaf22ad-338a-4c06-b168-e7a70cce56b5
Content-Type: application/json

--- request body ---
{"handle":"qa-44b66361d249","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-beaf22ad-338a-4c06-b168-e7a70cce56b5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2620875f-f77e-480b-ace9-d2aadf2cb703"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-15cba286-901c-4ce1-9e34-16112ed5ebed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15cba286-901c-4ce1-9e34-16112ed5ebed
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-15cba286-901c-4ce1-9e34-16112ed5ebed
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
correlation: qa-4cf49b89-cd92-403d-b925-2f0be0235008

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cf49b89-cd92-403d-b925-2f0be0235008
Content-Type: application/json

--- request body ---
{"handle":"qa-44b66361d249","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4cf49b89-cd92-403d-b925-2f0be0235008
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4cf49b89-cd92-403d-b925-2f0be0235008"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-797011b5-8d9e-4f38-a98c-d89dcee48030

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-797011b5-8d9e-4f38-a98c-d89dcee48030
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-797011b5-8d9e-4f38-a98c-d89dcee48030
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
correlation: qa-a758dec2-559b-4b17-bc0c-fb676d89db82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a758dec2-559b-4b17-bc0c-fb676d89db82
Content-Type: application/json

--- request body ---
{"handle":"qa-20624bd4c06f","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a758dec2-559b-4b17-bc0c-fb676d89db82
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a758dec2-559b-4b17-bc0c-fb676d89db82"}
```
