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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-dc2c5cda-3678-4574-9673-0b28117963cb` |
| 2 | `POST /v1/auth/token` | 200 | 14 | `qa-4254e45e-4f42-4325-8fb9-8bbcdb65e4fb` |
| 3 | `GET /v1/conversations/{id}` | 404 | 17 | `qa-ccc97f74-1c31-4477-89eb-e82724d7e54e` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 9 | `qa-c3e654ba-a59b-433d-b9e7-193763f76c82` |
| 5 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-caade7f2-4e4d-4e15-8909-d512d166de80` |
| 6 | `POST /v1/auth/token` | 401 | 16 | `qa-76bb3986-4492-4c45-b51a-2dd0a51ff6b1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dc2c5cda-3678-4574-9673-0b28117963cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc2c5cda-3678-4574-9673-0b28117963cb
Content-Type: application/json

--- request body ---
{"handle":"qa-2966880d8bb4","displayName":"QA 2966880d8bb4","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc2c5cda-3678-4574-9673-0b28117963cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 9
Location: /v1/accounts/qa-2966880d8bb4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_863dea07-4956-450e-b3f6-2934937756a3","handle":"qa-2966880d8bb4","displayName":"QA 2966880d8bb4","region":"eu","role":"user","createdAt":"2026-12-07T11:44:43.664977710Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4254e45e-4f42-4325-8fb9-8bbcdb65e4fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4254e45e-4f42-4325-8fb9-8bbcdb65e4fb
Content-Type: application/json

--- request body ---
{"handle":"qa-2966880d8bb4","password":"****"}

--- response: 200 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-4254e45e-4f42-4325-8fb9-8bbcdb65e4fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_863dea07-4956-450e-b3f6-2934937756a3"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-ccc97f74-1c31-4477-89eb-e82724d7e54e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccc97f74-1c31-4477-89eb-e82724d7e54e
Content-Type: application/json

--- response: 404 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ccc97f74-1c31-4477-89eb-e82724d7e54e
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-ccc97f74-1c31-4477-89eb-e82724d7e54e"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-c3e654ba-a59b-433d-b9e7-193763f76c82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3e654ba-a59b-433d-b9e7-193763f76c82
Content-Type: application/json

--- response: 404 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c3e654ba-a59b-433d-b9e7-193763f76c82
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-c3e654ba-a59b-433d-b9e7-193763f76c82"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-caade7f2-4e4d-4e15-8909-d512d166de80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caade7f2-4e4d-4e15-8909-d512d166de80
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-caade7f2-4e4d-4e15-8909-d512d166de80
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
correlation: qa-76bb3986-4492-4c45-b51a-2dd0a51ff6b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76bb3986-4492-4c45-b51a-2dd0a51ff6b1
Content-Type: application/json

--- request body ---
{"handle":"qa-2966880d8bb4","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76bb3986-4492-4c45-b51a-2dd0a51ff6b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-76bb3986-4492-4c45-b51a-2dd0a51ff6b1"}
```
