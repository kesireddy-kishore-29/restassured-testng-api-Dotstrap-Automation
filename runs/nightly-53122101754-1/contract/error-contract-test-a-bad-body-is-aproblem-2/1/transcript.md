# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-11362ceb-e352-481e-931f-77a51d9d2b5d` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-69c7c9a5-dd10-4fbb-9432-0646a4e94cc7` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-16789384-936f-42c3-9e92-56b4d3d17099` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-1d761adb-23ca-4b21-b981-6d472dc80299` |
| 5 | `POST /v1/auth/token` | 422 | 77 | `qa-015f68c6-b022-4d71-964c-11c1537ce4cc` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-370b2303-fd17-4c5e-81ca-497ff708f5ad` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-80ea7e59-a0b5-4b78-974d-4bec0479d466` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-c46783f7-af64-4d07-ad55-f14ee519fcf3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-81e07126-ed99-4fc7-8776-8b55a7a35ca1` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-af950d6d-06d2-4258-bd4a-1c25578400ba` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-11362ceb-e352-481e-931f-77a51d9d2b5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11362ceb-e352-481e-931f-77a51d9d2b5d
Content-Type: application/json

--- request body ---
{"handle":"qa-dd4f20d4c9df","displayName":"QA dd4f20d4c9df","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-11362ceb-e352-481e-931f-77a51d9d2b5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Location: /v1/accounts/qa-dd4f20d4c9df
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a4caca99-fbe5-4b6d-91d7-44becbcb3e67","handle":"qa-dd4f20d4c9df","displayName":"QA dd4f20d4c9df","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.348013756Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-69c7c9a5-dd10-4fbb-9432-0646a4e94cc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69c7c9a5-dd10-4fbb-9432-0646a4e94cc7
Content-Type: application/json

--- request body ---
{"handle":"qa-099cce89c862","displayName":"QA 099cce89c862","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-69c7c9a5-dd10-4fbb-9432-0646a4e94cc7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Location: /v1/accounts/qa-099cce89c862
X-Served-Region: eu
Content-Length: 181

{"id":"acc_066087c2-a864-45b3-90f4-5f4d4bf493c8","handle":"qa-099cce89c862","displayName":"QA 099cce89c862","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.391016536Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-16789384-936f-42c3-9e92-56b4d3d17099

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16789384-936f-42c3-9e92-56b4d3d17099
Content-Type: application/json

--- request body ---
{"handle":"qa-dd4f20d4c9df","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-16789384-936f-42c3-9e92-56b4d3d17099
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a4caca99-fbe5-4b6d-91d7-44becbcb3e67"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1d761adb-23ca-4b21-b981-6d472dc80299

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d761adb-23ca-4b21-b981-6d472dc80299
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-099cce89c862","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d761adb-23ca-4b21-b981-6d472dc80299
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
Location: /v1/conversations/cnv_c4292f90-b4c5-4cc1-ac25-a00e1ca7311e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c4292f90-b4c5-4cc1-ac25-a00e1ca7311e","subject":"Error contract","status":"open","region":"eu","participants":["qa-dd4f20d4c9df","qa-099cce89c862"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:09.484118457Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-015f68c6-b022-4d71-964c-11c1537ce4cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-015f68c6-b022-4d71-964c-11c1537ce4cc
Content-Type: application/json

--- request body ---
{"handle":"qa-dd4f20d4c9df","password":"****","ttlSeconds":0}

--- response: 422 in 77 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-015f68c6-b022-4d71-964c-11c1537ce4cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-015f68c6-b022-4d71-964c-11c1537ce4cc","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-370b2303-fd17-4c5e-81ca-497ff708f5ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-370b2303-fd17-4c5e-81ca-497ff708f5ad
Content-Type: application/json

--- request body ---
{"handle":"qa-099cce89c862","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-370b2303-fd17-4c5e-81ca-497ff708f5ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_066087c2-a864-45b3-90f4-5f4d4bf493c8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-80ea7e59-a0b5-4b78-974d-4bec0479d466

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80ea7e59-a0b5-4b78-974d-4bec0479d466
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-80ea7e59-a0b5-4b78-974d-4bec0479d466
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
correlation: qa-c46783f7-af64-4d07-ad55-f14ee519fcf3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c46783f7-af64-4d07-ad55-f14ee519fcf3
Content-Type: application/json

--- request body ---
{"handle":"qa-099cce89c862","password":"****"}

--- response: 401 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c46783f7-af64-4d07-ad55-f14ee519fcf3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c46783f7-af64-4d07-ad55-f14ee519fcf3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-81e07126-ed99-4fc7-8776-8b55a7a35ca1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81e07126-ed99-4fc7-8776-8b55a7a35ca1
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-81e07126-ed99-4fc7-8776-8b55a7a35ca1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-af950d6d-06d2-4258-bd4a-1c25578400ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af950d6d-06d2-4258-bd4a-1c25578400ba
Content-Type: application/json

--- request body ---
{"handle":"qa-dd4f20d4c9df","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af950d6d-06d2-4258-bd4a-1c25578400ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-af950d6d-06d2-4258-bd4a-1c25578400ba"}
```
