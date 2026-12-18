# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[0]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-210dafe2-7081-46bc-8bce-3de1165c746a` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-1cb03916-b70b-4216-b6a2-f18b81288b94` |
| 3 | `POST /v1/accounts` | 201 | 18 | `qa-13c62879-01e4-42be-91dc-453a00268459` |
| 4 | `POST /v1/auth/token` | 200 | 8 | `qa-3bb04cc2-ad9c-467e-b0a8-967fc502beb2` |
| 5 | `POST /v1/conversations` | 201 | 9 | `qa-e35d471a-2f6e-4cec-9baa-e339b0c3f229` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-c6be9d86-5728-4fc6-93af-7a0b381f21f8` |
| 7 | `GET /v1/conversations/{id}` | 403 | 4 | `qa-7e7ece33-4186-461a-94f9-51b629314b04` |
| 8 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-8b59ed3e-1b5c-4b04-aecb-bd8933da0a67` |
| 9 | `POST /v1/auth/token` | 401 | 12 | `qa-b01f02ff-8b46-48ee-9da3-11310f621f9b` |
| 10 | `POST /v1/auth/token` | 200 | 34 | `qa-a7f474c4-0d57-4de9-bc52-42cc9556dc2e` |
| 11 | `DELETE /v1/accounts/me` | 204 | 45 | `qa-ff1e07f0-cec2-400a-9190-63db17f93d5e` |
| 12 | `POST /v1/auth/token` | 401 | 32 | `qa-f981c5a4-cf00-4b8f-bd73-6a8664747f25` |
| 13 | `DELETE /v1/accounts/me` | 204 | 38 | `qa-b8c9ff93-134e-41cc-95ae-2440b9c4f9f6` |
| 14 | `POST /v1/auth/token` | 401 | 23 | `qa-80448043-d45f-4c04-8bdd-5588dbb341bd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-210dafe2-7081-46bc-8bce-3de1165c746a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-210dafe2-7081-46bc-8bce-3de1165c746a
Content-Type: application/json

--- request body ---
{"handle":"qa-69b300ffc2c6","displayName":"QA 69b300ffc2c6","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-210dafe2-7081-46bc-8bce-3de1165c746a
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
Location: /v1/accounts/qa-69b300ffc2c6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_70791461-308c-4d84-a384-e3d18fa2ae2c","handle":"qa-69b300ffc2c6","displayName":"QA 69b300ffc2c6","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.699012264Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1cb03916-b70b-4216-b6a2-f18b81288b94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cb03916-b70b-4216-b6a2-f18b81288b94
Content-Type: application/json

--- request body ---
{"handle":"qa-e9bfa49ad599","displayName":"QA e9bfa49ad599","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-1cb03916-b70b-4216-b6a2-f18b81288b94
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Location: /v1/accounts/qa-e9bfa49ad599
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cd7847f0-b1f4-4f99-b555-ee658c73b124","handle":"qa-e9bfa49ad599","displayName":"QA e9bfa49ad599","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.743698969Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-13c62879-01e4-42be-91dc-453a00268459

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13c62879-01e4-42be-91dc-453a00268459
Content-Type: application/json

--- request body ---
{"handle":"qa-83b68fd39406","displayName":"QA 83b68fd39406","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-13c62879-01e4-42be-91dc-453a00268459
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
Location: /v1/accounts/qa-83b68fd39406
X-Served-Region: eu
Content-Length: 181

{"id":"acc_01593d0c-b2aa-4f61-ae61-6d0f9a9ca65f","handle":"qa-83b68fd39406","displayName":"QA 83b68fd39406","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.775460739Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-3bb04cc2-ad9c-467e-b0a8-967fc502beb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bb04cc2-ad9c-467e-b0a8-967fc502beb2
Content-Type: application/json

--- request body ---
{"handle":"qa-69b300ffc2c6","password":"****"}

--- response: 200 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bb04cc2-ad9c-467e-b0a8-967fc502beb2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_70791461-308c-4d84-a384-e3d18fa2ae2c"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-e35d471a-2f6e-4cec-9baa-e339b0c3f229

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e35d471a-2f6e-4cec-9baa-e339b0c3f229
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e9bfa49ad599","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e35d471a-2f6e-4cec-9baa-e339b0c3f229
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
Location: /v1/conversations/cnv_d5260e50-86ff-4adc-8925-d89bb7581d73
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d5260e50-86ff-4adc-8925-d89bb7581d73","subject":"Error contract","status":"open","region":"eu","participants":["qa-69b300ffc2c6","qa-e9bfa49ad599"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.820324349Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c6be9d86-5728-4fc6-93af-7a0b381f21f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6be9d86-5728-4fc6-93af-7a0b381f21f8
Content-Type: application/json

--- request body ---
{"handle":"qa-83b68fd39406","password":"****"}

--- response: 200 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6be9d86-5728-4fc6-93af-7a0b381f21f8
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_01593d0c-b2aa-4f61-ae61-6d0f9a9ca65f"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_d5260e50-86ff-4adc-8925-d89bb7581d73
correlation: qa-7e7ece33-4186-461a-94f9-51b629314b04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e7ece33-4186-461a-94f9-51b629314b04
Content-Type: application/json

--- response: 403 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7e7ece33-4186-461a-94f9-51b629314b04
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_d5260e50-86ff-4adc-8925-d89bb7581d73","correlationId":"qa-7e7ece33-4186-461a-94f9-51b629314b04"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8b59ed3e-1b5c-4b04-aecb-bd8933da0a67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b59ed3e-1b5c-4b04-aecb-bd8933da0a67
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8b59ed3e-1b5c-4b04-aecb-bd8933da0a67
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-b01f02ff-8b46-48ee-9da3-11310f621f9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b01f02ff-8b46-48ee-9da3-11310f621f9b
Content-Type: application/json

--- request body ---
{"handle":"qa-83b68fd39406","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b01f02ff-8b46-48ee-9da3-11310f621f9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b01f02ff-8b46-48ee-9da3-11310f621f9b"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-a7f474c4-0d57-4de9-bc52-42cc9556dc2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7f474c4-0d57-4de9-bc52-42cc9556dc2e
Content-Type: application/json

--- request body ---
{"handle":"qa-e9bfa49ad599","password":"****"}

--- response: 200 in 34 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7f474c4-0d57-4de9-bc52-42cc9556dc2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cd7847f0-b1f4-4f99-b555-ee658c73b124"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ff1e07f0-cec2-400a-9190-63db17f93d5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff1e07f0-cec2-400a-9190-63db17f93d5e
Content-Type: application/json

--- response: 204 in 45 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ff1e07f0-cec2-400a-9190-63db17f93d5e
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-f981c5a4-cf00-4b8f-bd73-6a8664747f25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f981c5a4-cf00-4b8f-bd73-6a8664747f25
Content-Type: application/json

--- request body ---
{"handle":"qa-e9bfa49ad599","password":"****"}

--- response: 401 in 32 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f981c5a4-cf00-4b8f-bd73-6a8664747f25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f981c5a4-cf00-4b8f-bd73-6a8664747f25"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b8c9ff93-134e-41cc-95ae-2440b9c4f9f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8c9ff93-134e-41cc-95ae-2440b9c4f9f6
Content-Type: application/json

--- response: 204 in 38 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b8c9ff93-134e-41cc-95ae-2440b9c4f9f6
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-80448043-d45f-4c04-8bdd-5588dbb341bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80448043-d45f-4c04-8bdd-5588dbb341bd
Content-Type: application/json

--- request body ---
{"handle":"qa-69b300ffc2c6","password":"****"}

--- response: 401 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80448043-d45f-4c04-8bdd-5588dbb341bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80448043-d45f-4c04-8bdd-5588dbb341bd"}
```
