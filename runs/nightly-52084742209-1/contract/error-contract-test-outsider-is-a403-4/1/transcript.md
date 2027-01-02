# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[4]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-f46e972d-1369-4e72-80d5-5541ee0d14f8` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-f8ce141a-6303-44cc-b5b7-b0bc3fccdf5f` |
| 3 | `POST /v1/accounts` | 201 | 39 | `qa-bfcd032c-85a8-413e-851a-f77f06577dd4` |
| 4 | `POST /v1/auth/token` | 200 | 24 | `qa-9f0d1b65-41f9-46f1-a40f-b0a29f05ec18` |
| 5 | `POST /v1/conversations` | 201 | 9 | `qa-d3e96d17-0119-4dd4-afe6-e2719f11182d` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-f4e90130-9e43-4b45-8335-36eabc1fd277` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 14 | `qa-70092863-5e45-4ad4-b9da-a72de2216ed3` |
| 8 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-856097fc-3001-4fd0-b861-a63d765f7b2f` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-e2b558b3-4ef0-4dec-b8ff-e84aa992dea1` |
| 10 | `POST /v1/auth/token` | 200 | 30 | `qa-4223446c-6087-4f4f-93ba-7c27b433705e` |
| 11 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-c43d0c16-7274-4062-ac05-e22fdc910661` |
| 12 | `POST /v1/auth/token` | 401 | 14 | `qa-01c1b55b-e050-490a-86eb-7e5d818c96a2` |
| 13 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-f3e760d5-ab16-4b8c-a186-0bbf326e4325` |
| 14 | `POST /v1/auth/token` | 401 | 14 | `qa-71f503f8-73a1-4245-8312-fdb9b7e085ed` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f46e972d-1369-4e72-80d5-5541ee0d14f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f46e972d-1369-4e72-80d5-5541ee0d14f8
Content-Type: application/json

--- request body ---
{"handle":"qa-629b3272c7d0","displayName":"QA 629b3272c7d0","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-f46e972d-1369-4e72-80d5-5541ee0d14f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 9
Location: /v1/accounts/qa-629b3272c7d0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_37162326-778f-4552-b418-6c5403e7c64a","handle":"qa-629b3272c7d0","displayName":"QA 629b3272c7d0","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.544754528Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f8ce141a-6303-44cc-b5b7-b0bc3fccdf5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8ce141a-6303-44cc-b5b7-b0bc3fccdf5f
Content-Type: application/json

--- request body ---
{"handle":"qa-9ff6bf3e3e8e","displayName":"QA 9ff6bf3e3e8e","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8ce141a-6303-44cc-b5b7-b0bc3fccdf5f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 9
Location: /v1/accounts/qa-9ff6bf3e3e8e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2bd91a5e-6f81-4c92-b081-594fdde98294","handle":"qa-9ff6bf3e3e8e","displayName":"QA 9ff6bf3e3e8e","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.603816231Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-bfcd032c-85a8-413e-851a-f77f06577dd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfcd032c-85a8-413e-851a-f77f06577dd4
Content-Type: application/json

--- request body ---
{"handle":"qa-e0d6c6d781a3","displayName":"QA e0d6c6d781a3","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-bfcd032c-85a8-413e-851a-f77f06577dd4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 9
Location: /v1/accounts/qa-e0d6c6d781a3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1e4ab099-c9ba-46f7-9915-54ab15fcf804","handle":"qa-e0d6c6d781a3","displayName":"QA e0d6c6d781a3","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.654008444Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-9f0d1b65-41f9-46f1-a40f-b0a29f05ec18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f0d1b65-41f9-46f1-a40f-b0a29f05ec18
Content-Type: application/json

--- request body ---
{"handle":"qa-629b3272c7d0","password":"****"}

--- response: 200 in 24 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f0d1b65-41f9-46f1-a40f-b0a29f05ec18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_37162326-778f-4552-b418-6c5403e7c64a"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-d3e96d17-0119-4dd4-afe6-e2719f11182d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3e96d17-0119-4dd4-afe6-e2719f11182d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9ff6bf3e3e8e","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3e96d17-0119-4dd4-afe6-e2719f11182d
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
Location: /v1/conversations/cnv_ca9ab57f-00d9-446c-9167-b73667eb4b61
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ca9ab57f-00d9-446c-9167-b73667eb4b61","subject":"Error contract","status":"open","region":"eu","participants":["qa-629b3272c7d0","qa-9ff6bf3e3e8e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:59.711421433Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f4e90130-9e43-4b45-8335-36eabc1fd277

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4e90130-9e43-4b45-8335-36eabc1fd277
Content-Type: application/json

--- request body ---
{"handle":"qa-e0d6c6d781a3","password":"****"}

--- response: 200 in 23 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4e90130-9e43-4b45-8335-36eabc1fd277
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1e4ab099-c9ba-46f7-9915-54ab15fcf804"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_ca9ab57f-00d9-446c-9167-b73667eb4b61/close
correlation: qa-70092863-5e45-4ad4-b9da-a72de2216ed3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70092863-5e45-4ad4-b9da-a72de2216ed3
Content-Type: application/json

--- response: 403 in 14 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-70092863-5e45-4ad4-b9da-a72de2216ed3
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
Content-Length: 291

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ca9ab57f-00d9-446c-9167-b73667eb4b61/close","correlationId":"qa-70092863-5e45-4ad4-b9da-a72de2216ed3"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-856097fc-3001-4fd0-b861-a63d765f7b2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-856097fc-3001-4fd0-b861-a63d765f7b2f
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-856097fc-3001-4fd0-b861-a63d765f7b2f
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
correlation: qa-e2b558b3-4ef0-4dec-b8ff-e84aa992dea1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2b558b3-4ef0-4dec-b8ff-e84aa992dea1
Content-Type: application/json

--- request body ---
{"handle":"qa-e0d6c6d781a3","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e2b558b3-4ef0-4dec-b8ff-e84aa992dea1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e2b558b3-4ef0-4dec-b8ff-e84aa992dea1"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-4223446c-6087-4f4f-93ba-7c27b433705e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4223446c-6087-4f4f-93ba-7c27b433705e
Content-Type: application/json

--- request body ---
{"handle":"qa-9ff6bf3e3e8e","password":"****"}

--- response: 200 in 30 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-4223446c-6087-4f4f-93ba-7c27b433705e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2bd91a5e-6f81-4c92-b081-594fdde98294"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c43d0c16-7274-4062-ac05-e22fdc910661

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c43d0c16-7274-4062-ac05-e22fdc910661
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c43d0c16-7274-4062-ac05-e22fdc910661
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
correlation: qa-01c1b55b-e050-490a-86eb-7e5d818c96a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01c1b55b-e050-490a-86eb-7e5d818c96a2
Content-Type: application/json

--- request body ---
{"handle":"qa-9ff6bf3e3e8e","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-01c1b55b-e050-490a-86eb-7e5d818c96a2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-01c1b55b-e050-490a-86eb-7e5d818c96a2"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f3e760d5-ab16-4b8c-a186-0bbf326e4325

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3e760d5-ab16-4b8c-a186-0bbf326e4325
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f3e760d5-ab16-4b8c-a186-0bbf326e4325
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-71f503f8-73a1-4245-8312-fdb9b7e085ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71f503f8-73a1-4245-8312-fdb9b7e085ed
Content-Type: application/json

--- request body ---
{"handle":"qa-629b3272c7d0","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-71f503f8-73a1-4245-8312-fdb9b7e085ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-71f503f8-73a1-4245-8312-fdb9b7e085ed"}
```
