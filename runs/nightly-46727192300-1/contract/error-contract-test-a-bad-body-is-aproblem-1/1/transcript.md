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
| 1 | `POST /v1/accounts` | 201 | 58 | `qa-b44b8b67-0ad1-49be-ad81-914bf78eaca7` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-18a2f9c0-96ba-44eb-ba01-887e681aa8f6` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-1568e573-0b8f-41f6-8839-4e844faeb39c` |
| 4 | `POST /v1/conversations` | 201 | 30 | `qa-1ee26b09-66c4-4a04-933b-0099e03452cb` |
| 5 | `POST /v1/auth/token` | 415 | 24 | `qa-7ffa332f-a713-446d-82be-be195f926127` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-3acb3264-16b4-4c24-86c2-52f163a6ed9a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-0743213f-f8dd-4d26-8170-84a8267c995a` |
| 8 | `POST /v1/auth/token` | 401 | 26 | `qa-1dc5328c-5a3a-4705-8a9d-3723b80182ce` |
| 9 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-58ede5c3-a6f8-49ea-bbd0-283a47026202` |
| 10 | `POST /v1/auth/token` | 401 | 64 | `qa-b2a26aa6-8df4-4a51-97d3-4aba3e5fef1a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b44b8b67-0ad1-49be-ad81-914bf78eaca7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b44b8b67-0ad1-49be-ad81-914bf78eaca7
Content-Type: application/json

--- request body ---
{"handle":"qa-035ac60c9129","displayName":"QA 035ac60c9129","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-b44b8b67-0ad1-49be-ad81-914bf78eaca7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Location: /v1/accounts/qa-035ac60c9129
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d57b08f0-0192-45e6-9923-9604b4041fd7","handle":"qa-035ac60c9129","displayName":"QA 035ac60c9129","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.018921436Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-18a2f9c0-96ba-44eb-ba01-887e681aa8f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18a2f9c0-96ba-44eb-ba01-887e681aa8f6
Content-Type: application/json

--- request body ---
{"handle":"qa-3ea3ce3c014a","displayName":"QA 3ea3ce3c014a","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-18a2f9c0-96ba-44eb-ba01-887e681aa8f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Location: /v1/accounts/qa-3ea3ce3c014a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9d4bf933-9839-4369-862d-14f1c170ad7c","handle":"qa-3ea3ce3c014a","displayName":"QA 3ea3ce3c014a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.071862326Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1568e573-0b8f-41f6-8839-4e844faeb39c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1568e573-0b8f-41f6-8839-4e844faeb39c
Content-Type: application/json

--- request body ---
{"handle":"qa-035ac60c9129","password":"****"}

--- response: 200 in 37 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-1568e573-0b8f-41f6-8839-4e844faeb39c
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d57b08f0-0192-45e6-9923-9604b4041fd7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1ee26b09-66c4-4a04-933b-0099e03452cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ee26b09-66c4-4a04-933b-0099e03452cb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3ea3ce3c014a","subject":"Error contract","message":"Hi"}

--- response: 201 in 30 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ee26b09-66c4-4a04-933b-0099e03452cb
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
Location: /v1/conversations/cnv_e64009f3-eff0-4b43-b4da-2a945834bdc1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e64009f3-eff0-4b43-b4da-2a945834bdc1","subject":"Error contract","status":"open","region":"eu","participants":["qa-035ac60c9129","qa-3ea3ce3c014a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:40.253349764Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-7ffa332f-a713-446d-82be-be195f926127

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ffa332f-a713-446d-82be-be195f926127
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ffa332f-a713-446d-82be-be195f926127
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 9
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-7ffa332f-a713-446d-82be-be195f926127"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3acb3264-16b4-4c24-86c2-52f163a6ed9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3acb3264-16b4-4c24-86c2-52f163a6ed9a
Content-Type: application/json

--- request body ---
{"handle":"qa-3ea3ce3c014a","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-3acb3264-16b4-4c24-86c2-52f163a6ed9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9d4bf933-9839-4369-862d-14f1c170ad7c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0743213f-f8dd-4d26-8170-84a8267c995a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0743213f-f8dd-4d26-8170-84a8267c995a
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0743213f-f8dd-4d26-8170-84a8267c995a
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
correlation: qa-1dc5328c-5a3a-4705-8a9d-3723b80182ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1dc5328c-5a3a-4705-8a9d-3723b80182ce
Content-Type: application/json

--- request body ---
{"handle":"qa-3ea3ce3c014a","password":"****"}

--- response: 401 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1dc5328c-5a3a-4705-8a9d-3723b80182ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1dc5328c-5a3a-4705-8a9d-3723b80182ce"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-58ede5c3-a6f8-49ea-bbd0-283a47026202

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58ede5c3-a6f8-49ea-bbd0-283a47026202
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-58ede5c3-a6f8-49ea-bbd0-283a47026202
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
correlation: qa-b2a26aa6-8df4-4a51-97d3-4aba3e5fef1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2a26aa6-8df4-4a51-97d3-4aba3e5fef1a
Content-Type: application/json

--- request body ---
{"handle":"qa-035ac60c9129","password":"****"}

--- response: 401 in 64 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2a26aa6-8df4-4a51-97d3-4aba3e5fef1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b2a26aa6-8df4-4a51-97d3-4aba3e5fef1a"}
```
