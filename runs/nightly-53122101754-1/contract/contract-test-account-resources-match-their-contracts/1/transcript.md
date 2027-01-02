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
| 1 | `POST /v1/accounts` | 201 | 347 | `qa-074d9177-d214-4e4b-a9af-53c1359c74eb` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-6efc757f-3470-4598-9636-ccd61d07ab7c` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-5894428d-12e7-4615-a955-54350c1ff2b5` |
| 4 | `POST /v1/auth/token` | 200 | 57 | `qa-55a1faa8-0cb3-4ab9-96fa-09efa862380c` |
| 5 | `GET /v1/accounts/me` | 200 | 15 | `qa-65231483-740e-42bd-8f2c-c2ccf7876b8a` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 58 | `qa-f76d5b3e-04d8-4449-9e43-ee29cfb87795` |
| 7 | `POST /v1/auth/token` | 200 | 12 | `qa-efa580e1-c151-4ff8-9ed9-fe986440ad67` |
| 8 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-26ca4e21-84b9-4b2b-92de-42b5b9af9b58` |
| 9 | `POST /v1/auth/token` | 401 | 18 | `qa-469d158f-c753-419a-b3b8-b25615387a94` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-676d4efe-4ecb-42db-9801-053882ec3e0b` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-0101012e-b476-4b90-a33b-70ee3da33cf4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-074d9177-d214-4e4b-a9af-53c1359c74eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-074d9177-d214-4e4b-a9af-53c1359c74eb
Content-Type: application/json

--- request body ---
{"handle":"qa-8f2c63ad2c87","displayName":"QA 8f2c63ad2c87","password":"****","region":"eu"}

--- response: 201 in 347 ms ---
Date: Fri, 01 Jan 2027 09:55:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-074d9177-d214-4e4b-a9af-53c1359c74eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-8f2c63ad2c87
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f8403f32-fb44-4394-b765-5a8632398025","handle":"qa-8f2c63ad2c87","displayName":"QA 8f2c63ad2c87","region":"eu","role":"user","createdAt":"2027-01-01T09:55:06.598521805Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6efc757f-3470-4598-9636-ccd61d07ab7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6efc757f-3470-4598-9636-ccd61d07ab7c
Content-Type: application/json

--- request body ---
{"handle":"qa-0533d60516e3","displayName":"QA 0533d60516e3","password":"****","region":"us"}

--- response: 201 in 47 ms ---
Date: Fri, 01 Jan 2027 09:55:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-6efc757f-3470-4598-9636-ccd61d07ab7c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-0533d60516e3
X-Served-Region: us
Content-Length: 181

{"id":"acc_64cb81a0-7474-4f6e-b956-7be43ecf445d","handle":"qa-0533d60516e3","displayName":"QA 0533d60516e3","region":"us","role":"user","createdAt":"2027-01-01T09:55:06.954574954Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5894428d-12e7-4615-a955-54350c1ff2b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5894428d-12e7-4615-a955-54350c1ff2b5
Content-Type: application/json

--- request body ---
{"handle":"qa-8f2c63ad2c87","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 01 Jan 2027 09:55:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-5894428d-12e7-4615-a955-54350c1ff2b5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f8403f32-fb44-4394-b765-5a8632398025"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-55a1faa8-0cb3-4ab9-96fa-09efa862380c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55a1faa8-0cb3-4ab9-96fa-09efa862380c
Content-Type: application/json

--- request body ---
{"handle":"qa-8f2c63ad2c87","password":"****"}

--- response: 200 in 57 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-55a1faa8-0cb3-4ab9-96fa-09efa862380c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f8403f32-fb44-4394-b765-5a8632398025"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-65231483-740e-42bd-8f2c-c2ccf7876b8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65231483-740e-42bd-8f2c-c2ccf7876b8a
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-65231483-740e-42bd-8f2c-c2ccf7876b8a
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

{"id":"acc_f8403f32-fb44-4394-b765-5a8632398025","handle":"qa-8f2c63ad2c87","displayName":"QA 8f2c63ad2c87","region":"eu","role":"user","createdAt":"2027-01-01T09:55:06.598521805Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-0533d60516e3
correlation: qa-f76d5b3e-04d8-4449-9e43-ee29cfb87795

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f76d5b3e-04d8-4449-9e43-ee29cfb87795
Content-Type: application/json

--- response: 200 in 58 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-f76d5b3e-04d8-4449-9e43-ee29cfb87795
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

{"handle":"qa-0533d60516e3","displayName":"QA 0533d60516e3","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-efa580e1-c151-4ff8-9ed9-fe986440ad67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efa580e1-c151-4ff8-9ed9-fe986440ad67
Content-Type: application/json

--- request body ---
{"handle":"qa-0533d60516e3","password":"****"}

--- response: 200 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-efa580e1-c151-4ff8-9ed9-fe986440ad67
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_64cb81a0-7474-4f6e-b956-7be43ecf445d"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-26ca4e21-84b9-4b2b-92de-42b5b9af9b58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26ca4e21-84b9-4b2b-92de-42b5b9af9b58
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: text/plain
X-Correlation-Id: qa-26ca4e21-84b9-4b2b-92de-42b5b9af9b58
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
correlation: qa-469d158f-c753-419a-b3b8-b25615387a94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-469d158f-c753-419a-b3b8-b25615387a94
Content-Type: application/json

--- request body ---
{"handle":"qa-0533d60516e3","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-469d158f-c753-419a-b3b8-b25615387a94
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-469d158f-c753-419a-b3b8-b25615387a94"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-676d4efe-4ecb-42db-9801-053882ec3e0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-676d4efe-4ecb-42db-9801-053882ec3e0b
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: text/plain
X-Correlation-Id: qa-676d4efe-4ecb-42db-9801-053882ec3e0b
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
correlation: qa-0101012e-b476-4b90-a33b-70ee3da33cf4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0101012e-b476-4b90-a33b-70ee3da33cf4
Content-Type: application/json

--- request body ---
{"handle":"qa-8f2c63ad2c87","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0101012e-b476-4b90-a33b-70ee3da33cf4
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0101012e-b476-4b90-a33b-70ee3da33cf4"}
```
