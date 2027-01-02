# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-98f5ab14-fab5-4df6-818d-603eec985b6b` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-60565006-e43a-4f16-b833-bb2276369a2f` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-d1eb19fa-f2e9-4fb1-a338-5c9a970f4b7d` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-0c55e72b-6c9d-4663-9955-526a3d54a7ce` |
| 5 | `PATCH /v1/accounts/me` | 400 | 24 | `qa-1e0c2e0a-e805-444f-b718-cd4e531105c5` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-87ae607b-6c1e-4871-817e-fcd4318f2ffc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-5118c304-112a-4f1e-a469-3fb31135ed75` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-c2ec4f46-5e05-48ac-a200-b0df4d44cc63` |
| 9 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-e129c4cc-c2d6-410d-b799-9d574e9a489e` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-19f66500-f5e1-4f0d-a307-1cbb3021d84e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-98f5ab14-fab5-4df6-818d-603eec985b6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98f5ab14-fab5-4df6-818d-603eec985b6b
Content-Type: application/json

--- request body ---
{"handle":"qa-ec87ef63e3bf","displayName":"QA ec87ef63e3bf","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-98f5ab14-fab5-4df6-818d-603eec985b6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 9
Location: /v1/accounts/qa-ec87ef63e3bf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0b5bd974-1adc-4f64-93eb-7f2b3c297b1f","handle":"qa-ec87ef63e3bf","displayName":"QA ec87ef63e3bf","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.458481357Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-60565006-e43a-4f16-b833-bb2276369a2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60565006-e43a-4f16-b833-bb2276369a2f
Content-Type: application/json

--- request body ---
{"handle":"qa-20b6dd3b0eb2","displayName":"QA 20b6dd3b0eb2","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-60565006-e43a-4f16-b833-bb2276369a2f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 9
Location: /v1/accounts/qa-20b6dd3b0eb2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_508b9aab-1894-40a3-bb6d-1c82e0ad7547","handle":"qa-20b6dd3b0eb2","displayName":"QA 20b6dd3b0eb2","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.515993746Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d1eb19fa-f2e9-4fb1-a338-5c9a970f4b7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1eb19fa-f2e9-4fb1-a338-5c9a970f4b7d
Content-Type: application/json

--- request body ---
{"handle":"qa-ec87ef63e3bf","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1eb19fa-f2e9-4fb1-a338-5c9a970f4b7d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0b5bd974-1adc-4f64-93eb-7f2b3c297b1f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0c55e72b-6c9d-4663-9955-526a3d54a7ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c55e72b-6c9d-4663-9955-526a3d54a7ce
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-20b6dd3b0eb2","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c55e72b-6c9d-4663-9955-526a3d54a7ce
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
Location: /v1/conversations/cnv_a17e4bd2-dc19-4724-a57a-bfc20ff794df
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a17e4bd2-dc19-4724-a57a-bfc20ff794df","subject":"Error contract","status":"open","region":"eu","participants":["qa-ec87ef63e3bf","qa-20b6dd3b0eb2"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:00.617328598Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-1e0c2e0a-e805-444f-b718-cd4e531105c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e0c2e0a-e805-444f-b718-cd4e531105c5
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 24 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e0c2e0a-e805-444f-b718-cd4e531105c5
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-1e0c2e0a-e805-444f-b718-cd4e531105c5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-87ae607b-6c1e-4871-817e-fcd4318f2ffc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87ae607b-6c1e-4871-817e-fcd4318f2ffc
Content-Type: application/json

--- request body ---
{"handle":"qa-20b6dd3b0eb2","password":"****"}

--- response: 200 in 36 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-87ae607b-6c1e-4871-817e-fcd4318f2ffc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_508b9aab-1894-40a3-bb6d-1c82e0ad7547"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5118c304-112a-4f1e-a469-3fb31135ed75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5118c304-112a-4f1e-a469-3fb31135ed75
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5118c304-112a-4f1e-a469-3fb31135ed75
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
correlation: qa-c2ec4f46-5e05-48ac-a200-b0df4d44cc63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2ec4f46-5e05-48ac-a200-b0df4d44cc63
Content-Type: application/json

--- request body ---
{"handle":"qa-20b6dd3b0eb2","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c2ec4f46-5e05-48ac-a200-b0df4d44cc63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c2ec4f46-5e05-48ac-a200-b0df4d44cc63"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e129c4cc-c2d6-410d-b799-9d574e9a489e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e129c4cc-c2d6-410d-b799-9d574e9a489e
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e129c4cc-c2d6-410d-b799-9d574e9a489e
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
correlation: qa-19f66500-f5e1-4f0d-a307-1cbb3021d84e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19f66500-f5e1-4f0d-a307-1cbb3021d84e
Content-Type: application/json

--- request body ---
{"handle":"qa-ec87ef63e3bf","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-19f66500-f5e1-4f0d-a307-1cbb3021d84e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-19f66500-f5e1-4f0d-a307-1cbb3021d84e"}
```
