# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-0e57c14f-2f2c-46ef-9413-91d14dc4ebac` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-b6273bb7-3160-4ded-bb3f-c18f41af3324` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-3c29cc8d-962a-4e67-85d1-efa2f3c39ae6` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-6d498080-5307-4cf4-bdfc-5bfecf63712a` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 27 | `qa-d3a0a399-db45-4c6a-b0c1-0d323ecbffbc` |
| 6 | `POST /v1/auth/token` | 200 | 51 | `qa-f757be1d-6275-4bba-b008-d767b30d1998` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-c22980e7-4c81-4d3b-bcee-c23588231b12` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-7cab1c75-4704-4559-91fb-c2edda87ef80` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-56d80bca-2125-48c5-9002-2a76dd5e78d9` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-40f14583-0ccd-4c52-921d-3983598fce69` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0e57c14f-2f2c-46ef-9413-91d14dc4ebac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e57c14f-2f2c-46ef-9413-91d14dc4ebac
Content-Type: application/json

--- request body ---
{"handle":"qa-b9a173f59d01","displayName":"QA b9a173f59d01","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e57c14f-2f2c-46ef-9413-91d14dc4ebac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 7
Location: /v1/accounts/qa-b9a173f59d01
X-Served-Region: eu
Content-Length: 181

{"id":"acc_41439853-a938-4a1a-88d2-5fe9c3a9646a","handle":"qa-b9a173f59d01","displayName":"QA b9a173f59d01","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.634998844Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b6273bb7-3160-4ded-bb3f-c18f41af3324

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6273bb7-3160-4ded-bb3f-c18f41af3324
Content-Type: application/json

--- request body ---
{"handle":"qa-12202c3e1436","displayName":"QA 12202c3e1436","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6273bb7-3160-4ded-bb3f-c18f41af3324
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 7
Location: /v1/accounts/qa-12202c3e1436
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0d62739e-728e-4663-81cc-ea6d8f425581","handle":"qa-12202c3e1436","displayName":"QA 12202c3e1436","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.682409749Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3c29cc8d-962a-4e67-85d1-efa2f3c39ae6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c29cc8d-962a-4e67-85d1-efa2f3c39ae6
Content-Type: application/json

--- request body ---
{"handle":"qa-b9a173f59d01","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c29cc8d-962a-4e67-85d1-efa2f3c39ae6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_41439853-a938-4a1a-88d2-5fe9c3a9646a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6d498080-5307-4cf4-bdfc-5bfecf63712a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d498080-5307-4cf4-bdfc-5bfecf63712a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-12202c3e1436","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d498080-5307-4cf4-bdfc-5bfecf63712a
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
Location: /v1/conversations/cnv_701469ec-7b2a-4e0e-9def-de58fd0c2198
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_701469ec-7b2a-4e0e-9def-de58fd0c2198","subject":"Error contract","status":"open","region":"eu","participants":["qa-b9a173f59d01","qa-12202c3e1436"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.767086474Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_701469ec-7b2a-4e0e-9def-de58fd0c2198/read
correlation: qa-d3a0a399-db45-4c6a-b0c1-0d323ecbffbc

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: cb120e47-8e3b-4147-89b0-93b597b99407
X-Correlation-Id: qa-d3a0a399-db45-4c6a-b0c1-0d323ecbffbc
Content-Type: application/json

--- response: 503 in 27 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3a0a399-db45-4c6a-b0c1-0d323ecbffbc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_701469ec-7b2a-4e0e-9def-de58fd0c2198/read","correlationId":"qa-d3a0a399-db45-4c6a-b0c1-0d323ecbffbc"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f757be1d-6275-4bba-b008-d767b30d1998

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f757be1d-6275-4bba-b008-d767b30d1998
Content-Type: application/json

--- request body ---
{"handle":"qa-12202c3e1436","password":"****"}

--- response: 200 in 51 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-f757be1d-6275-4bba-b008-d767b30d1998
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0d62739e-728e-4663-81cc-ea6d8f425581"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c22980e7-4c81-4d3b-bcee-c23588231b12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c22980e7-4c81-4d3b-bcee-c23588231b12
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c22980e7-4c81-4d3b-bcee-c23588231b12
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
correlation: qa-7cab1c75-4704-4559-91fb-c2edda87ef80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cab1c75-4704-4559-91fb-c2edda87ef80
Content-Type: application/json

--- request body ---
{"handle":"qa-12202c3e1436","password":"****"}

--- response: 401 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7cab1c75-4704-4559-91fb-c2edda87ef80
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7cab1c75-4704-4559-91fb-c2edda87ef80"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-56d80bca-2125-48c5-9002-2a76dd5e78d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56d80bca-2125-48c5-9002-2a76dd5e78d9
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-56d80bca-2125-48c5-9002-2a76dd5e78d9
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-40f14583-0ccd-4c52-921d-3983598fce69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40f14583-0ccd-4c52-921d-3983598fce69
Content-Type: application/json

--- request body ---
{"handle":"qa-b9a173f59d01","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40f14583-0ccd-4c52-921d-3983598fce69
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-40f14583-0ccd-4c52-921d-3983598fce69"}
```
