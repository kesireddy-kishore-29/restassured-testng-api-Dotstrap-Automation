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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-8acdee15-3bbb-4a05-8a08-911c87e55029` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-74df3ff7-1583-4d35-8f53-a60f1df02cb9` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-cf4a41a3-b1fe-477c-beeb-d8104f378b3a` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-8ee3d5d8-e12a-4e7b-b071-ad3ac66c6d21` |
| 5 | `GET /v1/credits/balance` | 503 | 15 | `qa-70538ce1-bda8-44cf-af3f-71b7b8b3cc60` |
| 6 | `POST /v1/auth/token` | 200 | 52 | `qa-9fec43a2-33b0-4d40-ae31-c62025a98582` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-bb127dc6-7934-40cc-8fda-810254660e1a` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-9891e64f-04fb-4796-92b5-da2094c54962` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-f6a6d3da-556d-4650-acba-eb11d7be27c8` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-47e58cc2-e7ba-4daa-9f09-f6808e4d2df6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8acdee15-3bbb-4a05-8a08-911c87e55029

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8acdee15-3bbb-4a05-8a08-911c87e55029
Content-Type: application/json

--- request body ---
{"handle":"qa-c5d37f348c06","displayName":"QA c5d37f348c06","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-8acdee15-3bbb-4a05-8a08-911c87e55029
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 6
Location: /v1/accounts/qa-c5d37f348c06
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bfc65124-11e9-4345-9cce-599883b367fa","handle":"qa-c5d37f348c06","displayName":"QA c5d37f348c06","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.248101902Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-74df3ff7-1583-4d35-8f53-a60f1df02cb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74df3ff7-1583-4d35-8f53-a60f1df02cb9
Content-Type: application/json

--- request body ---
{"handle":"qa-a74604fc3d9e","displayName":"QA a74604fc3d9e","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-74df3ff7-1583-4d35-8f53-a60f1df02cb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 6
Location: /v1/accounts/qa-a74604fc3d9e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ba887f85-94f1-4dd6-ac94-8146d2e3b2ed","handle":"qa-a74604fc3d9e","displayName":"QA a74604fc3d9e","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.277111963Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cf4a41a3-b1fe-477c-beeb-d8104f378b3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf4a41a3-b1fe-477c-beeb-d8104f378b3a
Content-Type: application/json

--- request body ---
{"handle":"qa-c5d37f348c06","password":"****"}

--- response: 200 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf4a41a3-b1fe-477c-beeb-d8104f378b3a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfc65124-11e9-4345-9cce-599883b367fa"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8ee3d5d8-e12a-4e7b-b071-ad3ac66c6d21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ee3d5d8-e12a-4e7b-b071-ad3ac66c6d21
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a74604fc3d9e","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ee3d5d8-e12a-4e7b-b071-ad3ac66c6d21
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
Location: /v1/conversations/cnv_f47860e1-e9de-4b91-a7fd-ca9acd42401b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f47860e1-e9de-4b91-a7fd-ca9acd42401b","subject":"Error contract","status":"open","region":"eu","participants":["qa-c5d37f348c06","qa-a74604fc3d9e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:52.343684776Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-70538ce1-bda8-44cf-af3f-71b7b8b3cc60

--- request headers ---
Accept: application/json
X-Fault-Key: be12e710-1428-4911-9201-5c365c95892d
X-Fault: unavailable-once
X-Correlation-Id: qa-70538ce1-bda8-44cf-af3f-71b7b8b3cc60
Content-Type: application/json

--- response: 503 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-70538ce1-bda8-44cf-af3f-71b7b8b3cc60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-70538ce1-bda8-44cf-af3f-71b7b8b3cc60"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9fec43a2-33b0-4d40-ae31-c62025a98582

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fec43a2-33b0-4d40-ae31-c62025a98582
Content-Type: application/json

--- request body ---
{"handle":"qa-a74604fc3d9e","password":"****"}

--- response: 200 in 52 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fec43a2-33b0-4d40-ae31-c62025a98582
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba887f85-94f1-4dd6-ac94-8146d2e3b2ed"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bb127dc6-7934-40cc-8fda-810254660e1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb127dc6-7934-40cc-8fda-810254660e1a
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bb127dc6-7934-40cc-8fda-810254660e1a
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
correlation: qa-9891e64f-04fb-4796-92b5-da2094c54962

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9891e64f-04fb-4796-92b5-da2094c54962
Content-Type: application/json

--- request body ---
{"handle":"qa-a74604fc3d9e","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9891e64f-04fb-4796-92b5-da2094c54962
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9891e64f-04fb-4796-92b5-da2094c54962"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f6a6d3da-556d-4650-acba-eb11d7be27c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6a6d3da-556d-4650-acba-eb11d7be27c8
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f6a6d3da-556d-4650-acba-eb11d7be27c8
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
correlation: qa-47e58cc2-e7ba-4daa-9f09-f6808e4d2df6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47e58cc2-e7ba-4daa-9f09-f6808e4d2df6
Content-Type: application/json

--- request body ---
{"handle":"qa-c5d37f348c06","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-47e58cc2-e7ba-4daa-9f09-f6808e4d2df6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-47e58cc2-e7ba-4daa-9f09-f6808e4d2df6"}
```
