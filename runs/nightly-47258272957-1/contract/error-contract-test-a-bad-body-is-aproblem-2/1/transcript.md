# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 83 | `qa-4c00932d-539b-47bd-865f-089ea185609e` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-07527ef0-6bbd-4e59-afe8-f7358ff098cc` |
| 3 | `POST /v1/auth/token` | 200 | 70 | `qa-35ae509e-09b5-4394-adf7-80a4bd73cd23` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-71be7cf7-f2e7-4e20-95fd-6ebc685b7928` |
| 5 | `POST /v1/auth/token` | 422 | 38 | `qa-6603058c-5a35-4472-b7f5-1ca86a838b7e` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-56648316-1e8f-40dd-ae2b-ec2adce16a66` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-df1236d4-ff0c-4c71-b2fb-e2b593162b5a` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-d205d759-8b22-493b-92b7-c36358666f60` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-4514861f-9e16-49b3-8816-6f729e3a3491` |
| 10 | `POST /v1/auth/token` | 401 | 44 | `qa-5dcfffee-2636-47f3-b677-675346f46330` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4c00932d-539b-47bd-865f-089ea185609e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c00932d-539b-47bd-865f-089ea185609e
Content-Type: application/json

--- request body ---
{"handle":"qa-dfeeb181c825","displayName":"QA dfeeb181c825","password":"****","region":"eu"}

--- response: 201 in 83 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c00932d-539b-47bd-865f-089ea185609e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Location: /v1/accounts/qa-dfeeb181c825
X-Served-Region: eu
Content-Length: 181

{"id":"acc_af6a7262-7405-4889-895b-faaef04d7fe2","handle":"qa-dfeeb181c825","displayName":"QA dfeeb181c825","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.879016708Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-07527ef0-6bbd-4e59-afe8-f7358ff098cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07527ef0-6bbd-4e59-afe8-f7358ff098cc
Content-Type: application/json

--- request body ---
{"handle":"qa-514352222f99","displayName":"QA 514352222f99","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-07527ef0-6bbd-4e59-afe8-f7358ff098cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 9
Location: /v1/accounts/qa-514352222f99
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3626fbab-c1eb-47a8-b10b-3d4281994970","handle":"qa-514352222f99","displayName":"QA 514352222f99","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.952963313Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-35ae509e-09b5-4394-adf7-80a4bd73cd23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35ae509e-09b5-4394-adf7-80a4bd73cd23
Content-Type: application/json

--- request body ---
{"handle":"qa-dfeeb181c825","password":"****"}

--- response: 200 in 70 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-35ae509e-09b5-4394-adf7-80a4bd73cd23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_af6a7262-7405-4889-895b-faaef04d7fe2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-71be7cf7-f2e7-4e20-95fd-6ebc685b7928

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71be7cf7-f2e7-4e20-95fd-6ebc685b7928
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-514352222f99","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-71be7cf7-f2e7-4e20-95fd-6ebc685b7928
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
Location: /v1/conversations/cnv_a8a1d41a-c46e-42b7-a5bd-8d4bce2d3db0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a8a1d41a-c46e-42b7-a5bd-8d4bce2d3db0","subject":"Error contract","status":"open","region":"eu","participants":["qa-dfeeb181c825","qa-514352222f99"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:53.082670782Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-6603058c-5a35-4472-b7f5-1ca86a838b7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6603058c-5a35-4472-b7f5-1ca86a838b7e
Content-Type: application/json

--- request body ---
{"handle":"qa-dfeeb181c825","password":"****","ttlSeconds":0}

--- response: 422 in 38 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6603058c-5a35-4472-b7f5-1ca86a838b7e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-6603058c-5a35-4472-b7f5-1ca86a838b7e","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-56648316-1e8f-40dd-ae2b-ec2adce16a66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56648316-1e8f-40dd-ae2b-ec2adce16a66
Content-Type: application/json

--- request body ---
{"handle":"qa-514352222f99","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-56648316-1e8f-40dd-ae2b-ec2adce16a66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3626fbab-c1eb-47a8-b10b-3d4281994970"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-df1236d4-ff0c-4c71-b2fb-e2b593162b5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df1236d4-ff0c-4c71-b2fb-e2b593162b5a
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-df1236d4-ff0c-4c71-b2fb-e2b593162b5a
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-d205d759-8b22-493b-92b7-c36358666f60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d205d759-8b22-493b-92b7-c36358666f60
Content-Type: application/json

--- request body ---
{"handle":"qa-514352222f99","password":"****"}

--- response: 401 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d205d759-8b22-493b-92b7-c36358666f60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d205d759-8b22-493b-92b7-c36358666f60"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4514861f-9e16-49b3-8816-6f729e3a3491

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4514861f-9e16-49b3-8816-6f729e3a3491
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4514861f-9e16-49b3-8816-6f729e3a3491
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-5dcfffee-2636-47f3-b677-675346f46330

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dcfffee-2636-47f3-b677-675346f46330
Content-Type: application/json

--- request body ---
{"handle":"qa-dfeeb181c825","password":"****"}

--- response: 401 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5dcfffee-2636-47f3-b677-675346f46330
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5dcfffee-2636-47f3-b677-675346f46330"}
```
