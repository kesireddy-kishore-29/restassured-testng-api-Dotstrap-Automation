# Transcript: A new account can sign in and read itself back

| | |
|---|---|
| Test | `com.qaautomation.tests.smoke.HealthSmokeTest#newAccountCanSignInAndReadItself` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 350 | `qa-3243290b-5b33-402f-bcb7-198678e4763b` |
| 2 | `POST /v1/auth/token` | 200 | 35 | `qa-fde2355b-b3a2-4d18-9216-7d1b4a99a93c` |
| 3 | `GET /v1/accounts/me` | 200 | 54 | `qa-2b9ea35c-5b99-42fa-aacd-91c1e2addbeb` |
| 4 | `GET /v1/accounts/me` | 200 | 28 | `qa-dcacd40d-1894-4a68-92fe-adc44c722315` |
| 5 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-16438e6b-b4da-43b1-bcbe-1f7423047b75` |
| 6 | `POST /v1/auth/token` | 401 | 19 | `qa-f726a34e-df5c-4d3f-9b3b-3b783a034e56` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3243290b-5b33-402f-bcb7-198678e4763b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3243290b-5b33-402f-bcb7-198678e4763b
Content-Type: application/json

--- request body ---
{"handle":"qa-5b13da052266","displayName":"QA 5b13da052266","password":"****","region":"eu"}

--- response: 201 in 350 ms ---
Date: Fri, 01 Jan 2027 09:55:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-3243290b-5b33-402f-bcb7-198678e4763b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-5b13da052266
X-Served-Region: eu
Content-Length: 181

{"id":"acc_30d19196-6945-4e02-8902-6c484672adf2","handle":"qa-5b13da052266","displayName":"QA 5b13da052266","region":"eu","role":"user","createdAt":"2027-01-01T09:55:06.601139615Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-fde2355b-b3a2-4d18-9216-7d1b4a99a93c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fde2355b-b3a2-4d18-9216-7d1b4a99a93c
Content-Type: application/json

--- request body ---
{"handle":"qa-5b13da052266","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 01 Jan 2027 09:55:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-fde2355b-b3a2-4d18-9216-7d1b4a99a93c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_30d19196-6945-4e02-8902-6c484672adf2"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-2b9ea35c-5b99-42fa-aacd-91c1e2addbeb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b9ea35c-5b99-42fa-aacd-91c1e2addbeb
Content-Type: application/json

--- response: 200 in 54 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b9ea35c-5b99-42fa-aacd-91c1e2addbeb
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

{"id":"acc_30d19196-6945-4e02-8902-6c484672adf2","handle":"qa-5b13da052266","displayName":"QA 5b13da052266","region":"eu","role":"user","createdAt":"2027-01-01T09:55:06.601139615Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-dcacd40d-1894-4a68-92fe-adc44c722315

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcacd40d-1894-4a68-92fe-adc44c722315
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcacd40d-1894-4a68-92fe-adc44c722315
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
Content-Length: 181

{"id":"acc_30d19196-6945-4e02-8902-6c484672adf2","handle":"qa-5b13da052266","displayName":"QA 5b13da052266","region":"eu","role":"user","createdAt":"2027-01-01T09:55:06.601139615Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-16438e6b-b4da-43b1-bcbe-1f7423047b75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16438e6b-b4da-43b1-bcbe-1f7423047b75
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: text/plain
X-Correlation-Id: qa-16438e6b-b4da-43b1-bcbe-1f7423047b75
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f726a34e-df5c-4d3f-9b3b-3b783a034e56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f726a34e-df5c-4d3f-9b3b-3b783a034e56
Content-Type: application/json

--- request body ---
{"handle":"qa-5b13da052266","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f726a34e-df5c-4d3f-9b3b-3b783a034e56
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f726a34e-df5c-4d3f-9b3b-3b783a034e56"}
```
