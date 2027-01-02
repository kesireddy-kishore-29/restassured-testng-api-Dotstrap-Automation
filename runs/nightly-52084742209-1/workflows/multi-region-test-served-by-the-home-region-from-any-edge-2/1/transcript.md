# Transcript: Requests are served by the home region, whichever edge they arrive at [US, in]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[2]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 409 | `qa-c9a6394a-5b04-4c69-8ab1-0bbc359f19bd` |
| 2 | `POST /v1/auth/token` | 200 | 80 | `qa-823594d0-db2d-4b26-92fc-21090e08124a` |
| 3 | `GET /v1/accounts/me` | 200 | 37 | `qa-9e147807-979e-4168-a036-ee41d27c24b9` |
| 4 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-716162f1-bf7d-49ed-8a1f-8d09380f6f34` |
| 5 | `POST /v1/auth/token` | 401 | 58 | `qa-75a826a2-cea1-4360-bb8a-b9c7177bcde0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c9a6394a-5b04-4c69-8ab1-0bbc359f19bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9a6394a-5b04-4c69-8ab1-0bbc359f19bd
Content-Type: application/json

--- request body ---
{"handle":"qa-ac4621c37050","displayName":"QA ac4621c37050","password":"****","region":"us"}

--- response: 201 in 409 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9a6394a-5b04-4c69-8ab1-0bbc359f19bd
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
Location: /v1/accounts/qa-ac4621c37050
X-Served-Region: us
Content-Length: 181

{"id":"acc_823ad1e0-8d66-4f8b-a8d6-592b13be13cc","handle":"qa-ac4621c37050","displayName":"QA ac4621c37050","region":"us","role":"user","createdAt":"2026-12-27T08:59:06.121592918Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-823594d0-db2d-4b26-92fc-21090e08124a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-823594d0-db2d-4b26-92fc-21090e08124a
Content-Type: application/json

--- request body ---
{"handle":"qa-ac4621c37050","password":"****"}

--- response: 200 in 80 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-823594d0-db2d-4b26-92fc-21090e08124a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_823ad1e0-8d66-4f8b-a8d6-592b13be13cc"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-9e147807-979e-4168-a036-ee41d27c24b9

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-9e147807-979e-4168-a036-ee41d27c24b9
Content-Type: application/json

--- response: 200 in 37 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e147807-979e-4168-a036-ee41d27c24b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: in
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 181

{"id":"acc_823ad1e0-8d66-4f8b-a8d6-592b13be13cc","handle":"qa-ac4621c37050","displayName":"QA ac4621c37050","region":"us","role":"user","createdAt":"2026-12-27T08:59:06.121592918Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-716162f1-bf7d-49ed-8a1f-8d09380f6f34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-716162f1-bf7d-49ed-8a1f-8d09380f6f34
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: text/plain
X-Correlation-Id: qa-716162f1-bf7d-49ed-8a1f-8d09380f6f34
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
X-Served-Region: us
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-75a826a2-cea1-4360-bb8a-b9c7177bcde0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75a826a2-cea1-4360-bb8a-b9c7177bcde0
Content-Type: application/json

--- request body ---
{"handle":"qa-ac4621c37050","password":"****"}

--- response: 401 in 58 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75a826a2-cea1-4360-bb8a-b9c7177bcde0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-75a826a2-cea1-4360-bb8a-b9c7177bcde0"}
```
