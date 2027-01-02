# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 48 | `qa-fee03439-0eb3-40d7-80ad-ddc2350ab41b` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-4ca5bce0-90f3-4b5e-9e55-3eb820ab8005` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-c0949de4-5f05-4966-b04c-57844796a8d7` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-b22046db-ddff-4f03-89c2-e997914f1ebe` |
| 5 | `GET /v1/conversations` | 503 | 22 | `qa-3fb3ef4a-26f9-4f4b-8286-97b4b36dce8e` |
| 6 | `POST /v1/auth/token` | 200 | 50 | `qa-4e3db73c-71de-46af-bdf0-956d099d500b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-c0f6bd66-6be7-4f83-a8a9-26edbb56f6e7` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-6153167c-3bc8-412e-bc00-464756dc9a6b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-7ebc91a0-6674-4e08-98f6-952f35bc769e` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-41762451-582a-4aa7-8d02-30b6715e7a53` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fee03439-0eb3-40d7-80ad-ddc2350ab41b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fee03439-0eb3-40d7-80ad-ddc2350ab41b
Content-Type: application/json

--- request body ---
{"handle":"qa-4b81c5f4363e","displayName":"QA 4b81c5f4363e","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-fee03439-0eb3-40d7-80ad-ddc2350ab41b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 8
Location: /v1/accounts/qa-4b81c5f4363e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_20ccdfd6-d791-46f7-98e9-b5f530eae201","handle":"qa-4b81c5f4363e","displayName":"QA 4b81c5f4363e","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.042212039Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4ca5bce0-90f3-4b5e-9e55-3eb820ab8005

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ca5bce0-90f3-4b5e-9e55-3eb820ab8005
Content-Type: application/json

--- request body ---
{"handle":"qa-55e6bd553bb3","displayName":"QA 55e6bd553bb3","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ca5bce0-90f3-4b5e-9e55-3eb820ab8005
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 8
Location: /v1/accounts/qa-55e6bd553bb3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bead2423-f331-43cc-8922-11d936266817","handle":"qa-55e6bd553bb3","displayName":"QA 55e6bd553bb3","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.088272464Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c0949de4-5f05-4966-b04c-57844796a8d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0949de4-5f05-4966-b04c-57844796a8d7
Content-Type: application/json

--- request body ---
{"handle":"qa-4b81c5f4363e","password":"****"}

--- response: 200 in 50 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0949de4-5f05-4966-b04c-57844796a8d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_20ccdfd6-d791-46f7-98e9-b5f530eae201"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b22046db-ddff-4f03-89c2-e997914f1ebe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b22046db-ddff-4f03-89c2-e997914f1ebe
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-55e6bd553bb3","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-b22046db-ddff-4f03-89c2-e997914f1ebe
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
Location: /v1/conversations/cnv_64f05988-fa3b-43e5-b2da-6eb0cc658fdb
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_64f05988-fa3b-43e5-b2da-6eb0cc658fdb","subject":"Error contract","status":"open","region":"eu","participants":["qa-4b81c5f4363e","qa-55e6bd553bb3"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.178646502Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-3fb3ef4a-26f9-4f4b-8286-97b4b36dce8e

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: dd0e6acc-ccc8-4cb9-be0a-937e37f5f490
X-Correlation-Id: qa-3fb3ef4a-26f9-4f4b-8286-97b4b36dce8e
Content-Type: application/json

--- response: 503 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3fb3ef4a-26f9-4f4b-8286-97b4b36dce8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-3fb3ef4a-26f9-4f4b-8286-97b4b36dce8e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4e3db73c-71de-46af-bdf0-956d099d500b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e3db73c-71de-46af-bdf0-956d099d500b
Content-Type: application/json

--- request body ---
{"handle":"qa-55e6bd553bb3","password":"****"}

--- response: 200 in 50 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e3db73c-71de-46af-bdf0-956d099d500b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bead2423-f331-43cc-8922-11d936266817"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c0f6bd66-6be7-4f83-a8a9-26edbb56f6e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0f6bd66-6be7-4f83-a8a9-26edbb56f6e7
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c0f6bd66-6be7-4f83-a8a9-26edbb56f6e7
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
correlation: qa-6153167c-3bc8-412e-bc00-464756dc9a6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6153167c-3bc8-412e-bc00-464756dc9a6b
Content-Type: application/json

--- request body ---
{"handle":"qa-55e6bd553bb3","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6153167c-3bc8-412e-bc00-464756dc9a6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6153167c-3bc8-412e-bc00-464756dc9a6b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7ebc91a0-6674-4e08-98f6-952f35bc769e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ebc91a0-6674-4e08-98f6-952f35bc769e
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7ebc91a0-6674-4e08-98f6-952f35bc769e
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
correlation: qa-41762451-582a-4aa7-8d02-30b6715e7a53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41762451-582a-4aa7-8d02-30b6715e7a53
Content-Type: application/json

--- request body ---
{"handle":"qa-4b81c5f4363e","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-41762451-582a-4aa7-8d02-30b6715e7a53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-41762451-582a-4aa7-8d02-30b6715e7a53"}
```
