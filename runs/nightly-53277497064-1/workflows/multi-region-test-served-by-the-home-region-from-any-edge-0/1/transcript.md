# Transcript: Requests are served by the home region, whichever edge they arrive at [IN, eu]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[0]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 530 | `qa-9ec273cf-8dea-4f82-862d-d9bf2f2d0c3b` |
| 2 | `POST /v1/auth/token` | 200 | 89 | `qa-2654ffa2-b918-43c4-8f47-c01f3d3518b5` |
| 3 | `GET /v1/accounts/me` | 200 | 83 | `qa-a6261c8d-b53f-424a-82ec-0a7bf7278107` |
| 4 | `DELETE /v1/accounts/me` | 204 | 47 | `qa-856a94ee-c140-4bf4-93db-6a645b472b4d` |
| 5 | `POST /v1/auth/token` | 401 | 23 | `qa-90758af4-a6e6-41f4-bd63-4a643a6422f8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9ec273cf-8dea-4f82-862d-d9bf2f2d0c3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ec273cf-8dea-4f82-862d-d9bf2f2d0c3b
Content-Type: application/json

--- request body ---
{"handle":"qa-46ec570fcf85","displayName":"QA 46ec570fcf85","password":"****","region":"in"}

--- response: 201 in 530 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ec273cf-8dea-4f82-862d-d9bf2f2d0c3b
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
Location: /v1/accounts/qa-46ec570fcf85
X-Served-Region: in
Content-Length: 181

{"id":"acc_46eb7e07-4cf0-4623-b0dd-3fced2be40ba","handle":"qa-46ec570fcf85","displayName":"QA 46ec570fcf85","region":"in","role":"user","createdAt":"2027-01-02T09:19:41.099438046Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2654ffa2-b918-43c4-8f47-c01f3d3518b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2654ffa2-b918-43c4-8f47-c01f3d3518b5
Content-Type: application/json

--- request body ---
{"handle":"qa-46ec570fcf85","password":"****"}

--- response: 200 in 89 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-2654ffa2-b918-43c4-8f47-c01f3d3518b5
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_46eb7e07-4cf0-4623-b0dd-3fced2be40ba"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-a6261c8d-b53f-424a-82ec-0a7bf7278107

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-a6261c8d-b53f-424a-82ec-0a7bf7278107
Content-Type: application/json

--- response: 200 in 83 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6261c8d-b53f-424a-82ec-0a7bf7278107
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: eu
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: in
Content-Length: 181

{"id":"acc_46eb7e07-4cf0-4623-b0dd-3fced2be40ba","handle":"qa-46ec570fcf85","displayName":"QA 46ec570fcf85","region":"in","role":"user","createdAt":"2027-01-02T09:19:41.099438046Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-856a94ee-c140-4bf4-93db-6a645b472b4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-856a94ee-c140-4bf4-93db-6a645b472b4d
Content-Type: application/json

--- response: 204 in 47 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-856a94ee-c140-4bf4-93db-6a645b472b4d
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
X-Served-Region: in
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-90758af4-a6e6-41f4-bd63-4a643a6422f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90758af4-a6e6-41f4-bd63-4a643a6422f8
Content-Type: application/json

--- request body ---
{"handle":"qa-46ec570fcf85","password":"****"}

--- response: 401 in 23 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90758af4-a6e6-41f4-bd63-4a643a6422f8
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-90758af4-a6e6-41f4-bd63-4a643a6422f8"}
```
