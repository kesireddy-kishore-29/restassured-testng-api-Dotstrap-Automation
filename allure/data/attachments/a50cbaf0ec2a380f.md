# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 475 | `qa-964c4adc-0e83-44dc-8aa6-ce4c70ff47d9` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-d7c9b671-80b6-46b4-8aa3-9ac6500b2425` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-df075e3d-f591-46d8-a1f8-482fb9777cb1` |
| 4 | `POST /v1/conversations` | 201 | 67 | `qa-4700b942-496d-4b35-8d3e-4ef8757b3591` |
| 5 | `POST /v1/accounts` | 400 | 49 | `qa-6892844c-db02-4cff-a1e3-b65a88eca441` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-fd3c3930-96a8-464f-9add-a913ec2f7342` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-e10c4cef-a287-4d59-a7ab-b4b640e41b96` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-0eeb582a-f6cd-4396-a70d-61260cefdcde` |
| 9 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-46dc2f22-f48b-4533-b015-9ac2b8d9387b` |
| 10 | `POST /v1/auth/token` | 401 | 34 | `qa-ed42c284-2738-4ed9-b229-f55a9c4e6fa6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-964c4adc-0e83-44dc-8aa6-ce4c70ff47d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-964c4adc-0e83-44dc-8aa6-ce4c70ff47d9
Content-Type: application/json

--- request body ---
{"handle":"qa-d3af3a51dee0","displayName":"QA d3af3a51dee0","password":"****","region":"eu"}

--- response: 201 in 475 ms ---
Date: Sat, 02 Jan 2027 09:19:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-964c4adc-0e83-44dc-8aa6-ce4c70ff47d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-d3af3a51dee0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1ca3782a-cb0d-45a5-817a-50d98cecc525","handle":"qa-d3af3a51dee0","displayName":"QA d3af3a51dee0","region":"eu","role":"user","createdAt":"2027-01-02T09:19:58.829564933Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d7c9b671-80b6-46b4-8aa3-9ac6500b2425

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7c9b671-80b6-46b4-8aa3-9ac6500b2425
Content-Type: application/json

--- request body ---
{"handle":"qa-858be9a6cea4","displayName":"QA 858be9a6cea4","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7c9b671-80b6-46b4-8aa3-9ac6500b2425
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Location: /v1/accounts/qa-858be9a6cea4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_081101a8-b973-41a4-be2f-51b047edc836","handle":"qa-858be9a6cea4","displayName":"QA 858be9a6cea4","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.172034810Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-df075e3d-f591-46d8-a1f8-482fb9777cb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df075e3d-f591-46d8-a1f8-482fb9777cb1
Content-Type: application/json

--- request body ---
{"handle":"qa-d3af3a51dee0","password":"****"}

--- response: 200 in 50 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-df075e3d-f591-46d8-a1f8-482fb9777cb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1ca3782a-cb0d-45a5-817a-50d98cecc525"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4700b942-496d-4b35-8d3e-4ef8757b3591

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4700b942-496d-4b35-8d3e-4ef8757b3591
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-858be9a6cea4","subject":"Error contract","message":"Hi"}

--- response: 201 in 67 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-4700b942-496d-4b35-8d3e-4ef8757b3591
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
Location: /v1/conversations/cnv_b71346ca-a690-4785-810c-cc89952b5fa5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b71346ca-a690-4785-810c-cc89952b5fa5","subject":"Error contract","status":"open","region":"eu","participants":["qa-d3af3a51dee0","qa-858be9a6cea4"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:59.335240545Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-6892844c-db02-4cff-a1e3-b65a88eca441

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6892844c-db02-4cff-a1e3-b65a88eca441
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 49 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6892844c-db02-4cff-a1e3-b65a88eca441
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 10
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-6892844c-db02-4cff-a1e3-b65a88eca441"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fd3c3930-96a8-464f-9add-a913ec2f7342

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd3c3930-96a8-464f-9add-a913ec2f7342
Content-Type: application/json

--- request body ---
{"handle":"qa-858be9a6cea4","password":"****"}

--- response: 200 in 37 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd3c3930-96a8-464f-9add-a913ec2f7342
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_081101a8-b973-41a4-be2f-51b047edc836"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e10c4cef-a287-4d59-a7ab-b4b640e41b96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e10c4cef-a287-4d59-a7ab-b4b640e41b96
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e10c4cef-a287-4d59-a7ab-b4b640e41b96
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
correlation: qa-0eeb582a-f6cd-4396-a70d-61260cefdcde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0eeb582a-f6cd-4396-a70d-61260cefdcde
Content-Type: application/json

--- request body ---
{"handle":"qa-858be9a6cea4","password":"****"}

--- response: 401 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0eeb582a-f6cd-4396-a70d-61260cefdcde
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0eeb582a-f6cd-4396-a70d-61260cefdcde"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-46dc2f22-f48b-4533-b015-9ac2b8d9387b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46dc2f22-f48b-4533-b015-9ac2b8d9387b
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-46dc2f22-f48b-4533-b015-9ac2b8d9387b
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
correlation: qa-ed42c284-2738-4ed9-b229-f55a9c4e6fa6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed42c284-2738-4ed9-b229-f55a9c4e6fa6
Content-Type: application/json

--- request body ---
{"handle":"qa-d3af3a51dee0","password":"****"}

--- response: 401 in 34 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed42c284-2738-4ed9-b229-f55a9c4e6fa6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ed42c284-2738-4ed9-b229-f55a9c4e6fa6"}
```
