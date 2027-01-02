# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-ae004d7b-9df0-40a4-92ea-2889d8b061c7` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-dbfeb9a6-11ca-40c7-86ed-58f617744a36` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-8db4a14a-509f-4bc1-b8a9-041020d4b88b` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-2fb3d36c-9d22-4970-b311-59cbe2aa085a` |
| 5 | `GET /v1/admin/stats` | 503 | 29 | `qa-fd22fedb-f878-4f5f-8683-8e19329f7173` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-1afcdaca-cb75-48e8-9b13-11a3d139b07e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-fedbfb2a-68b8-486c-b0fa-a10dd6640178` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-8e1da37d-b14c-4087-9c3f-9a62092a6955` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-074dac38-0fc7-4298-bd01-2cd0311413bf` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-8205b464-02a7-49cd-9db4-78bceac10cfe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ae004d7b-9df0-40a4-92ea-2889d8b061c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae004d7b-9df0-40a4-92ea-2889d8b061c7
Content-Type: application/json

--- request body ---
{"handle":"qa-44bb3ae7a5b3","displayName":"QA 44bb3ae7a5b3","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae004d7b-9df0-40a4-92ea-2889d8b061c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 6
Location: /v1/accounts/qa-44bb3ae7a5b3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d90a09c1-3193-4595-b0b2-b355ca8aa470","handle":"qa-44bb3ae7a5b3","displayName":"QA 44bb3ae7a5b3","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.516579250Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dbfeb9a6-11ca-40c7-86ed-58f617744a36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbfeb9a6-11ca-40c7-86ed-58f617744a36
Content-Type: application/json

--- request body ---
{"handle":"qa-4677c3ba0a63","displayName":"QA 4677c3ba0a63","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbfeb9a6-11ca-40c7-86ed-58f617744a36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 6
Location: /v1/accounts/qa-4677c3ba0a63
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c3ff1b25-5acd-4714-b318-5a7d07f99533","handle":"qa-4677c3ba0a63","displayName":"QA 4677c3ba0a63","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.566529450Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8db4a14a-509f-4bc1-b8a9-041020d4b88b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8db4a14a-509f-4bc1-b8a9-041020d4b88b
Content-Type: application/json

--- request body ---
{"handle":"qa-44bb3ae7a5b3","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-8db4a14a-509f-4bc1-b8a9-041020d4b88b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d90a09c1-3193-4595-b0b2-b355ca8aa470"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2fb3d36c-9d22-4970-b311-59cbe2aa085a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fb3d36c-9d22-4970-b311-59cbe2aa085a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4677c3ba0a63","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fb3d36c-9d22-4970-b311-59cbe2aa085a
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
Location: /v1/conversations/cnv_135afc49-bc22-4daa-bd51-5c2ee8cd5ba7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_135afc49-bc22-4daa-bd51-5c2ee8cd5ba7","subject":"Error contract","status":"open","region":"eu","participants":["qa-44bb3ae7a5b3","qa-4677c3ba0a63"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:12.630569527Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-fd22fedb-f878-4f5f-8683-8e19329f7173

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: be7d20b1-c8bb-40ed-8033-16a9bdc20605
X-Correlation-Id: qa-fd22fedb-f878-4f5f-8683-8e19329f7173
Content-Type: application/json

--- response: 503 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fd22fedb-f878-4f5f-8683-8e19329f7173
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-fd22fedb-f878-4f5f-8683-8e19329f7173"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1afcdaca-cb75-48e8-9b13-11a3d139b07e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1afcdaca-cb75-48e8-9b13-11a3d139b07e
Content-Type: application/json

--- request body ---
{"handle":"qa-4677c3ba0a63","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-1afcdaca-cb75-48e8-9b13-11a3d139b07e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c3ff1b25-5acd-4714-b318-5a7d07f99533"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fedbfb2a-68b8-486c-b0fa-a10dd6640178

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fedbfb2a-68b8-486c-b0fa-a10dd6640178
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fedbfb2a-68b8-486c-b0fa-a10dd6640178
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
correlation: qa-8e1da37d-b14c-4087-9c3f-9a62092a6955

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e1da37d-b14c-4087-9c3f-9a62092a6955
Content-Type: application/json

--- request body ---
{"handle":"qa-4677c3ba0a63","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e1da37d-b14c-4087-9c3f-9a62092a6955
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8e1da37d-b14c-4087-9c3f-9a62092a6955"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-074dac38-0fc7-4298-bd01-2cd0311413bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-074dac38-0fc7-4298-bd01-2cd0311413bf
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-074dac38-0fc7-4298-bd01-2cd0311413bf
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
correlation: qa-8205b464-02a7-49cd-9db4-78bceac10cfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8205b464-02a7-49cd-9db4-78bceac10cfe
Content-Type: application/json

--- request body ---
{"handle":"qa-44bb3ae7a5b3","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8205b464-02a7-49cd-9db4-78bceac10cfe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8205b464-02a7-49cd-9db4-78bceac10cfe"}
```
