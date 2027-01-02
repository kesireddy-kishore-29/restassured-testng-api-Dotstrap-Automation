# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-0c1220aa-4905-4140-b956-01e7b80943bc` |
| 2 | `POST /v1/auth/token` | 200 | 28 | `qa-786fd0eb-9fa5-43f8-a9d9-4437057f8d84` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 17 | `qa-d04eb139-9b27-4f5d-97fa-418956f56bec` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-3055ad9a-c792-4820-9413-da82d3ed484c` |
| 5 | `POST /v1/auth/token` | 401 | 15 | `qa-9037dc85-dcea-473e-bada-52f5b9fa0588` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0c1220aa-4905-4140-b956-01e7b80943bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c1220aa-4905-4140-b956-01e7b80943bc
Content-Type: application/json

--- request body ---
{"handle":"qa-d399f5344d66","displayName":"QA d399f5344d66","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c1220aa-4905-4140-b956-01e7b80943bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 6
Location: /v1/accounts/qa-d399f5344d66
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e86ba421-44d2-4d01-8088-db53f3c5919a","handle":"qa-d399f5344d66","displayName":"QA d399f5344d66","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.927776551Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-786fd0eb-9fa5-43f8-a9d9-4437057f8d84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-786fd0eb-9fa5-43f8-a9d9-4437057f8d84
Content-Type: application/json

--- request body ---
{"handle":"qa-d399f5344d66","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-786fd0eb-9fa5-43f8-a9d9-4437057f8d84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e86ba421-44d2-4d01-8088-db53f3c5919a"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-d04eb139-9b27-4f5d-97fa-418956f56bec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d04eb139-9b27-4f5d-97fa-418956f56bec
Content-Type: application/json

--- response: 404 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d04eb139-9b27-4f5d-97fa-418956f56bec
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-d04eb139-9b27-4f5d-97fa-418956f56bec"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3055ad9a-c792-4820-9413-da82d3ed484c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3055ad9a-c792-4820-9413-da82d3ed484c
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3055ad9a-c792-4820-9413-da82d3ed484c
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
correlation: qa-9037dc85-dcea-473e-bada-52f5b9fa0588

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9037dc85-dcea-473e-bada-52f5b9fa0588
Content-Type: application/json

--- request body ---
{"handle":"qa-d399f5344d66","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9037dc85-dcea-473e-bada-52f5b9fa0588
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9037dc85-dcea-473e-bada-52f5b9fa0588"}
```
