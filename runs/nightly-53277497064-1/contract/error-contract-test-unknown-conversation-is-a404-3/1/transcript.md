# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-6b579269-5403-47bd-b659-19b677b90923` |
| 2 | `POST /v1/auth/token` | 200 | 5 | `qa-1ed3821a-e102-4aa3-98fd-c207f3d22699` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 12 | `qa-901c686b-a692-4b0a-b36f-f3c01f26862e` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-7d353072-dcf8-438a-891e-6feee8bc96f3` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-cb91aa77-a2e4-442a-ab7f-82cadea98a5f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6b579269-5403-47bd-b659-19b677b90923

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b579269-5403-47bd-b659-19b677b90923
Content-Type: application/json

--- request body ---
{"handle":"qa-1af92dd3f95c","displayName":"QA 1af92dd3f95c","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b579269-5403-47bd-b659-19b677b90923
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 7
Location: /v1/accounts/qa-1af92dd3f95c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ba5585bb-167f-4518-ac29-b6a74be8c217","handle":"qa-1af92dd3f95c","displayName":"QA 1af92dd3f95c","region":"eu","role":"user","createdAt":"2027-01-02T09:20:02.016898933Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1ed3821a-e102-4aa3-98fd-c207f3d22699

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ed3821a-e102-4aa3-98fd-c207f3d22699
Content-Type: application/json

--- request body ---
{"handle":"qa-1af92dd3f95c","password":"****"}

--- response: 200 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ed3821a-e102-4aa3-98fd-c207f3d22699
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba5585bb-167f-4518-ac29-b6a74be8c217"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-901c686b-a692-4b0a-b36f-f3c01f26862e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-901c686b-a692-4b0a-b36f-f3c01f26862e
Content-Type: application/json

--- response: 404 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-901c686b-a692-4b0a-b36f-f3c01f26862e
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
Content-Length: 258

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-901c686b-a692-4b0a-b36f-f3c01f26862e"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7d353072-dcf8-438a-891e-6feee8bc96f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d353072-dcf8-438a-891e-6feee8bc96f3
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7d353072-dcf8-438a-891e-6feee8bc96f3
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
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-cb91aa77-a2e4-442a-ab7f-82cadea98a5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb91aa77-a2e4-442a-ab7f-82cadea98a5f
Content-Type: application/json

--- request body ---
{"handle":"qa-1af92dd3f95c","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb91aa77-a2e4-442a-ab7f-82cadea98a5f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cb91aa77-a2e4-442a-ab7f-82cadea98a5f"}
```
