# Transcript: A handle that is already taken is a 409

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#takenHandleIsA409` |
| Features | FEAT-ACCT-01, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 417 | `qa-84628ef6-0e02-44d4-bf5b-fb10acbfb1e7` |
| 2 | `POST /v1/accounts` | 409 | 18 | `qa-9dbbd6d2-ea87-42f2-b649-ce55c10cf6ee` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-8d6b2c12-90ac-49bf-af82-3c381a84479b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-e104f37c-0d6a-44bb-820b-6af59739fd87` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-e014f7dc-510c-478e-a71d-a3f91ac67aac` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-84628ef6-0e02-44d4-bf5b-fb10acbfb1e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84628ef6-0e02-44d4-bf5b-fb10acbfb1e7
Content-Type: application/json

--- request body ---
{"handle":"qa-21fb47495108","displayName":"QA 21fb47495108","password":"****","region":"eu"}

--- response: 201 in 417 ms ---
Date: Sat, 02 Jan 2027 09:19:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-84628ef6-0e02-44d4-bf5b-fb10acbfb1e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-21fb47495108
X-Served-Region: eu
Content-Length: 181

{"id":"acc_06e1785a-fd58-4c3b-adc3-3b58bfa193f6","handle":"qa-21fb47495108","displayName":"QA 21fb47495108","region":"eu","role":"user","createdAt":"2027-01-02T09:19:40.311163513Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9dbbd6d2-ea87-42f2-b649-ce55c10cf6ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9dbbd6d2-ea87-42f2-b649-ce55c10cf6ee
Content-Type: application/json

--- request body ---
{"handle":"qa-21fb47495108","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 18 ms ---
Date: Sat, 02 Jan 2027 09:19:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9dbbd6d2-ea87-42f2-b649-ce55c10cf6ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-21fb47495108' is in use.","instance":"/v1/accounts","correlationId":"qa-9dbbd6d2-ea87-42f2-b649-ce55c10cf6ee"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8d6b2c12-90ac-49bf-af82-3c381a84479b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d6b2c12-90ac-49bf-af82-3c381a84479b
Content-Type: application/json

--- request body ---
{"handle":"qa-21fb47495108","password":"****"}

--- response: 200 in 23 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d6b2c12-90ac-49bf-af82-3c381a84479b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06e1785a-fd58-4c3b-adc3-3b58bfa193f6"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e104f37c-0d6a-44bb-820b-6af59739fd87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e104f37c-0d6a-44bb-820b-6af59739fd87
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e104f37c-0d6a-44bb-820b-6af59739fd87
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-e014f7dc-510c-478e-a71d-a3f91ac67aac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e014f7dc-510c-478e-a71d-a3f91ac67aac
Content-Type: application/json

--- request body ---
{"handle":"qa-21fb47495108","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e014f7dc-510c-478e-a71d-a3f91ac67aac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e014f7dc-510c-478e-a71d-a3f91ac67aac"}
```
