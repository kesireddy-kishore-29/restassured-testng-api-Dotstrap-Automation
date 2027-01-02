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
| 1 | `POST /v1/accounts` | 201 | 419 | `qa-3b57ad3d-0006-45aa-adb1-1d9b5daa7a3e` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-ca356579-06a9-4070-afb2-4c987bd0ef92` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-43efb61f-eeac-4f39-a329-6444b7fde693` |
| 4 | `POST /v1/conversations` | 201 | 60 | `qa-3c53bfff-68cf-4a16-b708-9f7fbf6bc191` |
| 5 | `POST /v1/auth/token` | 422 | 54 | `qa-c35e15fd-04b0-4cff-ac6e-ca2c75dbd3aa` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-ad01f3ae-797a-47be-8fd2-7fce860b606a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-b09c6d96-d0f4-4219-ad68-131fec1ca2e4` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-56ab2865-75bc-41f0-89c5-4d61b0068db0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-58bef5f8-09ee-4d48-929c-9163f9768fad` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-a4a62170-0d27-4ddf-8eaa-bb5f0aa71909` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3b57ad3d-0006-45aa-adb1-1d9b5daa7a3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b57ad3d-0006-45aa-adb1-1d9b5daa7a3e
Content-Type: application/json

--- request body ---
{"handle":"qa-2ff928d9b48e","displayName":"QA 2ff928d9b48e","password":"****","region":"eu"}

--- response: 201 in 419 ms ---
Date: Sat, 02 Jan 2027 09:19:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b57ad3d-0006-45aa-adb1-1d9b5daa7a3e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-2ff928d9b48e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4be32bf8-ca75-438a-baaf-1526db5c9379","handle":"qa-2ff928d9b48e","displayName":"QA 2ff928d9b48e","region":"eu","role":"user","createdAt":"2027-01-02T09:19:58.778705193Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ca356579-06a9-4070-afb2-4c987bd0ef92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca356579-06a9-4070-afb2-4c987bd0ef92
Content-Type: application/json

--- request body ---
{"handle":"qa-adf680c26970","displayName":"QA adf680c26970","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca356579-06a9-4070-afb2-4c987bd0ef92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-adf680c26970
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b6e343ef-d4d5-4fab-bd74-6c1fcbbdd80b","handle":"qa-adf680c26970","displayName":"QA adf680c26970","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.167752981Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-43efb61f-eeac-4f39-a329-6444b7fde693

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43efb61f-eeac-4f39-a329-6444b7fde693
Content-Type: application/json

--- request body ---
{"handle":"qa-2ff928d9b48e","password":"****"}

--- response: 200 in 45 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-43efb61f-eeac-4f39-a329-6444b7fde693
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4be32bf8-ca75-438a-baaf-1526db5c9379"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3c53bfff-68cf-4a16-b708-9f7fbf6bc191

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c53bfff-68cf-4a16-b708-9f7fbf6bc191
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-adf680c26970","subject":"Error contract","message":"Hi"}

--- response: 201 in 60 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c53bfff-68cf-4a16-b708-9f7fbf6bc191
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
Location: /v1/conversations/cnv_cd587e61-050a-496b-b48e-494111c8dcff
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_cd587e61-050a-496b-b48e-494111c8dcff","subject":"Error contract","status":"open","region":"eu","participants":["qa-2ff928d9b48e","qa-adf680c26970"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:59.336863613Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-c35e15fd-04b0-4cff-ac6e-ca2c75dbd3aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c35e15fd-04b0-4cff-ac6e-ca2c75dbd3aa
Content-Type: application/json

--- request body ---
{"handle":"qa-2ff928d9b48e","password":"****","ttlSeconds":0}

--- response: 422 in 54 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c35e15fd-04b0-4cff-ac6e-ca2c75dbd3aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 10
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-c35e15fd-04b0-4cff-ac6e-ca2c75dbd3aa","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ad01f3ae-797a-47be-8fd2-7fce860b606a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad01f3ae-797a-47be-8fd2-7fce860b606a
Content-Type: application/json

--- request body ---
{"handle":"qa-adf680c26970","password":"****"}

--- response: 200 in 21 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad01f3ae-797a-47be-8fd2-7fce860b606a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b6e343ef-d4d5-4fab-bd74-6c1fcbbdd80b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b09c6d96-d0f4-4219-ad68-131fec1ca2e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b09c6d96-d0f4-4219-ad68-131fec1ca2e4
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b09c6d96-d0f4-4219-ad68-131fec1ca2e4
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
correlation: qa-56ab2865-75bc-41f0-89c5-4d61b0068db0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56ab2865-75bc-41f0-89c5-4d61b0068db0
Content-Type: application/json

--- request body ---
{"handle":"qa-adf680c26970","password":"****"}

--- response: 401 in 18 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-56ab2865-75bc-41f0-89c5-4d61b0068db0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-56ab2865-75bc-41f0-89c5-4d61b0068db0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-58bef5f8-09ee-4d48-929c-9163f9768fad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58bef5f8-09ee-4d48-929c-9163f9768fad
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-58bef5f8-09ee-4d48-929c-9163f9768fad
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
correlation: qa-a4a62170-0d27-4ddf-8eaa-bb5f0aa71909

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4a62170-0d27-4ddf-8eaa-bb5f0aa71909
Content-Type: application/json

--- request body ---
{"handle":"qa-2ff928d9b48e","password":"****"}

--- response: 401 in 23 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a4a62170-0d27-4ddf-8eaa-bb5f0aa71909
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a4a62170-0d27-4ddf-8eaa-bb5f0aa71909"}
```
