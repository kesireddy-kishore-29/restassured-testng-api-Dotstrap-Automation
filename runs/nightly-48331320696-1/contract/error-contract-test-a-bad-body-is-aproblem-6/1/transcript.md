# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 60 | `qa-9a6466cf-cc64-469b-8487-22008a179d49` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-3d1bc0fa-000f-40cc-b22c-3f20b03ebd5c` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-30de6dbe-8fad-47a8-a86f-f905036ffd13` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-a86f0fcc-7617-4485-b03e-ab7a26ab502f` |
| 5 | `PATCH /v1/accounts/me` | 400 | 16 | `qa-509b33d9-dcbb-4c10-ab8d-c8d9ad5bec1c` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-76940872-15e2-488b-9c92-1cb50de29edd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-ef9c0b4d-48cf-49a4-9bb9-aa07ffa3ab5c` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-62f73e8c-39b8-4212-ae19-6b3c0803145e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 46 | `qa-38ccfe0f-57fc-4d50-879b-9b2cbc9f6c19` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-fdd5e697-4635-4c18-a033-9292b7674382` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9a6466cf-cc64-469b-8487-22008a179d49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a6466cf-cc64-469b-8487-22008a179d49
Content-Type: application/json

--- request body ---
{"handle":"qa-05e7b92c5b1d","displayName":"QA 05e7b92c5b1d","password":"****","region":"eu"}

--- response: 201 in 60 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a6466cf-cc64-469b-8487-22008a179d49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 8
Location: /v1/accounts/qa-05e7b92c5b1d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eea402af-4991-4d8f-94fa-4249ed8b7a00","handle":"qa-05e7b92c5b1d","displayName":"QA 05e7b92c5b1d","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.284694060Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3d1bc0fa-000f-40cc-b22c-3f20b03ebd5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d1bc0fa-000f-40cc-b22c-3f20b03ebd5c
Content-Type: application/json

--- request body ---
{"handle":"qa-b941d877b3dc","displayName":"QA b941d877b3dc","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d1bc0fa-000f-40cc-b22c-3f20b03ebd5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 8
Location: /v1/accounts/qa-b941d877b3dc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e2c22c6-3810-418f-9011-f0c7a016cd51","handle":"qa-b941d877b3dc","displayName":"QA b941d877b3dc","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.342257953Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-30de6dbe-8fad-47a8-a86f-f905036ffd13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30de6dbe-8fad-47a8-a86f-f905036ffd13
Content-Type: application/json

--- request body ---
{"handle":"qa-05e7b92c5b1d","password":"****"}

--- response: 200 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-30de6dbe-8fad-47a8-a86f-f905036ffd13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eea402af-4991-4d8f-94fa-4249ed8b7a00"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a86f0fcc-7617-4485-b03e-ab7a26ab502f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a86f0fcc-7617-4485-b03e-ab7a26ab502f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b941d877b3dc","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a86f0fcc-7617-4485-b03e-ab7a26ab502f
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
Location: /v1/conversations/cnv_eefed514-0832-4644-bfa4-cf8bfa75edb6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_eefed514-0832-4644-bfa4-cf8bfa75edb6","subject":"Error contract","status":"open","region":"eu","participants":["qa-05e7b92c5b1d","qa-b941d877b3dc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.418577435Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-509b33d9-dcbb-4c10-ab8d-c8d9ad5bec1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-509b33d9-dcbb-4c10-ab8d-c8d9ad5bec1c
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-509b33d9-dcbb-4c10-ab8d-c8d9ad5bec1c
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-509b33d9-dcbb-4c10-ab8d-c8d9ad5bec1c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-76940872-15e2-488b-9c92-1cb50de29edd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76940872-15e2-488b-9c92-1cb50de29edd
Content-Type: application/json

--- request body ---
{"handle":"qa-b941d877b3dc","password":"****"}

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-76940872-15e2-488b-9c92-1cb50de29edd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e2c22c6-3810-418f-9011-f0c7a016cd51"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ef9c0b4d-48cf-49a4-9bb9-aa07ffa3ab5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef9c0b4d-48cf-49a4-9bb9-aa07ffa3ab5c
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ef9c0b4d-48cf-49a4-9bb9-aa07ffa3ab5c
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
correlation: qa-62f73e8c-39b8-4212-ae19-6b3c0803145e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62f73e8c-39b8-4212-ae19-6b3c0803145e
Content-Type: application/json

--- request body ---
{"handle":"qa-b941d877b3dc","password":"****"}

--- response: 401 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-62f73e8c-39b8-4212-ae19-6b3c0803145e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-62f73e8c-39b8-4212-ae19-6b3c0803145e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-38ccfe0f-57fc-4d50-879b-9b2cbc9f6c19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38ccfe0f-57fc-4d50-879b-9b2cbc9f6c19
Content-Type: application/json

--- response: 204 in 46 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-38ccfe0f-57fc-4d50-879b-9b2cbc9f6c19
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-fdd5e697-4635-4c18-a033-9292b7674382

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdd5e697-4635-4c18-a033-9292b7674382
Content-Type: application/json

--- request body ---
{"handle":"qa-05e7b92c5b1d","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fdd5e697-4635-4c18-a033-9292b7674382
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fdd5e697-4635-4c18-a033-9292b7674382"}
```
