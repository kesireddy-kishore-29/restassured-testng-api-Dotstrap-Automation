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
| 1 | `POST /v1/accounts` | 201 | 524 | `qa-6db7ae68-bddf-45c3-a44a-d8ebd6007db2` |
| 2 | `POST /v1/auth/token` | 200 | 81 | `qa-723d61b7-3965-4c05-ad36-35a538125fb0` |
| 3 | `GET /v1/accounts/me` | 200 | 57 | `qa-ed9b8d5c-4940-4d6a-af06-02b74c4435bc` |
| 4 | `DELETE /v1/accounts/me` | 204 | 47 | `qa-17a449f0-3ef5-413c-ba97-f9e83ed4bb58` |
| 5 | `POST /v1/auth/token` | 401 | 21 | `qa-5170d272-b011-4b4f-be41-5fcdf8e41d64` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6db7ae68-bddf-45c3-a44a-d8ebd6007db2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6db7ae68-bddf-45c3-a44a-d8ebd6007db2
Content-Type: application/json

--- request body ---
{"handle":"qa-85cf58fe62f6","displayName":"QA 85cf58fe62f6","password":"****","region":"us"}

--- response: 201 in 524 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-6db7ae68-bddf-45c3-a44a-d8ebd6007db2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 11
Location: /v1/accounts/qa-85cf58fe62f6
X-Served-Region: us
Content-Length: 181

{"id":"acc_54e391f8-51bc-4360-9a14-7cd93b926636","handle":"qa-85cf58fe62f6","displayName":"QA 85cf58fe62f6","region":"us","role":"user","createdAt":"2027-01-02T09:19:41.106781531Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-723d61b7-3965-4c05-ad36-35a538125fb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-723d61b7-3965-4c05-ad36-35a538125fb0
Content-Type: application/json

--- request body ---
{"handle":"qa-85cf58fe62f6","password":"****"}

--- response: 200 in 81 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-723d61b7-3965-4c05-ad36-35a538125fb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_54e391f8-51bc-4360-9a14-7cd93b926636"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-ed9b8d5c-4940-4d6a-af06-02b74c4435bc

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-ed9b8d5c-4940-4d6a-af06-02b74c4435bc
Content-Type: application/json

--- response: 200 in 57 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed9b8d5c-4940-4d6a-af06-02b74c4435bc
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

{"id":"acc_54e391f8-51bc-4360-9a14-7cd93b926636","handle":"qa-85cf58fe62f6","displayName":"QA 85cf58fe62f6","region":"us","role":"user","createdAt":"2027-01-02T09:19:41.106781531Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-17a449f0-3ef5-413c-ba97-f9e83ed4bb58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17a449f0-3ef5-413c-ba97-f9e83ed4bb58
Content-Type: application/json

--- response: 204 in 47 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-17a449f0-3ef5-413c-ba97-f9e83ed4bb58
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
correlation: qa-5170d272-b011-4b4f-be41-5fcdf8e41d64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5170d272-b011-4b4f-be41-5fcdf8e41d64
Content-Type: application/json

--- request body ---
{"handle":"qa-85cf58fe62f6","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5170d272-b011-4b4f-be41-5fcdf8e41d64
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5170d272-b011-4b4f-be41-5fcdf8e41d64"}
```
