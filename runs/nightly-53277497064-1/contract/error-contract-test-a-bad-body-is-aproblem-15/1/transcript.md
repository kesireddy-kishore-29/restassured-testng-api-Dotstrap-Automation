# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[15]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-d8c923d1-760c-4e05-8fdc-92961b272258` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-7a7e82f0-4d20-43a4-bf15-5a7645d75793` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-7ddd003f-5a7a-4e93-8479-9dd4a67ff5ca` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-88be1855-50f3-4ac1-87c7-f17e5b6878c8` |
| 5 | `POST /v1/credits/purchases` | 400 | 5 | `qa-148d6ffb-8bd2-4b7f-a2a6-f18781170f1a` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-40fbe68f-94dc-4ee5-947a-02125e97391c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-93111005-dfea-4e28-8afe-2a3af92e2faf` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-8decbb39-3192-4825-9a57-01180eee7871` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-ecabde20-bbf0-4a31-971f-aee218486021` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-91592d61-661b-42be-818f-fed332c2f6d2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d8c923d1-760c-4e05-8fdc-92961b272258

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8c923d1-760c-4e05-8fdc-92961b272258
Content-Type: application/json

--- request body ---
{"handle":"qa-fe487760517c","displayName":"QA fe487760517c","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8c923d1-760c-4e05-8fdc-92961b272258
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 8
Location: /v1/accounts/qa-fe487760517c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_18cbecdf-e7fc-41d0-9045-5bd69e2085e4","handle":"qa-fe487760517c","displayName":"QA fe487760517c","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.507377818Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7a7e82f0-4d20-43a4-bf15-5a7645d75793

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a7e82f0-4d20-43a4-bf15-5a7645d75793
Content-Type: application/json

--- request body ---
{"handle":"qa-0de1ebf57a5e","displayName":"QA 0de1ebf57a5e","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a7e82f0-4d20-43a4-bf15-5a7645d75793
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 8
Location: /v1/accounts/qa-0de1ebf57a5e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_929b6a63-2f91-4d94-b9a9-12dabdc3a1b1","handle":"qa-0de1ebf57a5e","displayName":"QA 0de1ebf57a5e","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.531063786Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7ddd003f-5a7a-4e93-8479-9dd4a67ff5ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ddd003f-5a7a-4e93-8479-9dd4a67ff5ca
Content-Type: application/json

--- request body ---
{"handle":"qa-fe487760517c","password":"****"}

--- response: 200 in 26 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ddd003f-5a7a-4e93-8479-9dd4a67ff5ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18cbecdf-e7fc-41d0-9045-5bd69e2085e4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-88be1855-50f3-4ac1-87c7-f17e5b6878c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88be1855-50f3-4ac1-87c7-f17e5b6878c8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0de1ebf57a5e","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-88be1855-50f3-4ac1-87c7-f17e5b6878c8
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
Location: /v1/conversations/cnv_ab30e56b-f1c6-4dcd-b1ca-7f8be9f49668
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ab30e56b-f1c6-4dcd-b1ca-7f8be9f49668","subject":"Error contract","status":"open","region":"eu","participants":["qa-fe487760517c","qa-0de1ebf57a5e"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.590219916Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-148d6ffb-8bd2-4b7f-a2a6-f18781170f1a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6aa4975070b7438e8cb2df86e2e8b519
X-Correlation-Id: qa-148d6ffb-8bd2-4b7f-a2a6-f18781170f1a
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-148d6ffb-8bd2-4b7f-a2a6-f18781170f1a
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
Content-Length: 262

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-148d6ffb-8bd2-4b7f-a2a6-f18781170f1a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-40fbe68f-94dc-4ee5-947a-02125e97391c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40fbe68f-94dc-4ee5-947a-02125e97391c
Content-Type: application/json

--- request body ---
{"handle":"qa-0de1ebf57a5e","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-40fbe68f-94dc-4ee5-947a-02125e97391c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_929b6a63-2f91-4d94-b9a9-12dabdc3a1b1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-93111005-dfea-4e28-8afe-2a3af92e2faf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93111005-dfea-4e28-8afe-2a3af92e2faf
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-93111005-dfea-4e28-8afe-2a3af92e2faf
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
correlation: qa-8decbb39-3192-4825-9a57-01180eee7871

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8decbb39-3192-4825-9a57-01180eee7871
Content-Type: application/json

--- request body ---
{"handle":"qa-0de1ebf57a5e","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8decbb39-3192-4825-9a57-01180eee7871
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8decbb39-3192-4825-9a57-01180eee7871"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ecabde20-bbf0-4a31-971f-aee218486021

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecabde20-bbf0-4a31-971f-aee218486021
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ecabde20-bbf0-4a31-971f-aee218486021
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
correlation: qa-91592d61-661b-42be-818f-fed332c2f6d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91592d61-661b-42be-818f-fed332c2f6d2
Content-Type: application/json

--- request body ---
{"handle":"qa-fe487760517c","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91592d61-661b-42be-818f-fed332c2f6d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-91592d61-661b-42be-818f-fed332c2f6d2"}
```
