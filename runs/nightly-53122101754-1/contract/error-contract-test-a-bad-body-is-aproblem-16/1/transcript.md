# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 58 | `qa-b639757f-dc9e-4185-902c-82fb69822be0` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-6ef5b24c-f6c2-41d9-8705-6337dc14e09c` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-377f303f-e008-40cf-ba98-f5ba35e0baec` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-c557585a-8854-428a-83de-052e45caa726` |
| 5 | `POST /v1/credits/purchases` | 415 | 17 | `qa-13a561a7-4faa-4948-90d6-eb35465254d9` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-df33e417-2841-49fe-bf25-ad3d34a29e9d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-29926ddb-51c2-4262-916d-69b32d371ff1` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-9cd78eb9-5706-4980-ba45-70642c8eb3d6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-6df08dd1-57bb-4443-a0dd-f985cfa6fc33` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-2905b52c-1589-4c8e-a92e-6f918eade9da` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b639757f-dc9e-4185-902c-82fb69822be0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b639757f-dc9e-4185-902c-82fb69822be0
Content-Type: application/json

--- request body ---
{"handle":"qa-e6c5021da085","displayName":"QA e6c5021da085","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-b639757f-dc9e-4185-902c-82fb69822be0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 6
Location: /v1/accounts/qa-e6c5021da085
X-Served-Region: eu
Content-Length: 181

{"id":"acc_57d0a2fa-67d9-42bc-80f8-8cc4e6598ccd","handle":"qa-e6c5021da085","displayName":"QA e6c5021da085","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.635812301Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6ef5b24c-f6c2-41d9-8705-6337dc14e09c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ef5b24c-f6c2-41d9-8705-6337dc14e09c
Content-Type: application/json

--- request body ---
{"handle":"qa-1074b93a4090","displayName":"QA 1074b93a4090","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ef5b24c-f6c2-41d9-8705-6337dc14e09c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 6
Location: /v1/accounts/qa-1074b93a4090
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c1a3a765-7320-437a-bdb0-fa48d8c605b4","handle":"qa-1074b93a4090","displayName":"QA 1074b93a4090","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.694274229Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-377f303f-e008-40cf-ba98-f5ba35e0baec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-377f303f-e008-40cf-ba98-f5ba35e0baec
Content-Type: application/json

--- request body ---
{"handle":"qa-e6c5021da085","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-377f303f-e008-40cf-ba98-f5ba35e0baec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_57d0a2fa-67d9-42bc-80f8-8cc4e6598ccd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c557585a-8854-428a-83de-052e45caa726

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c557585a-8854-428a-83de-052e45caa726
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1074b93a4090","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-c557585a-8854-428a-83de-052e45caa726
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
Location: /v1/conversations/cnv_b2b86331-5e12-4c11-badf-729dbb0f7c0a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b2b86331-5e12-4c11-badf-729dbb0f7c0a","subject":"Error contract","status":"open","region":"eu","participants":["qa-e6c5021da085","qa-1074b93a4090"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:12.763253930Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-13a561a7-4faa-4948-90d6-eb35465254d9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-173e9cab686e4606840739980a6e36b3
X-Correlation-Id: qa-13a561a7-4faa-4948-90d6-eb35465254d9
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13a561a7-4faa-4948-90d6-eb35465254d9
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-13a561a7-4faa-4948-90d6-eb35465254d9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-df33e417-2841-49fe-bf25-ad3d34a29e9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df33e417-2841-49fe-bf25-ad3d34a29e9d
Content-Type: application/json

--- request body ---
{"handle":"qa-1074b93a4090","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-df33e417-2841-49fe-bf25-ad3d34a29e9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c1a3a765-7320-437a-bdb0-fa48d8c605b4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-29926ddb-51c2-4262-916d-69b32d371ff1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29926ddb-51c2-4262-916d-69b32d371ff1
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-29926ddb-51c2-4262-916d-69b32d371ff1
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
correlation: qa-9cd78eb9-5706-4980-ba45-70642c8eb3d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cd78eb9-5706-4980-ba45-70642c8eb3d6
Content-Type: application/json

--- request body ---
{"handle":"qa-1074b93a4090","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9cd78eb9-5706-4980-ba45-70642c8eb3d6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9cd78eb9-5706-4980-ba45-70642c8eb3d6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6df08dd1-57bb-4443-a0dd-f985cfa6fc33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6df08dd1-57bb-4443-a0dd-f985cfa6fc33
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6df08dd1-57bb-4443-a0dd-f985cfa6fc33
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
correlation: qa-2905b52c-1589-4c8e-a92e-6f918eade9da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2905b52c-1589-4c8e-a92e-6f918eade9da
Content-Type: application/json

--- request body ---
{"handle":"qa-e6c5021da085","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2905b52c-1589-4c8e-a92e-6f918eade9da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2905b52c-1589-4c8e-a92e-6f918eade9da"}
```
