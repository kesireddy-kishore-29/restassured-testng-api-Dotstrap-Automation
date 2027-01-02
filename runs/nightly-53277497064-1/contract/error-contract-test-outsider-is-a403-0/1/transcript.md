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
| 1 | `POST /v1/accounts` | 201 | 416 | `qa-b57fbe06-111f-4d67-a34d-720b057e1e83` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-b2774d19-c39f-4827-95ee-2d790acf4fa3` |
| 3 | `POST /v1/accounts` | 201 | 26 | `qa-ecb24f9f-6499-40aa-a2fe-adb9288dffa8` |
| 4 | `POST /v1/auth/token` | 200 | 25 | `qa-599da960-91cc-46be-93fb-7be7bcd59ebf` |
| 5 | `POST /v1/conversations` | 201 | 74 | `qa-8adb977d-85e0-4b47-91bc-577481b3dfc4` |
| 6 | `POST /v1/auth/token` | 200 | 53 | `qa-50d663e0-189c-45d0-ae6b-3b9eed537d4f` |
| 7 | `GET /v1/conversations/{id}` | 403 | 7 | `qa-403d72f0-fbbf-4f20-9954-684fa793190b` |
| 8 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-15f3fc65-17f3-4257-80ea-73fcd38b4ea3` |
| 9 | `POST /v1/auth/token` | 401 | 16 | `qa-e492a76c-bfc2-4ca5-8a64-a0c9051cf792` |
| 10 | `POST /v1/auth/token` | 200 | 47 | `qa-267a8994-3746-4773-9c3a-1910a476e9fc` |
| 11 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-43a97d6c-cdc4-40a6-8530-3c09bf15afef` |
| 12 | `POST /v1/auth/token` | 401 | 9 | `qa-71b98d1c-1e9b-44c7-b6c1-122f4655420e` |
| 13 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-439b43ae-47ce-465f-b33d-8b04720d0130` |
| 14 | `POST /v1/auth/token` | 401 | 11 | `qa-1c5d886c-37c2-4be7-bc1b-6d2e552a5ea7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b57fbe06-111f-4d67-a34d-720b057e1e83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b57fbe06-111f-4d67-a34d-720b057e1e83
Content-Type: application/json

--- request body ---
{"handle":"qa-e04931d52b1e","displayName":"QA e04931d52b1e","password":"****","region":"eu"}

--- response: 201 in 416 ms ---
Date: Sat, 02 Jan 2027 09:19:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-b57fbe06-111f-4d67-a34d-720b057e1e83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Location: /v1/accounts/qa-e04931d52b1e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6c003cea-d89e-40dd-88b1-81817ee11805","handle":"qa-e04931d52b1e","displayName":"QA e04931d52b1e","region":"eu","role":"user","createdAt":"2027-01-02T09:19:58.787859596Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b2774d19-c39f-4827-95ee-2d790acf4fa3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2774d19-c39f-4827-95ee-2d790acf4fa3
Content-Type: application/json

--- request body ---
{"handle":"qa-a378ae16b0e2","displayName":"QA a378ae16b0e2","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2774d19-c39f-4827-95ee-2d790acf4fa3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-a378ae16b0e2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4af7a997-e438-492b-a8e9-a63cc150fe8f","handle":"qa-a378ae16b0e2","displayName":"QA a378ae16b0e2","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.156837645Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-ecb24f9f-6499-40aa-a2fe-adb9288dffa8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecb24f9f-6499-40aa-a2fe-adb9288dffa8
Content-Type: application/json

--- request body ---
{"handle":"qa-9994fca8a541","displayName":"QA 9994fca8a541","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecb24f9f-6499-40aa-a2fe-adb9288dffa8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Location: /v1/accounts/qa-9994fca8a541
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eca5d0b9-3eb8-4538-9731-89758b321f32","handle":"qa-9994fca8a541","displayName":"QA 9994fca8a541","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.220220574Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-599da960-91cc-46be-93fb-7be7bcd59ebf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-599da960-91cc-46be-93fb-7be7bcd59ebf
Content-Type: application/json

--- request body ---
{"handle":"qa-e04931d52b1e","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-599da960-91cc-46be-93fb-7be7bcd59ebf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6c003cea-d89e-40dd-88b1-81817ee11805"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-8adb977d-85e0-4b47-91bc-577481b3dfc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8adb977d-85e0-4b47-91bc-577481b3dfc4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a378ae16b0e2","subject":"Error contract","message":"Hi"}

--- response: 201 in 74 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-8adb977d-85e0-4b47-91bc-577481b3dfc4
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
Location: /v1/conversations/cnv_25d29326-d17c-4666-8f82-07ae7ddc097e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_25d29326-d17c-4666-8f82-07ae7ddc097e","subject":"Error contract","status":"open","region":"eu","participants":["qa-e04931d52b1e","qa-a378ae16b0e2"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:59.336946537Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-50d663e0-189c-45d0-ae6b-3b9eed537d4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50d663e0-189c-45d0-ae6b-3b9eed537d4f
Content-Type: application/json

--- request body ---
{"handle":"qa-9994fca8a541","password":"****"}

--- response: 200 in 53 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-50d663e0-189c-45d0-ae6b-3b9eed537d4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eca5d0b9-3eb8-4538-9731-89758b321f32"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_25d29326-d17c-4666-8f82-07ae7ddc097e
correlation: qa-403d72f0-fbbf-4f20-9954-684fa793190b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-403d72f0-fbbf-4f20-9954-684fa793190b
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-403d72f0-fbbf-4f20-9954-684fa793190b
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_25d29326-d17c-4666-8f82-07ae7ddc097e","correlationId":"qa-403d72f0-fbbf-4f20-9954-684fa793190b"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-15f3fc65-17f3-4257-80ea-73fcd38b4ea3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15f3fc65-17f3-4257-80ea-73fcd38b4ea3
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-15f3fc65-17f3-4257-80ea-73fcd38b4ea3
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
correlation: qa-e492a76c-bfc2-4ca5-8a64-a0c9051cf792

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e492a76c-bfc2-4ca5-8a64-a0c9051cf792
Content-Type: application/json

--- request body ---
{"handle":"qa-9994fca8a541","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e492a76c-bfc2-4ca5-8a64-a0c9051cf792
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e492a76c-bfc2-4ca5-8a64-a0c9051cf792"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-267a8994-3746-4773-9c3a-1910a476e9fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-267a8994-3746-4773-9c3a-1910a476e9fc
Content-Type: application/json

--- request body ---
{"handle":"qa-a378ae16b0e2","password":"****"}

--- response: 200 in 47 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-267a8994-3746-4773-9c3a-1910a476e9fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4af7a997-e438-492b-a8e9-a63cc150fe8f"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-43a97d6c-cdc4-40a6-8530-3c09bf15afef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43a97d6c-cdc4-40a6-8530-3c09bf15afef
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-43a97d6c-cdc4-40a6-8530-3c09bf15afef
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
correlation: qa-71b98d1c-1e9b-44c7-b6c1-122f4655420e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71b98d1c-1e9b-44c7-b6c1-122f4655420e
Content-Type: application/json

--- request body ---
{"handle":"qa-a378ae16b0e2","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-71b98d1c-1e9b-44c7-b6c1-122f4655420e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-71b98d1c-1e9b-44c7-b6c1-122f4655420e"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-439b43ae-47ce-465f-b33d-8b04720d0130

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-439b43ae-47ce-465f-b33d-8b04720d0130
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-439b43ae-47ce-465f-b33d-8b04720d0130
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
correlation: qa-1c5d886c-37c2-4be7-bc1b-6d2e552a5ea7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c5d886c-37c2-4be7-bc1b-6d2e552a5ea7
Content-Type: application/json

--- request body ---
{"handle":"qa-e04931d52b1e","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c5d886c-37c2-4be7-bc1b-6d2e552a5ea7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1c5d886c-37c2-4be7-bc1b-6d2e552a5ea7"}
```
