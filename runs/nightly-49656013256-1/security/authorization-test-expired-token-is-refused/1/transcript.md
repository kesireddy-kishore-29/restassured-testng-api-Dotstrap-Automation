# Transcript: A token stops working when it expires

| | |
|---|---|
| Test | `com.qaautomation.tests.security.AuthorizationTest#expiredTokenIsRefused` |
| Features | FEAT-SEC-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-6bcb2508-d95b-4076-a9fb-cf3b42f35b72` |
| 2 | `POST /v1/auth/token` | 200 | 21 | `qa-03975810-a852-4ebb-bb5e-d85aeb37b53c` |
| 3 | `GET /v1/accounts/me` | 200 | 16 | `qa-52243b61-48ff-462a-84bc-dc1ca6ad59c5` |
| 4 | `GET /v1/accounts/me` | 200 | 6 | `qa-9287d1c2-3425-415f-ae97-38c8bc2772ad` |
| 5 | `GET /v1/accounts/me` | 200 | 3 | `qa-edef9fde-e986-4fc7-a596-2c3e5b59b892` |
| 6 | `GET /v1/accounts/me` | 401 | 5 | `qa-9a4827a9-5de8-486f-b671-1b3d3ff750ee` |
| 7 | `GET /v1/accounts/me` | 401 | 6 | `qa-3ab2b7f3-3a68-423d-a1d8-ddef12c42f37` |
| 8 | `POST /v1/auth/token` | 200 | 8 | `qa-776fc7f4-ecb5-4285-9ff0-a3928878c011` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-eca620d7-0b2e-43a8-8d60-a13f9250f935` |
| 10 | `POST /v1/auth/token` | 401 | 4 | `qa-d1fe8742-8888-4293-8d5e-6bbf2f99db26` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6bcb2508-d95b-4076-a9fb-cf3b42f35b72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bcb2508-d95b-4076-a9fb-cf3b42f35b72
Content-Type: application/json

--- request body ---
{"handle":"qa-5124c3e6aaeb","displayName":"QA 5124c3e6aaeb","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-6bcb2508-d95b-4076-a9fb-cf3b42f35b72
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
Location: /v1/accounts/qa-5124c3e6aaeb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a17f0c56-9209-4a83-84f8-c8e360c0c1ee","handle":"qa-5124c3e6aaeb","displayName":"QA 5124c3e6aaeb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.997310244Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-03975810-a852-4ebb-bb5e-d85aeb37b53c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03975810-a852-4ebb-bb5e-d85aeb37b53c
Content-Type: application/json

--- request body ---
{"handle":"qa-5124c3e6aaeb","password":"****","ttlSeconds":1}

--- response: 200 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-03975810-a852-4ebb-bb5e-d85aeb37b53c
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
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_a17f0c56-9209-4a83-84f8-c8e360c0c1ee"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-52243b61-48ff-462a-84bc-dc1ca6ad59c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52243b61-48ff-462a-84bc-dc1ca6ad59c5
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-52243b61-48ff-462a-84bc-dc1ca6ad59c5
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

{"id":"acc_a17f0c56-9209-4a83-84f8-c8e360c0c1ee","handle":"qa-5124c3e6aaeb","displayName":"QA 5124c3e6aaeb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.997310244Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-9287d1c2-3425-415f-ae97-38c8bc2772ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9287d1c2-3425-415f-ae97-38c8bc2772ad
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-9287d1c2-3425-415f-ae97-38c8bc2772ad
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

{"id":"acc_a17f0c56-9209-4a83-84f8-c8e360c0c1ee","handle":"qa-5124c3e6aaeb","displayName":"QA 5124c3e6aaeb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.997310244Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-edef9fde-e986-4fc7-a596-2c3e5b59b892

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edef9fde-e986-4fc7-a596-2c3e5b59b892
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-edef9fde-e986-4fc7-a596-2c3e5b59b892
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
Content-Length: 181

{"id":"acc_a17f0c56-9209-4a83-84f8-c8e360c0c1ee","handle":"qa-5124c3e6aaeb","displayName":"QA 5124c3e6aaeb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.997310244Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-9a4827a9-5de8-486f-b671-1b3d3ff750ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a4827a9-5de8-486f-b671-1b3d3ff750ee
Content-Type: application/json

--- response: 401 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9a4827a9-5de8-486f-b671-1b3d3ff750ee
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
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-9a4827a9-5de8-486f-b671-1b3d3ff750ee"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-3ab2b7f3-3a68-423d-a1d8-ddef12c42f37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ab2b7f3-3a68-423d-a1d8-ddef12c42f37
Content-Type: application/json

--- response: 401 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ab2b7f3-3a68-423d-a1d8-ddef12c42f37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-3ab2b7f3-3a68-423d-a1d8-ddef12c42f37"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-776fc7f4-ecb5-4285-9ff0-a3928878c011

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-776fc7f4-ecb5-4285-9ff0-a3928878c011
Content-Type: application/json

--- request body ---
{"handle":"qa-5124c3e6aaeb","password":"****"}

--- response: 200 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-776fc7f4-ecb5-4285-9ff0-a3928878c011
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a17f0c56-9209-4a83-84f8-c8e360c0c1ee"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eca620d7-0b2e-43a8-8d60-a13f9250f935

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eca620d7-0b2e-43a8-8d60-a13f9250f935
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eca620d7-0b2e-43a8-8d60-a13f9250f935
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
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-d1fe8742-8888-4293-8d5e-6bbf2f99db26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1fe8742-8888-4293-8d5e-6bbf2f99db26
Content-Type: application/json

--- request body ---
{"handle":"qa-5124c3e6aaeb","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d1fe8742-8888-4293-8d5e-6bbf2f99db26
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d1fe8742-8888-4293-8d5e-6bbf2f99db26"}
```
