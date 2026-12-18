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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-3776432b-19c4-4019-872b-c4b5c14b1c89` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-3401de87-fed9-4123-876b-e9334a71de3f` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-cd10f641-5897-4635-9c77-15e87c1e5cd4` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 10 | `qa-11a22aca-1bd9-4a93-b503-e04d96fe3582` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 14 | `qa-4fcd90f0-ff76-4615-9521-7b697a6ea65b` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 5 | `qa-7a81720c-a18b-4b4c-a8d2-1d0b6f4fe811` |
| 7 | `POST /v1/auth/token` | 200 | 10 | `qa-411610a5-b2a8-4153-9904-0838b11d442b` |
| 8 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-959af4b2-f6b7-4ae8-a9ab-3f8948e29583` |
| 9 | `POST /v1/auth/token` | 401 | 12 | `qa-ce385541-70c8-41dc-9af1-1a3866a99fdf` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-bfe25b88-4f48-43ed-9f86-c0ff20e37f33` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-39300217-192c-4e27-a5f7-abd7ba8ac5fd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3776432b-19c4-4019-872b-c4b5c14b1c89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3776432b-19c4-4019-872b-c4b5c14b1c89
Content-Type: application/json

--- request body ---
{"handle":"qa-af7571a9b86d","displayName":"QA af7571a9b86d","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-3776432b-19c4-4019-872b-c4b5c14b1c89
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
Location: /v1/accounts/qa-af7571a9b86d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_85d5108a-beca-42b0-85d3-4718a72a3267","handle":"qa-af7571a9b86d","displayName":"QA af7571a9b86d","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.211187732Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3401de87-fed9-4123-876b-e9334a71de3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3401de87-fed9-4123-876b-e9334a71de3f
Content-Type: application/json

--- request body ---
{"handle":"qa-c4596cd6413f","displayName":"QA c4596cd6413f","password":"****","region":"us"}

--- response: 201 in 18 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-3401de87-fed9-4123-876b-e9334a71de3f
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
Location: /v1/accounts/qa-c4596cd6413f
X-Served-Region: us
Content-Length: 181

{"id":"acc_ba3b5fc7-0123-4e77-85d3-44f688efdcb3","handle":"qa-c4596cd6413f","displayName":"QA c4596cd6413f","region":"us","role":"user","createdAt":"2026-12-16T13:34:43.236348648Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cd10f641-5897-4635-9c77-15e87c1e5cd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd10f641-5897-4635-9c77-15e87c1e5cd4
Content-Type: application/json

--- request body ---
{"handle":"qa-af7571a9b86d","password":"****"}

--- response: 200 in 19 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd10f641-5897-4635-9c77-15e87c1e5cd4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_85d5108a-beca-42b0-85d3-4718a72a3267"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-c4596cd6413f
correlation: qa-11a22aca-1bd9-4a93-b503-e04d96fe3582

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11a22aca-1bd9-4a93-b503-e04d96fe3582
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-11a22aca-1bd9-4a93-b503-e04d96fe3582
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

{"handle":"qa-c4596cd6413f","displayName":"QA c4596cd6413f","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-c4596cd6413f
correlation: qa-4fcd90f0-ff76-4615-9521-7b697a6ea65b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fcd90f0-ff76-4615-9521-7b697a6ea65b
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fcd90f0-ff76-4615-9521-7b697a6ea65b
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

{"handle":"qa-c4596cd6413f","displayName":"QA c4596cd6413f","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-c4596cd6413f
correlation: qa-7a81720c-a18b-4b4c-a8d2-1d0b6f4fe811

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a81720c-a18b-4b4c-a8d2-1d0b6f4fe811
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a81720c-a18b-4b4c-a8d2-1d0b6f4fe811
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

{"handle":"qa-c4596cd6413f","displayName":"QA c4596cd6413f","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-411610a5-b2a8-4153-9904-0838b11d442b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-411610a5-b2a8-4153-9904-0838b11d442b
Content-Type: application/json

--- request body ---
{"handle":"qa-c4596cd6413f","password":"****"}

--- response: 200 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-411610a5-b2a8-4153-9904-0838b11d442b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba3b5fc7-0123-4e77-85d3-44f688efdcb3"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-959af4b2-f6b7-4ae8-a9ab-3f8948e29583

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-959af4b2-f6b7-4ae8-a9ab-3f8948e29583
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-959af4b2-f6b7-4ae8-a9ab-3f8948e29583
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
correlation: qa-ce385541-70c8-41dc-9af1-1a3866a99fdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce385541-70c8-41dc-9af1-1a3866a99fdf
Content-Type: application/json

--- request body ---
{"handle":"qa-c4596cd6413f","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce385541-70c8-41dc-9af1-1a3866a99fdf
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce385541-70c8-41dc-9af1-1a3866a99fdf"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bfe25b88-4f48-43ed-9f86-c0ff20e37f33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfe25b88-4f48-43ed-9f86-c0ff20e37f33
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bfe25b88-4f48-43ed-9f86-c0ff20e37f33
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
correlation: qa-39300217-192c-4e27-a5f7-abd7ba8ac5fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39300217-192c-4e27-a5f7-abd7ba8ac5fd
Content-Type: application/json

--- request body ---
{"handle":"qa-af7571a9b86d","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-39300217-192c-4e27-a5f7-abd7ba8ac5fd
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-39300217-192c-4e27-a5f7-abd7ba8ac5fd"}
```
