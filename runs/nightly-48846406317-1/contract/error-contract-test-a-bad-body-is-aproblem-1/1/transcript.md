# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-c9ea76db-3ea2-41e6-9216-9bd79d962e9b` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-34be4f72-6adc-4202-94d3-9c6c433364f5` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-b3652fe1-633f-4ded-87fc-85b74b9134ba` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-aae9163c-c8bb-4c74-88ac-34d838d04d1e` |
| 5 | `POST /v1/auth/token` | 415 | 28 | `qa-d26167ef-a36d-4d72-8876-a7245648ef36` |
| 6 | `POST /v1/auth/token` | 200 | 47 | `qa-de6b6425-c14c-4324-a8e0-03612c46b72e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-448053ff-48ff-4e16-a2c8-97072cf852c8` |
| 8 | `POST /v1/auth/token` | 401 | 38 | `qa-2889b16e-6f01-4717-90fe-3394cc6e8246` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-113f713e-125b-4b39-ad42-50b9daf322f4` |
| 10 | `POST /v1/auth/token` | 401 | 45 | `qa-85319193-66b1-4b83-9ce7-3af0b9f9f5b1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c9ea76db-3ea2-41e6-9216-9bd79d962e9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9ea76db-3ea2-41e6-9216-9bd79d962e9b
Content-Type: application/json

--- request body ---
{"handle":"qa-ff8b7071f7c0","displayName":"QA ff8b7071f7c0","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9ea76db-3ea2-41e6-9216-9bd79d962e9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Location: /v1/accounts/qa-ff8b7071f7c0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_570a1af4-4968-4a5e-b25e-9d9199ef72bb","handle":"qa-ff8b7071f7c0","displayName":"QA ff8b7071f7c0","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.746572506Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-34be4f72-6adc-4202-94d3-9c6c433364f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34be4f72-6adc-4202-94d3-9c6c433364f5
Content-Type: application/json

--- request body ---
{"handle":"qa-0158d3f2ce41","displayName":"QA 0158d3f2ce41","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-34be4f72-6adc-4202-94d3-9c6c433364f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 9
Location: /v1/accounts/qa-0158d3f2ce41
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bda51769-40f3-4aa3-9c6f-dc86783f5e9c","handle":"qa-0158d3f2ce41","displayName":"QA 0158d3f2ce41","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.799682001Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b3652fe1-633f-4ded-87fc-85b74b9134ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3652fe1-633f-4ded-87fc-85b74b9134ba
Content-Type: application/json

--- request body ---
{"handle":"qa-ff8b7071f7c0","password":"****"}

--- response: 200 in 45 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3652fe1-633f-4ded-87fc-85b74b9134ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_570a1af4-4968-4a5e-b25e-9d9199ef72bb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-aae9163c-c8bb-4c74-88ac-34d838d04d1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aae9163c-c8bb-4c74-88ac-34d838d04d1e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0158d3f2ce41","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-aae9163c-c8bb-4c74-88ac-34d838d04d1e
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
Location: /v1/conversations/cnv_0dc77480-499e-4955-b64e-42d2c8c985ac
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0dc77480-499e-4955-b64e-42d2c8c985ac","subject":"Error contract","status":"open","region":"eu","participants":["qa-ff8b7071f7c0","qa-0158d3f2ce41"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:15.897151949Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-d26167ef-a36d-4d72-8876-a7245648ef36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d26167ef-a36d-4d72-8876-a7245648ef36
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d26167ef-a36d-4d72-8876-a7245648ef36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 9
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-d26167ef-a36d-4d72-8876-a7245648ef36"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-de6b6425-c14c-4324-a8e0-03612c46b72e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de6b6425-c14c-4324-a8e0-03612c46b72e
Content-Type: application/json

--- request body ---
{"handle":"qa-0158d3f2ce41","password":"****"}

--- response: 200 in 47 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-de6b6425-c14c-4324-a8e0-03612c46b72e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bda51769-40f3-4aa3-9c6f-dc86783f5e9c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-448053ff-48ff-4e16-a2c8-97072cf852c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-448053ff-48ff-4e16-a2c8-97072cf852c8
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-448053ff-48ff-4e16-a2c8-97072cf852c8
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
correlation: qa-2889b16e-6f01-4717-90fe-3394cc6e8246

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2889b16e-6f01-4717-90fe-3394cc6e8246
Content-Type: application/json

--- request body ---
{"handle":"qa-0158d3f2ce41","password":"****"}

--- response: 401 in 38 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2889b16e-6f01-4717-90fe-3394cc6e8246
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2889b16e-6f01-4717-90fe-3394cc6e8246"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-113f713e-125b-4b39-ad42-50b9daf322f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-113f713e-125b-4b39-ad42-50b9daf322f4
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-113f713e-125b-4b39-ad42-50b9daf322f4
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
correlation: qa-85319193-66b1-4b83-9ce7-3af0b9f9f5b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85319193-66b1-4b83-9ce7-3af0b9f9f5b1
Content-Type: application/json

--- request body ---
{"handle":"qa-ff8b7071f7c0","password":"****"}

--- response: 401 in 45 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-85319193-66b1-4b83-9ce7-3af0b9f9f5b1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-85319193-66b1-4b83-9ce7-3af0b9f9f5b1"}
```
