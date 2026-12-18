# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-daee0b63-b911-402c-a2bf-692350eb7df2` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-9f497ab5-61be-40b0-966e-5155adc0390e` |
| 3 | `POST /v1/auth/token` | 200 | 11 | `qa-e51cca9f-2b20-4ed7-8254-0c7929451ef1` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-7e16c0ba-7d78-453f-aba8-ae1e3d0cab06` |
| 5 | `POST /v1/credits/purchases` | 415 | 5 | `qa-b5ce88f9-e7da-4968-8e94-27711c9c5b3d` |
| 6 | `POST /v1/auth/token` | 200 | 5 | `qa-0214bc43-d0a7-4f4d-8b01-49bd36e48ca2` |
| 7 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-cf173d5a-b0df-4fee-8f52-0f4445636dd0` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-dc80fe00-e8de-4404-b91a-7283ca6e8434` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-6973b0e8-c535-4cab-b166-bc980d035207` |
| 10 | `POST /v1/auth/token` | 401 | 4 | `qa-f8fc18d6-c82b-4af4-b2f9-4b7cf22f5200` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-daee0b63-b911-402c-a2bf-692350eb7df2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-daee0b63-b911-402c-a2bf-692350eb7df2
Content-Type: application/json

--- request body ---
{"handle":"qa-326fb30b59ca","displayName":"QA 326fb30b59ca","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-daee0b63-b911-402c-a2bf-692350eb7df2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 7
Location: /v1/accounts/qa-326fb30b59ca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c1e59a4f-7c68-4eab-9752-df05c3eb87eb","handle":"qa-326fb30b59ca","displayName":"QA 326fb30b59ca","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.155592406Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9f497ab5-61be-40b0-966e-5155adc0390e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f497ab5-61be-40b0-966e-5155adc0390e
Content-Type: application/json

--- request body ---
{"handle":"qa-5a8dab4a754b","displayName":"QA 5a8dab4a754b","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f497ab5-61be-40b0-966e-5155adc0390e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 7
Location: /v1/accounts/qa-5a8dab4a754b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a04942f7-1f52-48e2-8e49-55729d99ba6a","handle":"qa-5a8dab4a754b","displayName":"QA 5a8dab4a754b","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.181438032Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e51cca9f-2b20-4ed7-8254-0c7929451ef1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e51cca9f-2b20-4ed7-8254-0c7929451ef1
Content-Type: application/json

--- request body ---
{"handle":"qa-326fb30b59ca","password":"****"}

--- response: 200 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-e51cca9f-2b20-4ed7-8254-0c7929451ef1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c1e59a4f-7c68-4eab-9752-df05c3eb87eb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7e16c0ba-7d78-453f-aba8-ae1e3d0cab06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e16c0ba-7d78-453f-aba8-ae1e3d0cab06
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5a8dab4a754b","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e16c0ba-7d78-453f-aba8-ae1e3d0cab06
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
Location: /v1/conversations/cnv_4f9763a1-3771-4c95-99a1-d76603550d27
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4f9763a1-3771-4c95-99a1-d76603550d27","subject":"Error contract","status":"open","region":"eu","participants":["qa-326fb30b59ca","qa-5a8dab4a754b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:11.212850554Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b5ce88f9-e7da-4968-8e94-27711c9c5b3d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c324a06df673408381868321272decbf
X-Correlation-Id: qa-b5ce88f9-e7da-4968-8e94-27711c9c5b3d
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5ce88f9-e7da-4968-8e94-27711c9c5b3d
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-b5ce88f9-e7da-4968-8e94-27711c9c5b3d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0214bc43-d0a7-4f4d-8b01-49bd36e48ca2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0214bc43-d0a7-4f4d-8b01-49bd36e48ca2
Content-Type: application/json

--- request body ---
{"handle":"qa-5a8dab4a754b","password":"****"}

--- response: 200 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-0214bc43-d0a7-4f4d-8b01-49bd36e48ca2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a04942f7-1f52-48e2-8e49-55729d99ba6a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cf173d5a-b0df-4fee-8f52-0f4445636dd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf173d5a-b0df-4fee-8f52-0f4445636dd0
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cf173d5a-b0df-4fee-8f52-0f4445636dd0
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
correlation: qa-dc80fe00-e8de-4404-b91a-7283ca6e8434

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc80fe00-e8de-4404-b91a-7283ca6e8434
Content-Type: application/json

--- request body ---
{"handle":"qa-5a8dab4a754b","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc80fe00-e8de-4404-b91a-7283ca6e8434
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dc80fe00-e8de-4404-b91a-7283ca6e8434"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6973b0e8-c535-4cab-b166-bc980d035207

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6973b0e8-c535-4cab-b166-bc980d035207
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6973b0e8-c535-4cab-b166-bc980d035207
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
correlation: qa-f8fc18d6-c82b-4af4-b2f9-4b7cf22f5200

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8fc18d6-c82b-4af4-b2f9-4b7cf22f5200
Content-Type: application/json

--- request body ---
{"handle":"qa-326fb30b59ca","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f8fc18d6-c82b-4af4-b2f9-4b7cf22f5200
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f8fc18d6-c82b-4af4-b2f9-4b7cf22f5200"}
```
