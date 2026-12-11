# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-6071a402-6248-45fe-833d-7ff6979418a6` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-84879b47-6775-41a4-b9b6-bfc7fb5895c2` |
| 3 | `POST /v1/auth/token` | 200 | 51 | `qa-fab351be-160f-4d3a-8b44-e48fa6c4a127` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-8e31c858-e98e-4fe7-abbf-0896f447c806` |
| 5 | `POST /v1/auth/token` | 400 | 20 | `qa-928ed8d9-ebf1-4ad5-bf97-de89a75d8630` |
| 6 | `POST /v1/auth/token` | 200 | 63 | `qa-648b327c-f92d-45e1-9c6a-ccc9feaea536` |
| 7 | `DELETE /v1/accounts/me` | 204 | 53 | `qa-52983d09-68c3-4d81-b831-2b06984c1b58` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-b5626628-cb24-40bd-a073-4678a2266578` |
| 9 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-86788779-536f-49d8-a32f-8024ce8d6172` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-1a07a8b8-884e-462e-8361-bf65229ebcdb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6071a402-6248-45fe-833d-7ff6979418a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6071a402-6248-45fe-833d-7ff6979418a6
Content-Type: application/json

--- request body ---
{"handle":"qa-ff3c27e85e66","displayName":"QA ff3c27e85e66","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-6071a402-6248-45fe-833d-7ff6979418a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-ff3c27e85e66
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e724fb8b-20c6-41b7-b96a-12a483bd6857","handle":"qa-ff3c27e85e66","displayName":"QA ff3c27e85e66","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.334940706Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-84879b47-6775-41a4-b9b6-bfc7fb5895c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84879b47-6775-41a4-b9b6-bfc7fb5895c2
Content-Type: application/json

--- request body ---
{"handle":"qa-414200f2cf24","displayName":"QA 414200f2cf24","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-84879b47-6775-41a4-b9b6-bfc7fb5895c2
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
Location: /v1/accounts/qa-414200f2cf24
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c695698e-8b76-4fe1-9f95-d61468825e2e","handle":"qa-414200f2cf24","displayName":"QA 414200f2cf24","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.381592212Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fab351be-160f-4d3a-8b44-e48fa6c4a127

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fab351be-160f-4d3a-8b44-e48fa6c4a127
Content-Type: application/json

--- request body ---
{"handle":"qa-ff3c27e85e66","password":"****"}

--- response: 200 in 51 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-fab351be-160f-4d3a-8b44-e48fa6c4a127
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e724fb8b-20c6-41b7-b96a-12a483bd6857"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8e31c858-e98e-4fe7-abbf-0896f447c806

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e31c858-e98e-4fe7-abbf-0896f447c806
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-414200f2cf24","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e31c858-e98e-4fe7-abbf-0896f447c806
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
Location: /v1/conversations/cnv_36fa2265-c577-4b47-9cab-f127697a428e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_36fa2265-c577-4b47-9cab-f127697a428e","subject":"Error contract","status":"open","region":"eu","participants":["qa-ff3c27e85e66","qa-414200f2cf24"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:49.525169051Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-928ed8d9-ebf1-4ad5-bf97-de89a75d8630

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-928ed8d9-ebf1-4ad5-bf97-de89a75d8630
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-928ed8d9-ebf1-4ad5-bf97-de89a75d8630
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-928ed8d9-ebf1-4ad5-bf97-de89a75d8630"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-648b327c-f92d-45e1-9c6a-ccc9feaea536

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-648b327c-f92d-45e1-9c6a-ccc9feaea536
Content-Type: application/json

--- request body ---
{"handle":"qa-414200f2cf24","password":"****"}

--- response: 200 in 63 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-648b327c-f92d-45e1-9c6a-ccc9feaea536
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c695698e-8b76-4fe1-9f95-d61468825e2e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-52983d09-68c3-4d81-b831-2b06984c1b58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52983d09-68c3-4d81-b831-2b06984c1b58
Content-Type: application/json

--- response: 204 in 53 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-52983d09-68c3-4d81-b831-2b06984c1b58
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
correlation: qa-b5626628-cb24-40bd-a073-4678a2266578

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5626628-cb24-40bd-a073-4678a2266578
Content-Type: application/json

--- request body ---
{"handle":"qa-414200f2cf24","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5626628-cb24-40bd-a073-4678a2266578
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b5626628-cb24-40bd-a073-4678a2266578"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-86788779-536f-49d8-a32f-8024ce8d6172

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86788779-536f-49d8-a32f-8024ce8d6172
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-86788779-536f-49d8-a32f-8024ce8d6172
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
correlation: qa-1a07a8b8-884e-462e-8361-bf65229ebcdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a07a8b8-884e-462e-8361-bf65229ebcdb
Content-Type: application/json

--- request body ---
{"handle":"qa-ff3c27e85e66","password":"****"}

--- response: 401 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1a07a8b8-884e-462e-8361-bf65229ebcdb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1a07a8b8-884e-462e-8361-bf65229ebcdb"}
```
