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
| 1 | `POST /v1/accounts` | 201 | 381 | `qa-ace462f2-03ec-46ba-9aa6-fccf315aa3af` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-8269c101-7faf-4f4f-a6f1-d3794db7cf6e` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-63bb13bf-0487-4b41-acf2-d049898f865d` |
| 4 | `POST /v1/auth/token` | 200 | 25 | `qa-d14d48e3-f4ee-4cbe-928e-4cad46d8a234` |
| 5 | `GET /v1/accounts/me` | 200 | 45 | `qa-f8331b68-53b5-4376-9db6-fda11a24033e` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 37 | `qa-f9fa675f-9330-40af-9531-e110642832c1` |
| 7 | `POST /v1/auth/token` | 200 | 9 | `qa-506609d5-5579-4209-a37d-5b6f1af0ca6c` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-c9c9161c-276a-42b5-84ab-f991cf60e778` |
| 9 | `POST /v1/auth/token` | 401 | 13 | `qa-396c841e-f217-4018-9178-2426ef3fc8da` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-982d26fc-19dc-42c7-a221-e838e420eae7` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-1bd6576b-835f-4dd2-8f8e-ad47badde95c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ace462f2-03ec-46ba-9aa6-fccf315aa3af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ace462f2-03ec-46ba-9aa6-fccf315aa3af
Content-Type: application/json

--- request body ---
{"handle":"qa-f6cdb543f7f6","displayName":"QA f6cdb543f7f6","password":"****","region":"eu"}

--- response: 201 in 381 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ace462f2-03ec-46ba-9aa6-fccf315aa3af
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
Location: /v1/accounts/qa-f6cdb543f7f6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc7857a3-0816-4972-8048-0c5f34d93ca8","handle":"qa-f6cdb543f7f6","displayName":"QA f6cdb543f7f6","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.459079108Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8269c101-7faf-4f4f-a6f1-d3794db7cf6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8269c101-7faf-4f4f-a6f1-d3794db7cf6e
Content-Type: application/json

--- request body ---
{"handle":"qa-9cbd657197ad","displayName":"QA 9cbd657197ad","password":"****","region":"us"}

--- response: 201 in 41 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8269c101-7faf-4f4f-a6f1-d3794db7cf6e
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
Location: /v1/accounts/qa-9cbd657197ad
X-Served-Region: us
Content-Length: 181

{"id":"acc_6f8fff01-20bb-4d79-8019-4ccd69783f08","handle":"qa-9cbd657197ad","displayName":"QA 9cbd657197ad","region":"us","role":"user","createdAt":"2026-12-29T09:44:20.874250214Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-63bb13bf-0487-4b41-acf2-d049898f865d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63bb13bf-0487-4b41-acf2-d049898f865d
Content-Type: application/json

--- request body ---
{"handle":"qa-f6cdb543f7f6","password":"****"}

--- response: 200 in 39 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-63bb13bf-0487-4b41-acf2-d049898f865d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dc7857a3-0816-4972-8048-0c5f34d93ca8"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-d14d48e3-f4ee-4cbe-928e-4cad46d8a234

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d14d48e3-f4ee-4cbe-928e-4cad46d8a234
Content-Type: application/json

--- request body ---
{"handle":"qa-f6cdb543f7f6","password":"****"}

--- response: 200 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d14d48e3-f4ee-4cbe-928e-4cad46d8a234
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dc7857a3-0816-4972-8048-0c5f34d93ca8"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-f8331b68-53b5-4376-9db6-fda11a24033e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8331b68-53b5-4376-9db6-fda11a24033e
Content-Type: application/json

--- response: 200 in 45 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8331b68-53b5-4376-9db6-fda11a24033e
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

{"id":"acc_dc7857a3-0816-4972-8048-0c5f34d93ca8","handle":"qa-f6cdb543f7f6","displayName":"QA f6cdb543f7f6","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.459079108Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-9cbd657197ad
correlation: qa-f9fa675f-9330-40af-9531-e110642832c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9fa675f-9330-40af-9531-e110642832c1
Content-Type: application/json

--- response: 200 in 37 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9fa675f-9330-40af-9531-e110642832c1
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

{"handle":"qa-9cbd657197ad","displayName":"QA 9cbd657197ad","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-506609d5-5579-4209-a37d-5b6f1af0ca6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-506609d5-5579-4209-a37d-5b6f1af0ca6c
Content-Type: application/json

--- request body ---
{"handle":"qa-9cbd657197ad","password":"****"}

--- response: 200 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-506609d5-5579-4209-a37d-5b6f1af0ca6c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6f8fff01-20bb-4d79-8019-4ccd69783f08"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c9c9161c-276a-42b5-84ab-f991cf60e778

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9c9161c-276a-42b5-84ab-f991cf60e778
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c9c9161c-276a-42b5-84ab-f991cf60e778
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
correlation: qa-396c841e-f217-4018-9178-2426ef3fc8da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-396c841e-f217-4018-9178-2426ef3fc8da
Content-Type: application/json

--- request body ---
{"handle":"qa-9cbd657197ad","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-396c841e-f217-4018-9178-2426ef3fc8da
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-396c841e-f217-4018-9178-2426ef3fc8da"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-982d26fc-19dc-42c7-a221-e838e420eae7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-982d26fc-19dc-42c7-a221-e838e420eae7
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-982d26fc-19dc-42c7-a221-e838e420eae7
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
correlation: qa-1bd6576b-835f-4dd2-8f8e-ad47badde95c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bd6576b-835f-4dd2-8f8e-ad47badde95c
Content-Type: application/json

--- request body ---
{"handle":"qa-f6cdb543f7f6","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1bd6576b-835f-4dd2-8f8e-ad47badde95c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1bd6576b-835f-4dd2-8f8e-ad47badde95c"}
```
