# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 56 | `qa-66001a75-fe97-4bdf-b3e8-3e94c3ba6a7d` |
| 2 | `POST /v1/accounts` | 201 | 6 | `qa-5ab8044d-43ba-4752-a25a-b89ba71cef47` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-30530245-a490-4087-97f5-84486c6d44e6` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-8c4953e5-4177-414f-a471-b4882b6aa328` |
| 5 | `GET /v1/conversations/{id}` | 503 | 20 | `qa-16b7323d-1a80-406c-b170-fef41819a55c` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-eea2eb17-c94a-449a-b945-34687b0177ee` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-a40f9e9b-b70a-4f91-bb62-bb00101a53aa` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-d285dcff-4ec4-4fce-b160-b661fb3cbad2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-4334575c-ca53-4dc3-be66-15a9f8acbaf9` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-6331ea3f-be5f-45fa-9772-cce13c1376ae` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-66001a75-fe97-4bdf-b3e8-3e94c3ba6a7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66001a75-fe97-4bdf-b3e8-3e94c3ba6a7d
Content-Type: application/json

--- request body ---
{"handle":"qa-66fb6ccd3348","displayName":"QA 66fb6ccd3348","password":"****","region":"eu"}

--- response: 201 in 56 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-66001a75-fe97-4bdf-b3e8-3e94c3ba6a7d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 8
Location: /v1/accounts/qa-66fb6ccd3348
X-Served-Region: eu
Content-Length: 181

{"id":"acc_da022f28-10d2-4655-ab21-50dea4537bc6","handle":"qa-66fb6ccd3348","displayName":"QA 66fb6ccd3348","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.893059052Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5ab8044d-43ba-4752-a25a-b89ba71cef47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ab8044d-43ba-4752-a25a-b89ba71cef47
Content-Type: application/json

--- request body ---
{"handle":"qa-6daaaace0033","displayName":"QA 6daaaace0033","password":"****","region":"eu"}

--- response: 201 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ab8044d-43ba-4752-a25a-b89ba71cef47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 8
Location: /v1/accounts/qa-6daaaace0033
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c6e89d82-552d-4923-bf32-f34a7c4e8869","handle":"qa-6daaaace0033","displayName":"QA 6daaaace0033","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.957717424Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-30530245-a490-4087-97f5-84486c6d44e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30530245-a490-4087-97f5-84486c6d44e6
Content-Type: application/json

--- request body ---
{"handle":"qa-66fb6ccd3348","password":"****"}

--- response: 200 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-30530245-a490-4087-97f5-84486c6d44e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_da022f28-10d2-4655-ab21-50dea4537bc6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8c4953e5-4177-414f-a471-b4882b6aa328

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c4953e5-4177-414f-a471-b4882b6aa328
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6daaaace0033","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c4953e5-4177-414f-a471-b4882b6aa328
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
Location: /v1/conversations/cnv_4ff92564-4665-4f12-81f3-3ff4fd07e71c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4ff92564-4665-4f12-81f3-3ff4fd07e71c","subject":"Error contract","status":"open","region":"eu","participants":["qa-66fb6ccd3348","qa-6daaaace0033"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.031378720Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_4ff92564-4665-4f12-81f3-3ff4fd07e71c
correlation: qa-16b7323d-1a80-406c-b170-fef41819a55c

--- request headers ---
Accept: application/json
X-Fault-Key: 0da3b849-e600-4cd6-9163-aa40485b415b
X-Fault: unavailable-once
X-Correlation-Id: qa-16b7323d-1a80-406c-b170-fef41819a55c
Content-Type: application/json

--- response: 503 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16b7323d-1a80-406c-b170-fef41819a55c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_4ff92564-4665-4f12-81f3-3ff4fd07e71c","correlationId":"qa-16b7323d-1a80-406c-b170-fef41819a55c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-eea2eb17-c94a-449a-b945-34687b0177ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eea2eb17-c94a-449a-b945-34687b0177ee
Content-Type: application/json

--- request body ---
{"handle":"qa-6daaaace0033","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-eea2eb17-c94a-449a-b945-34687b0177ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c6e89d82-552d-4923-bf32-f34a7c4e8869"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a40f9e9b-b70a-4f91-bb62-bb00101a53aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a40f9e9b-b70a-4f91-bb62-bb00101a53aa
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a40f9e9b-b70a-4f91-bb62-bb00101a53aa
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
correlation: qa-d285dcff-4ec4-4fce-b160-b661fb3cbad2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d285dcff-4ec4-4fce-b160-b661fb3cbad2
Content-Type: application/json

--- request body ---
{"handle":"qa-6daaaace0033","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d285dcff-4ec4-4fce-b160-b661fb3cbad2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d285dcff-4ec4-4fce-b160-b661fb3cbad2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4334575c-ca53-4dc3-be66-15a9f8acbaf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4334575c-ca53-4dc3-be66-15a9f8acbaf9
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4334575c-ca53-4dc3-be66-15a9f8acbaf9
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
correlation: qa-6331ea3f-be5f-45fa-9772-cce13c1376ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6331ea3f-be5f-45fa-9772-cce13c1376ae
Content-Type: application/json

--- request body ---
{"handle":"qa-66fb6ccd3348","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6331ea3f-be5f-45fa-9772-cce13c1376ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6331ea3f-be5f-45fa-9772-cce13c1376ae"}
```
