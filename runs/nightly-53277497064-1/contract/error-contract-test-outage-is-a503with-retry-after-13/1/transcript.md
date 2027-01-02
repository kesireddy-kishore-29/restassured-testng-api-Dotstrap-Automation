# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 8 | `qa-daecb927-a539-4f95-bc4d-bf435a0b2146` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-5ecbd48b-4546-4a11-8061-3f321b9b2db1` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-7919d2c6-430a-4cd3-b4aa-91aa46c63079` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-e458595a-6520-45d0-9d60-b652dbd1c6e2` |
| 5 | `GET /v1/credits/balance` | 503 | 12 | `qa-5dfd73f4-d083-498d-845c-e52fd16c70ae` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-8ae4fa21-1325-459e-a989-7470314f49ee` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-07eb8891-9e82-48f0-8801-8940f956c0fe` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-eaf582e9-38ef-4faa-a4c5-4ac03489c578` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-07fe1c5d-f15d-4ff7-bd04-e98598057a0a` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-9c4c573c-d88e-4a76-97c4-311dca1e1449` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-daecb927-a539-4f95-bc4d-bf435a0b2146

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-daecb927-a539-4f95-bc4d-bf435a0b2146
Content-Type: application/json

--- request body ---
{"handle":"qa-093c63490cdd","displayName":"QA 093c63490cdd","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-daecb927-a539-4f95-bc4d-bf435a0b2146
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 8
Location: /v1/accounts/qa-093c63490cdd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ee40991c-138e-47cd-ac9b-cefdac19896f","handle":"qa-093c63490cdd","displayName":"QA 093c63490cdd","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.312660272Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5ecbd48b-4546-4a11-8061-3f321b9b2db1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ecbd48b-4546-4a11-8061-3f321b9b2db1
Content-Type: application/json

--- request body ---
{"handle":"qa-e2bd2793cfd1","displayName":"QA e2bd2793cfd1","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ecbd48b-4546-4a11-8061-3f321b9b2db1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 8
Location: /v1/accounts/qa-e2bd2793cfd1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_58fa60a8-d2e6-4887-9003-38010bc6e774","handle":"qa-e2bd2793cfd1","displayName":"QA e2bd2793cfd1","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.348618025Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7919d2c6-430a-4cd3-b4aa-91aa46c63079

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7919d2c6-430a-4cd3-b4aa-91aa46c63079
Content-Type: application/json

--- request body ---
{"handle":"qa-093c63490cdd","password":"****"}

--- response: 200 in 45 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-7919d2c6-430a-4cd3-b4aa-91aa46c63079
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ee40991c-138e-47cd-ac9b-cefdac19896f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e458595a-6520-45d0-9d60-b652dbd1c6e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e458595a-6520-45d0-9d60-b652dbd1c6e2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e2bd2793cfd1","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-e458595a-6520-45d0-9d60-b652dbd1c6e2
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
Location: /v1/conversations/cnv_5764022e-05ad-4699-b87d-98b8c677ba79
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5764022e-05ad-4699-b87d-98b8c677ba79","subject":"Error contract","status":"open","region":"eu","participants":["qa-093c63490cdd","qa-e2bd2793cfd1"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.433496801Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-5dfd73f4-d083-498d-845c-e52fd16c70ae

--- request headers ---
Accept: application/json
X-Fault-Key: f6a2bf1d-ec4a-48d6-808a-f0fa5961669b
X-Fault: unavailable-once
X-Correlation-Id: qa-5dfd73f4-d083-498d-845c-e52fd16c70ae
Content-Type: application/json

--- response: 503 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5dfd73f4-d083-498d-845c-e52fd16c70ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-5dfd73f4-d083-498d-845c-e52fd16c70ae"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8ae4fa21-1325-459e-a989-7470314f49ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ae4fa21-1325-459e-a989-7470314f49ee
Content-Type: application/json

--- request body ---
{"handle":"qa-e2bd2793cfd1","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ae4fa21-1325-459e-a989-7470314f49ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_58fa60a8-d2e6-4887-9003-38010bc6e774"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-07eb8891-9e82-48f0-8801-8940f956c0fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07eb8891-9e82-48f0-8801-8940f956c0fe
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-07eb8891-9e82-48f0-8801-8940f956c0fe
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
correlation: qa-eaf582e9-38ef-4faa-a4c5-4ac03489c578

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eaf582e9-38ef-4faa-a4c5-4ac03489c578
Content-Type: application/json

--- request body ---
{"handle":"qa-e2bd2793cfd1","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eaf582e9-38ef-4faa-a4c5-4ac03489c578
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eaf582e9-38ef-4faa-a4c5-4ac03489c578"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-07fe1c5d-f15d-4ff7-bd04-e98598057a0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07fe1c5d-f15d-4ff7-bd04-e98598057a0a
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-07fe1c5d-f15d-4ff7-bd04-e98598057a0a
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
correlation: qa-9c4c573c-d88e-4a76-97c4-311dca1e1449

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c4c573c-d88e-4a76-97c4-311dca1e1449
Content-Type: application/json

--- request body ---
{"handle":"qa-093c63490cdd","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c4c573c-d88e-4a76-97c4-311dca1e1449
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c4c573c-d88e-4a76-97c4-311dca1e1449"}
```
