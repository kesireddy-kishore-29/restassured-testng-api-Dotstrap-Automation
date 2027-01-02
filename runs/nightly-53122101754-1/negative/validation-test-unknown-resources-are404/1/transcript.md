# Transcript: Unknown conversations and handles are 404 problems

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#unknownResourcesAre404` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 404 | `qa-4348bc44-c65f-4c2f-a07f-756a1a462d63` |
| 2 | `POST /v1/auth/token` | 200 | 35 | `qa-adbeb13b-c66c-47cd-9942-de5f7202e4e7` |
| 3 | `GET /v1/conversations/{id}` | 404 | 72 | `qa-91638804-fe70-49e9-980c-6df640943e58` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 22 | `qa-df99ad9d-37d9-4317-942a-5580e3847ddb` |
| 5 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-92aea32a-0200-4488-bd66-399226d24edc` |
| 6 | `POST /v1/auth/token` | 401 | 16 | `qa-c296903a-f578-4590-bde5-3a1d8a04e9d3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4348bc44-c65f-4c2f-a07f-756a1a462d63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4348bc44-c65f-4c2f-a07f-756a1a462d63
Content-Type: application/json

--- request body ---
{"handle":"qa-b015489867fb","displayName":"QA b015489867fb","password":"****","region":"eu"}

--- response: 201 in 404 ms ---
Date: Fri, 01 Jan 2027 09:55:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-4348bc44-c65f-4c2f-a07f-756a1a462d63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-b015489867fb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_86fb0122-8444-4e46-b6a4-907e80f52166","handle":"qa-b015489867fb","displayName":"QA b015489867fb","region":"eu","role":"user","createdAt":"2027-01-01T09:55:06.635161325Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-adbeb13b-c66c-47cd-9942-de5f7202e4e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adbeb13b-c66c-47cd-9942-de5f7202e4e7
Content-Type: application/json

--- request body ---
{"handle":"qa-b015489867fb","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 01 Jan 2027 09:55:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-adbeb13b-c66c-47cd-9942-de5f7202e4e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_86fb0122-8444-4e46-b6a4-907e80f52166"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-91638804-fe70-49e9-980c-6df640943e58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91638804-fe70-49e9-980c-6df640943e58
Content-Type: application/json

--- response: 404 in 72 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91638804-fe70-49e9-980c-6df640943e58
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-91638804-fe70-49e9-980c-6df640943e58"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-df99ad9d-37d9-4317-942a-5580e3847ddb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df99ad9d-37d9-4317-942a-5580e3847ddb
Content-Type: application/json

--- response: 404 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df99ad9d-37d9-4317-942a-5580e3847ddb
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
Content-Length: 247

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-df99ad9d-37d9-4317-942a-5580e3847ddb"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-92aea32a-0200-4488-bd66-399226d24edc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92aea32a-0200-4488-bd66-399226d24edc
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: text/plain
X-Correlation-Id: qa-92aea32a-0200-4488-bd66-399226d24edc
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c296903a-f578-4590-bde5-3a1d8a04e9d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c296903a-f578-4590-bde5-3a1d8a04e9d3
Content-Type: application/json

--- request body ---
{"handle":"qa-b015489867fb","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c296903a-f578-4590-bde5-3a1d8a04e9d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c296903a-f578-4590-bde5-3a1d8a04e9d3"}
```
