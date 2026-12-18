# Transcript: Two people exchange messages; an outsider is kept out; closing stops the thread

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiActorConversationTest#twoPeopleConverseAndTheOwnerEndsIt` |
| Features | FEAT-CONV-01, FEAT-CONV-02, FEAT-CONV-03, FEAT-AUTHZ-01, FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 33 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-95b23f7f-fef7-47ef-846e-61a90a088ff8` |
| 2 | `POST /v1/accounts` | 201 | 7 | `qa-76a01290-5fdd-4656-9285-a243bdd7043a` |
| 3 | `POST /v1/accounts` | 201 | 20 | `qa-20fdc96d-7da9-4f25-b7c1-e8e40ef187a8` |
| 4 | `POST /v1/auth/token` | 200 | 18 | `qa-d53e96a2-67f9-4403-99d6-0dcb53e8aaa3` |
| 5 | `POST /v1/conversations` | 201 | 8 | `qa-c99e1c38-ea07-44b4-ae58-2d8492e695b9` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-467b8021-d25a-4a54-82c3-6f89f7103538` |
| 7 | `GET /v1/conversations` | 200 | 17 | `qa-c36a19f0-9f69-4d32-ab8c-6a3efa21978c` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 20 | `qa-d609997c-f1d1-44d7-8313-06ebc6650037` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 7 | `qa-d4bc923d-11e6-4a40-a2b0-932fba5e7272` |
| 10 | `GET /v1/conversations/{id}` | 200 | 5 | `qa-8f0bc304-d2d7-40ce-9d16-ef582ec56236` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-211013b5-97da-4c13-9476-5eeb90133cf9` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-55d03d70-aed3-4df2-a0d1-18268ec5a8e5` |
| 13 | `GET /v1/conversations/{id}` | 200 | 3 | `qa-5e51f9d5-b4a4-4817-9fe6-34533e1ef421` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 5 | `qa-5e4ac999-74a1-4b4e-904c-cfd3cfb0e6bb` |
| 15 | `GET /v1/credits/balance` | 200 | 3 | `qa-6e699f72-44f3-42f6-bf61-b523bfe1349c` |
| 16 | `GET /v1/credits/balance` | 200 | 4 | `qa-01009a4a-f890-465e-bcd9-0b6350a2a4fe` |
| 17 | `POST /v1/auth/token` | 200 | 7 | `qa-143f0ee9-5277-40b2-8cf9-6fb35377ad7b` |
| 18 | `GET /v1/conversations/{id}` | 403 | 4 | `qa-e3913a47-8c1e-45ca-96c7-594f42c542ef` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 8 | `qa-8647fb85-eeb1-409e-bddd-e7cc5dbc5cb6` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 4 | `qa-0fe35651-1941-4b87-a137-96735214350e` |
| 21 | `GET /v1/conversations` | 200 | 5 | `qa-82f537d4-a151-4d3c-bc77-e0b374005359` |
| 22 | `GET /v1/credits/balance` | 200 | 3 | `qa-8d0f7ced-65fe-41ea-b852-98df9f3998aa` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 3 | `qa-494a8dbb-454b-4dc2-bec7-acb9150dd50a` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 4 | `qa-89375c3e-eb08-41b7-aedb-4cd350590448` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 3 | `qa-6b621400-d1d6-4062-a065-25164ee559b2` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 5 | `qa-dc2601f6-5c36-443f-99c7-2dabdac6152c` |
| 27 | `GET /v1/credits/balance` | 200 | 3 | `qa-4b61e9d2-8f96-4e45-afe5-d897c1a86405` |
| 28 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-0edccd15-da46-4990-a482-28db54e49440` |
| 29 | `POST /v1/auth/token` | 401 | 6 | `qa-a0b6976b-ccbe-442a-94a6-17b30f12f1a4` |
| 30 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-4f8e30cd-4604-4577-9b04-9acb1c02fdc4` |
| 31 | `POST /v1/auth/token` | 401 | 3 | `qa-af13987e-e798-46df-aba4-7901eda3823d` |
| 32 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-b8b9f50f-f5ef-4111-9e24-f76647e74873` |
| 33 | `POST /v1/auth/token` | 401 | 3 | `qa-0c8dfe0a-78fa-4ac3-bfb7-abf142ac45f7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-95b23f7f-fef7-47ef-846e-61a90a088ff8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95b23f7f-fef7-47ef-846e-61a90a088ff8
Content-Type: application/json

--- request body ---
{"handle":"qa-a26ed0ac0a12","displayName":"QA a26ed0ac0a12","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-95b23f7f-fef7-47ef-846e-61a90a088ff8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Location: /v1/accounts/qa-a26ed0ac0a12
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6d6282fc-0484-4c01-bae0-be52740501c8","handle":"qa-a26ed0ac0a12","displayName":"QA a26ed0ac0a12","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.377478480Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-76a01290-5fdd-4656-9285-a243bdd7043a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76a01290-5fdd-4656-9285-a243bdd7043a
Content-Type: application/json

--- request body ---
{"handle":"qa-782cfea2d780","displayName":"QA 782cfea2d780","password":"****","region":"us"}

--- response: 201 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-76a01290-5fdd-4656-9285-a243bdd7043a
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
Location: /v1/accounts/qa-782cfea2d780
X-Served-Region: us
Content-Length: 181

{"id":"acc_f899ad4d-892f-4344-8fba-3873e36a246e","handle":"qa-782cfea2d780","displayName":"QA 782cfea2d780","region":"us","role":"user","createdAt":"2026-12-15T21:50:31.394013218Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-20fdc96d-7da9-4f25-b7c1-e8e40ef187a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20fdc96d-7da9-4f25-b7c1-e8e40ef187a8
Content-Type: application/json

--- request body ---
{"handle":"qa-195aad5d51ea","displayName":"QA 195aad5d51ea","password":"****","region":"in"}

--- response: 201 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-20fdc96d-7da9-4f25-b7c1-e8e40ef187a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Location: /v1/accounts/qa-195aad5d51ea
X-Served-Region: in
Content-Length: 181

{"id":"acc_15e92a31-55da-41af-8088-fe236724679a","handle":"qa-195aad5d51ea","displayName":"QA 195aad5d51ea","region":"in","role":"user","createdAt":"2026-12-15T21:50:31.408768994Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-d53e96a2-67f9-4403-99d6-0dcb53e8aaa3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d53e96a2-67f9-4403-99d6-0dcb53e8aaa3
Content-Type: application/json

--- request body ---
{"handle":"qa-a26ed0ac0a12","password":"****"}

--- response: 200 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d53e96a2-67f9-4403-99d6-0dcb53e8aaa3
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6d6282fc-0484-4c01-bae0-be52740501c8"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c99e1c38-ea07-44b4-ae58-2d8492e695b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c99e1c38-ea07-44b4-ae58-2d8492e695b9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-782cfea2d780","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-c99e1c38-ea07-44b4-ae58-2d8492e695b9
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
Location: /v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe
X-Data-Region: us
Content-Length: 238

{"id":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","subject":"Project kickoff","status":"open","region":"us","participants":["qa-a26ed0ac0a12","qa-782cfea2d780"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:31.497993521Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-467b8021-d25a-4a54-82c3-6f89f7103538

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-467b8021-d25a-4a54-82c3-6f89f7103538
Content-Type: application/json

--- request body ---
{"handle":"qa-782cfea2d780","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-467b8021-d25a-4a54-82c3-6f89f7103538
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f899ad4d-892f-4344-8fba-3873e36a246e"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-c36a19f0-9f69-4d32-ab8c-6a3efa21978c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c36a19f0-9f69-4d32-ab8c-6a3efa21978c
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-c36a19f0-9f69-4d32-ab8c-6a3efa21978c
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
X-Served-Region: us
Content-Length: 260

{"items":[{"id":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","subject":"Project kickoff","status":"open","region":"us","participants":["qa-a26ed0ac0a12","qa-782cfea2d780"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-15T21:50:31.497993521Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe/messages
correlation: qa-d609997c-f1d1-44d7-8313-06ebc6650037

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d609997c-f1d1-44d7-8313-06ebc6650037
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d609997c-f1d1-44d7-8313-06ebc6650037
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
X-Served-Region: us
Content-Length: 234

{"items":[{"id":"msg_d0b6a8a2-cecb-48a6-804a-17f1cf9b4bbd","conversationId":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","sender":"qa-a26ed0ac0a12","body":"Hi Ben, got a minute?","createdAt":"2026-12-15T21:50:31.498012959Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe/read
correlation: qa-d4bc923d-11e6-4a40-a2b0-932fba5e7272

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4bc923d-11e6-4a40-a2b0-932fba5e7272
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4bc923d-11e6-4a40-a2b0-932fba5e7272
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
X-Served-Region: us
Content-Length: 77

{"conversationId":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe
correlation: qa-8f0bc304-d2d7-40ce-9d16-ef582ec56236

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f0bc304-d2d7-40ce-9d16-ef582ec56236
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f0bc304-d2d7-40ce-9d16-ef582ec56236
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: us
X-Data-Region: us
Content-Length: 238

{"id":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","subject":"Project kickoff","status":"open","region":"us","participants":["qa-a26ed0ac0a12","qa-782cfea2d780"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:31.497993521Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe/messages
correlation: qa-211013b5-97da-4c13-9476-5eeb90133cf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-211013b5-97da-4c13-9476-5eeb90133cf9
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-211013b5-97da-4c13-9476-5eeb90133cf9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 206

{"id":"msg_967d4820-fe72-4dbc-99dd-a5c04fa8c50d","conversationId":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","sender":"qa-782cfea2d780","body":"Sure, now works","createdAt":"2026-12-15T21:50:31.665220135Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe/messages
correlation: qa-55d03d70-aed3-4df2-a0d1-18268ec5a8e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55d03d70-aed3-4df2-a0d1-18268ec5a8e5
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-55d03d70-aed3-4df2-a0d1-18268ec5a8e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 202

{"id":"msg_b9d18ada-27ad-4135-b1a6-d6da6d42f5e5","conversationId":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","sender":"qa-782cfea2d780","body":"Calling you","createdAt":"2026-12-15T21:50:31.684460194Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe
correlation: qa-5e51f9d5-b4a4-4817-9fe6-34533e1ef421

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e51f9d5-b4a4-4817-9fe6-34533e1ef421
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e51f9d5-b4a4-4817-9fe6-34533e1ef421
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
X-Data-Region: us
Content-Length: 238

{"id":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","subject":"Project kickoff","status":"open","region":"us","participants":["qa-a26ed0ac0a12","qa-782cfea2d780"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-15T21:50:31.497993521Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe/messages
correlation: qa-5e4ac999-74a1-4b4e-904c-cfd3cfb0e6bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e4ac999-74a1-4b4e-904c-cfd3cfb0e6bb
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e4ac999-74a1-4b4e-904c-cfd3cfb0e6bb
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
Content-Length: 644

{"items":[{"id":"msg_d0b6a8a2-cecb-48a6-804a-17f1cf9b4bbd","conversationId":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","sender":"qa-a26ed0ac0a12","body":"Hi Ben, got a minute?","createdAt":"2026-12-15T21:50:31.498012959Z"},{"id":"msg_967d4820-fe72-4dbc-99dd-a5c04fa8c50d","conversationId":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","sender":"qa-782cfea2d780","body":"Sure, now works","createdAt":"2026-12-15T21:50:31.665220135Z"},{"id":"msg_b9d18ada-27ad-4135-b1a6-d6da6d42f5e5","conversationId":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","sender":"qa-782cfea2d780","body":"Calling you","createdAt":"2026-12-15T21:50:31.684460194Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-6e699f72-44f3-42f6-bf61-b523bfe1349c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e699f72-44f3-42f6-bf61-b523bfe1349c
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e699f72-44f3-42f6-bf61-b523bfe1349c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 89

{"balance":4,"currency":"credits","accountId":"acc_6d6282fc-0484-4c01-bae0-be52740501c8"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-01009a4a-f890-465e-bcd9-0b6350a2a4fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01009a4a-f890-465e-bcd9-0b6350a2a4fe
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-01009a4a-f890-465e-bcd9-0b6350a2a4fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_f899ad4d-892f-4344-8fba-3873e36a246e"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-143f0ee9-5277-40b2-8cf9-6fb35377ad7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-143f0ee9-5277-40b2-8cf9-6fb35377ad7b
Content-Type: application/json

--- request body ---
{"handle":"qa-195aad5d51ea","password":"****"}

--- response: 200 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-143f0ee9-5277-40b2-8cf9-6fb35377ad7b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_15e92a31-55da-41af-8088-fe236724679a"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe
correlation: qa-e3913a47-8c1e-45ca-96c7-594f42c542ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3913a47-8c1e-45ca-96c7-594f42c542ef
Content-Type: application/json

--- response: 403 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e3913a47-8c1e-45ca-96c7-594f42c542ef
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
X-Served-Region: in
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe","correlationId":"qa-e3913a47-8c1e-45ca-96c7-594f42c542ef"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe/messages
correlation: qa-8647fb85-eeb1-409e-bddd-e7cc5dbc5cb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8647fb85-eeb1-409e-bddd-e7cc5dbc5cb6
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8647fb85-eeb1-409e-bddd-e7cc5dbc5cb6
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
X-Served-Region: in
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe/messages","correlationId":"qa-8647fb85-eeb1-409e-bddd-e7cc5dbc5cb6"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe/messages
correlation: qa-0fe35651-1941-4b87-a137-96735214350e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fe35651-1941-4b87-a137-96735214350e
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0fe35651-1941-4b87-a137-96735214350e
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
X-Served-Region: in
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe/messages","correlationId":"qa-0fe35651-1941-4b87-a137-96735214350e"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-82f537d4-a151-4d3c-bc77-e0b374005359

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82f537d4-a151-4d3c-bc77-e0b374005359
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-82f537d4-a151-4d3c-bc77-e0b374005359
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: in
Content-Length: 22

{"items":[],"total":0}
```

## 22. GET /v1/credits/balance

```text
#22 GET http://localhost:7070/v1/credits/balance
correlation: qa-8d0f7ced-65fe-41ea-b852-98df9f3998aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d0f7ced-65fe-41ea-b852-98df9f3998aa
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d0f7ced-65fe-41ea-b852-98df9f3998aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: in
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_15e92a31-55da-41af-8088-fe236724679a"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe/close
correlation: qa-494a8dbb-454b-4dc2-bec7-acb9150dd50a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-494a8dbb-454b-4dc2-bec7-acb9150dd50a
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-494a8dbb-454b-4dc2-bec7-acb9150dd50a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-a26ed0ac0a12","qa-782cfea2d780"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-15T21:50:31.497993521Z","closedAt":"2026-12-15T21:50:31.898327135Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe/close
correlation: qa-89375c3e-eb08-41b7-aedb-4cd350590448

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89375c3e-eb08-41b7-aedb-4cd350590448
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-89375c3e-eb08-41b7-aedb-4cd350590448
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-a26ed0ac0a12","qa-782cfea2d780"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-15T21:50:31.497993521Z","closedAt":"2026-12-15T21:50:31.898327135Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe/messages
correlation: qa-6b621400-d1d6-4062-a065-25164ee559b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b621400-d1d6-4062-a065-25164ee559b2
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b621400-d1d6-4062-a065-25164ee559b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 644

{"items":[{"id":"msg_d0b6a8a2-cecb-48a6-804a-17f1cf9b4bbd","conversationId":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","sender":"qa-a26ed0ac0a12","body":"Hi Ben, got a minute?","createdAt":"2026-12-15T21:50:31.498012959Z"},{"id":"msg_967d4820-fe72-4dbc-99dd-a5c04fa8c50d","conversationId":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","sender":"qa-782cfea2d780","body":"Sure, now works","createdAt":"2026-12-15T21:50:31.665220135Z"},{"id":"msg_b9d18ada-27ad-4135-b1a6-d6da6d42f5e5","conversationId":"cnv_6746f738-2ac7-43c5-9128-b746f61678fe","sender":"qa-782cfea2d780","body":"Calling you","createdAt":"2026-12-15T21:50:31.684460194Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe/messages
correlation: qa-dc2601f6-5c36-443f-99c7-2dabdac6152c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc2601f6-5c36-443f-99c7-2dabdac6152c
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc2601f6-5c36-443f-99c7-2dabdac6152c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 329

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_6746f738-2ac7-43c5-9128-b746f61678fe/messages","correlationId":"qa-dc2601f6-5c36-443f-99c7-2dabdac6152c"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-4b61e9d2-8f96-4e45-afe5-d897c1a86405

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b61e9d2-8f96-4e45-afe5-d897c1a86405
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b61e9d2-8f96-4e45-afe5-d897c1a86405
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_f899ad4d-892f-4344-8fba-3873e36a246e"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0edccd15-da46-4990-a482-28db54e49440

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0edccd15-da46-4990-a482-28db54e49440
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0edccd15-da46-4990-a482-28db54e49440
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: in
```

## 29. POST /v1/auth/token

```text
#29 POST http://localhost:7070/v1/auth/token
correlation: qa-a0b6976b-ccbe-442a-94a6-17b30f12f1a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0b6976b-ccbe-442a-94a6-17b30f12f1a4
Content-Type: application/json

--- request body ---
{"handle":"qa-195aad5d51ea","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a0b6976b-ccbe-442a-94a6-17b30f12f1a4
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a0b6976b-ccbe-442a-94a6-17b30f12f1a4"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4f8e30cd-4604-4577-9b04-9acb1c02fdc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f8e30cd-4604-4577-9b04-9acb1c02fdc4
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4f8e30cd-4604-4577-9b04-9acb1c02fdc4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 10
X-Served-Region: us
```

## 31. POST /v1/auth/token

```text
#31 POST http://localhost:7070/v1/auth/token
correlation: qa-af13987e-e798-46df-aba4-7901eda3823d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af13987e-e798-46df-aba4-7901eda3823d
Content-Type: application/json

--- request body ---
{"handle":"qa-782cfea2d780","password":"****"}

--- response: 401 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af13987e-e798-46df-aba4-7901eda3823d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-af13987e-e798-46df-aba4-7901eda3823d"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b8b9f50f-f5ef-4111-9e24-f76647e74873

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8b9f50f-f5ef-4111-9e24-f76647e74873
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b8b9f50f-f5ef-4111-9e24-f76647e74873
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: eu
```

## 33. POST /v1/auth/token

```text
#33 POST http://localhost:7070/v1/auth/token
correlation: qa-0c8dfe0a-78fa-4ac3-bfb7-abf142ac45f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c8dfe0a-78fa-4ac3-bfb7-abf142ac45f7
Content-Type: application/json

--- request body ---
{"handle":"qa-a26ed0ac0a12","password":"****"}

--- response: 401 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c8dfe0a-78fa-4ac3-bfb7-abf142ac45f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0c8dfe0a-78fa-4ac3-bfb7-abf142ac45f7"}
```
