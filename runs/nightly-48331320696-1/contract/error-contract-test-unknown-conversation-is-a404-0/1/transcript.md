# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-0aa60634-e79d-4d3c-924a-67dc44450d44` |
| 2 | `POST /v1/auth/token` | 200 | 18 | `qa-1df4c7a2-9c1a-4e3a-ba34-83cf54d53ac7` |
| 3 | `GET /v1/conversations/{id}` | 404 | 7 | `qa-7837ecb4-df6d-4027-a941-051a17a5d98f` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-89734ca2-0c25-4b93-a794-0893b54fb617` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-23d9c389-dd59-403a-91d1-f711b47da4e7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0aa60634-e79d-4d3c-924a-67dc44450d44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0aa60634-e79d-4d3c-924a-67dc44450d44
Content-Type: application/json

--- request body ---
{"handle":"qa-079ef740bfce","displayName":"QA 079ef740bfce","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-0aa60634-e79d-4d3c-924a-67dc44450d44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 7
Location: /v1/accounts/qa-079ef740bfce
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0fc51a4b-f11b-4efc-ad9d-ab5d1c982ab7","handle":"qa-079ef740bfce","displayName":"QA 079ef740bfce","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.724563590Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1df4c7a2-9c1a-4e3a-ba34-83cf54d53ac7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1df4c7a2-9c1a-4e3a-ba34-83cf54d53ac7
Content-Type: application/json

--- request body ---
{"handle":"qa-079ef740bfce","password":"****"}

--- response: 200 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-1df4c7a2-9c1a-4e3a-ba34-83cf54d53ac7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0fc51a4b-f11b-4efc-ad9d-ab5d1c982ab7"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-7837ecb4-df6d-4027-a941-051a17a5d98f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7837ecb4-df6d-4027-a941-051a17a5d98f
Content-Type: application/json

--- response: 404 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7837ecb4-df6d-4027-a941-051a17a5d98f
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-7837ecb4-df6d-4027-a941-051a17a5d98f"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-89734ca2-0c25-4b93-a794-0893b54fb617

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89734ca2-0c25-4b93-a794-0893b54fb617
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-89734ca2-0c25-4b93-a794-0893b54fb617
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
correlation: qa-23d9c389-dd59-403a-91d1-f711b47da4e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23d9c389-dd59-403a-91d1-f711b47da4e7
Content-Type: application/json

--- request body ---
{"handle":"qa-079ef740bfce","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23d9c389-dd59-403a-91d1-f711b47da4e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-23d9c389-dd59-403a-91d1-f711b47da4e7"}
```
