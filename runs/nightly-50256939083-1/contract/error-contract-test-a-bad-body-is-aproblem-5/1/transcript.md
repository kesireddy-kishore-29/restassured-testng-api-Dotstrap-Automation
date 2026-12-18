# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-3efe5e70-8acb-4bee-a448-7ba8d6d6e5d1` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-04ac9eaa-d926-46de-962a-1faa4cc7d307` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-5f65f903-9e45-41c8-8e47-b3636ba027f2` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-60eb4417-b2b6-4a1a-aa33-3a8931269d5d` |
| 5 | `POST /v1/accounts` | 422 | 15 | `qa-6f74024d-ae22-4335-8a37-c114e2ad5f3c` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-99a6b3a9-cced-4240-b553-10842c145259` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-a89ecb86-d6a3-4b7c-b8db-6e953d72345b` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-97db9ad2-4b46-4730-8ea4-d8109e11eca4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-3704e573-9ee3-4774-a6d1-351ef1458f4a` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-6424e388-171b-4254-af9b-4e6b92ab4f14` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3efe5e70-8acb-4bee-a448-7ba8d6d6e5d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3efe5e70-8acb-4bee-a448-7ba8d6d6e5d1
Content-Type: application/json

--- request body ---
{"handle":"qa-0dd86f7f47af","displayName":"QA 0dd86f7f47af","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-3efe5e70-8acb-4bee-a448-7ba8d6d6e5d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 9
Location: /v1/accounts/qa-0dd86f7f47af
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e246ff41-011b-4891-b31c-ff3a45835911","handle":"qa-0dd86f7f47af","displayName":"QA 0dd86f7f47af","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.650000937Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-04ac9eaa-d926-46de-962a-1faa4cc7d307

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04ac9eaa-d926-46de-962a-1faa4cc7d307
Content-Type: application/json

--- request body ---
{"handle":"qa-7c750482ff23","displayName":"QA 7c750482ff23","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-04ac9eaa-d926-46de-962a-1faa4cc7d307
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 9
Location: /v1/accounts/qa-7c750482ff23
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ba0d7677-649b-496a-a86a-727d42bcf275","handle":"qa-7c750482ff23","displayName":"QA 7c750482ff23","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.700970499Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5f65f903-9e45-41c8-8e47-b3636ba027f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f65f903-9e45-41c8-8e47-b3636ba027f2
Content-Type: application/json

--- request body ---
{"handle":"qa-0dd86f7f47af","password":"****"}

--- response: 200 in 20 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f65f903-9e45-41c8-8e47-b3636ba027f2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e246ff41-011b-4891-b31c-ff3a45835911"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-60eb4417-b2b6-4a1a-aa33-3a8931269d5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60eb4417-b2b6-4a1a-aa33-3a8931269d5d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7c750482ff23","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-60eb4417-b2b6-4a1a-aa33-3a8931269d5d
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
Location: /v1/conversations/cnv_0584ea48-f720-40c3-8bd2-91f3abd7fb92
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0584ea48-f720-40c3-8bd2-91f3abd7fb92","subject":"Error contract","status":"open","region":"eu","participants":["qa-0dd86f7f47af","qa-7c750482ff23"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:18.754214840Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-6f74024d-ae22-4335-8a37-c114e2ad5f3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f74024d-ae22-4335-8a37-c114e2ad5f3c
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6f74024d-ae22-4335-8a37-c114e2ad5f3c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 9
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-6f74024d-ae22-4335-8a37-c114e2ad5f3c","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-99a6b3a9-cced-4240-b553-10842c145259

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99a6b3a9-cced-4240-b553-10842c145259
Content-Type: application/json

--- request body ---
{"handle":"qa-7c750482ff23","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-99a6b3a9-cced-4240-b553-10842c145259
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba0d7677-649b-496a-a86a-727d42bcf275"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a89ecb86-d6a3-4b7c-b8db-6e953d72345b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a89ecb86-d6a3-4b7c-b8db-6e953d72345b
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a89ecb86-d6a3-4b7c-b8db-6e953d72345b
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
correlation: qa-97db9ad2-4b46-4730-8ea4-d8109e11eca4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97db9ad2-4b46-4730-8ea4-d8109e11eca4
Content-Type: application/json

--- request body ---
{"handle":"qa-7c750482ff23","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-97db9ad2-4b46-4730-8ea4-d8109e11eca4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-97db9ad2-4b46-4730-8ea4-d8109e11eca4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3704e573-9ee3-4774-a6d1-351ef1458f4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3704e573-9ee3-4774-a6d1-351ef1458f4a
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3704e573-9ee3-4774-a6d1-351ef1458f4a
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
correlation: qa-6424e388-171b-4254-af9b-4e6b92ab4f14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6424e388-171b-4254-af9b-4e6b92ab4f14
Content-Type: application/json

--- request body ---
{"handle":"qa-0dd86f7f47af","password":"****"}

--- response: 401 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6424e388-171b-4254-af9b-4e6b92ab4f14
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6424e388-171b-4254-af9b-4e6b92ab4f14"}
```
