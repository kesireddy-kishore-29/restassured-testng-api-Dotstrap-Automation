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
| 1 | `POST /v1/accounts` | 201 | 426 | `qa-00e67607-bf4e-40e3-8110-abe8a04ed769` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-915dde0a-f98d-459a-b1aa-2f6c5561df8e` |
| 3 | `POST /v1/auth/token` | 200 | 52 | `qa-3fe2b11d-f836-4adc-a1be-c7ef799021dd` |
| 4 | `POST /v1/conversations` | 201 | 69 | `qa-848a3f04-841d-4a8d-a848-c39959206b0c` |
| 5 | `POST /v1/auth/token` | 400 | 37 | `qa-102d47fe-2942-42e4-8092-5ba937d97748` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-483b28ea-b5f9-4c46-b3cc-aacaa2388a0c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-677204a5-9ef0-4f49-8672-32d66ec92b2f` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-275d8a9b-a7da-4aff-a660-0ecb3d2ed4fb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-681eccde-4303-471c-b911-261ce95e8887` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-3c437646-e945-4231-8441-5ca7f3b95578` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-00e67607-bf4e-40e3-8110-abe8a04ed769

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00e67607-bf4e-40e3-8110-abe8a04ed769
Content-Type: application/json

--- request body ---
{"handle":"qa-905b83cea9c2","displayName":"QA 905b83cea9c2","password":"****","region":"eu"}

--- response: 201 in 426 ms ---
Date: Sat, 02 Jan 2027 09:19:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-00e67607-bf4e-40e3-8110-abe8a04ed769
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Location: /v1/accounts/qa-905b83cea9c2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_75368ef4-5d14-466a-aa24-07b77a1d15cc","handle":"qa-905b83cea9c2","displayName":"QA 905b83cea9c2","region":"eu","role":"user","createdAt":"2027-01-02T09:19:58.783306230Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-915dde0a-f98d-459a-b1aa-2f6c5561df8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-915dde0a-f98d-459a-b1aa-2f6c5561df8e
Content-Type: application/json

--- request body ---
{"handle":"qa-1b04459fe103","displayName":"QA 1b04459fe103","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-915dde0a-f98d-459a-b1aa-2f6c5561df8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Location: /v1/accounts/qa-1b04459fe103
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2e7e717f-eebe-458a-bf16-c9ff67f4ce73","handle":"qa-1b04459fe103","displayName":"QA 1b04459fe103","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.184217284Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3fe2b11d-f836-4adc-a1be-c7ef799021dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fe2b11d-f836-4adc-a1be-c7ef799021dd
Content-Type: application/json

--- request body ---
{"handle":"qa-905b83cea9c2","password":"****"}

--- response: 200 in 52 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fe2b11d-f836-4adc-a1be-c7ef799021dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_75368ef4-5d14-466a-aa24-07b77a1d15cc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-848a3f04-841d-4a8d-a848-c39959206b0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-848a3f04-841d-4a8d-a848-c39959206b0c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1b04459fe103","subject":"Error contract","message":"Hi"}

--- response: 201 in 69 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-848a3f04-841d-4a8d-a848-c39959206b0c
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
Location: /v1/conversations/cnv_bbdd43eb-284c-4fb1-ae37-75d65339da49
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bbdd43eb-284c-4fb1-ae37-75d65339da49","subject":"Error contract","status":"open","region":"eu","participants":["qa-905b83cea9c2","qa-1b04459fe103"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:59.333857910Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-102d47fe-2942-42e4-8092-5ba937d97748

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-102d47fe-2942-42e4-8092-5ba937d97748
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 37 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-102d47fe-2942-42e4-8092-5ba937d97748
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 10
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-102d47fe-2942-42e4-8092-5ba937d97748"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-483b28ea-b5f9-4c46-b3cc-aacaa2388a0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-483b28ea-b5f9-4c46-b3cc-aacaa2388a0c
Content-Type: application/json

--- request body ---
{"handle":"qa-1b04459fe103","password":"****"}

--- response: 200 in 36 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-483b28ea-b5f9-4c46-b3cc-aacaa2388a0c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2e7e717f-eebe-458a-bf16-c9ff67f4ce73"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-677204a5-9ef0-4f49-8672-32d66ec92b2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-677204a5-9ef0-4f49-8672-32d66ec92b2f
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-677204a5-9ef0-4f49-8672-32d66ec92b2f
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
correlation: qa-275d8a9b-a7da-4aff-a660-0ecb3d2ed4fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-275d8a9b-a7da-4aff-a660-0ecb3d2ed4fb
Content-Type: application/json

--- request body ---
{"handle":"qa-1b04459fe103","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-275d8a9b-a7da-4aff-a660-0ecb3d2ed4fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-275d8a9b-a7da-4aff-a660-0ecb3d2ed4fb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-681eccde-4303-471c-b911-261ce95e8887

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-681eccde-4303-471c-b911-261ce95e8887
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-681eccde-4303-471c-b911-261ce95e8887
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
correlation: qa-3c437646-e945-4231-8441-5ca7f3b95578

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c437646-e945-4231-8441-5ca7f3b95578
Content-Type: application/json

--- request body ---
{"handle":"qa-905b83cea9c2","password":"****"}

--- response: 401 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c437646-e945-4231-8441-5ca7f3b95578
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3c437646-e945-4231-8441-5ca7f3b95578"}
```
