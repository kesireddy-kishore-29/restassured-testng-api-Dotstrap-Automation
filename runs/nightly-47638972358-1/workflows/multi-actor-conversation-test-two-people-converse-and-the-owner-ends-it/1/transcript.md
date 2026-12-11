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
| 1 | `POST /v1/accounts` | 201 | 381 | `qa-cc71674e-d7a3-483c-8250-81e713c58658` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-0d3968d4-02e9-437b-9879-5931568c0945` |
| 3 | `POST /v1/accounts` | 201 | 41 | `qa-cd6b5cf4-067d-47aa-ada9-ae301040bfd9` |
| 4 | `POST /v1/auth/token` | 200 | 32 | `qa-e4b1f797-9967-4628-9940-49da12458026` |
| 5 | `POST /v1/conversations` | 201 | 17 | `qa-5e591b80-b908-42f1-b750-a572f521242b` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-3ade0adb-948c-498c-a252-6ef076668a8f` |
| 7 | `GET /v1/conversations` | 200 | 33 | `qa-55d5dd2e-fb15-4f04-a346-352844ff1128` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 32 | `qa-3e85ab99-e43c-4b2d-ae13-59631efc405b` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 16 | `qa-86a797b5-30c9-435a-930f-605daf2b370a` |
| 10 | `GET /v1/conversations/{id}` | 200 | 16 | `qa-95d23623-bb80-4beb-99e6-fc673557da96` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 14 | `qa-8d8c177f-ba70-4cdb-924d-f9699e487c9d` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 28 | `qa-29b20e63-875f-4e9c-9db9-23567e7f4296` |
| 13 | `GET /v1/conversations/{id}` | 200 | 13 | `qa-4959085f-3e56-4ce0-b9a2-29599b337513` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 10 | `qa-46c9e36e-e996-4f9d-80df-2c36f27fa128` |
| 15 | `GET /v1/credits/balance` | 200 | 9 | `qa-ad25df0a-f7e5-492a-a695-91c43be02484` |
| 16 | `GET /v1/credits/balance` | 200 | 14 | `qa-06d42eb0-6d1f-44bb-8c7e-6176a4a688fe` |
| 17 | `POST /v1/auth/token` | 200 | 8 | `qa-02b18240-252a-4ade-a23f-3da6f34e69ed` |
| 18 | `GET /v1/conversations/{id}` | 403 | 6 | `qa-7cfbab96-3432-48ec-9385-5b60cd1e8fff` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 7 | `qa-2534bcaa-a43f-4083-a4e4-4c485073df76` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 7 | `qa-f9749a80-9962-43c8-851e-92c8ae109157` |
| 21 | `GET /v1/conversations` | 200 | 6 | `qa-068d42e1-0702-4e8c-94e8-26658c50bee8` |
| 22 | `GET /v1/credits/balance` | 200 | 6 | `qa-c019d60f-1f6c-4030-a690-19e606207a09` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 5 | `qa-37ab3538-00b7-4c11-8e2f-1df325c0a72f` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 7 | `qa-1a944a32-14a5-403b-a13a-7a78e2e06c06` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 8 | `qa-d61eb27b-9ac7-42c5-9e93-a16aa4478ee7` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 6 | `qa-7497af14-9fc4-4f05-98c8-6f3a13b9382a` |
| 27 | `GET /v1/credits/balance` | 200 | 8 | `qa-35f71ccb-4083-45e5-89f3-e5900f09f6e4` |
| 28 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-61c0a0a8-d161-4d99-b72b-90c345e45b72` |
| 29 | `POST /v1/auth/token` | 401 | 6 | `qa-32caec56-e298-426d-8f03-3b9a412e1d27` |
| 30 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-86982835-feec-4b17-bca6-b4bc677e0ead` |
| 31 | `POST /v1/auth/token` | 401 | 5 | `qa-63807422-4115-416a-9f5a-304358ea61ad` |
| 32 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-967eb261-d6c2-457e-945b-3f340da5fbde` |
| 33 | `POST /v1/auth/token` | 401 | 6 | `qa-4ad41d0a-d74c-4889-b144-479a48edc8f9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cc71674e-d7a3-483c-8250-81e713c58658

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc71674e-d7a3-483c-8250-81e713c58658
Content-Type: application/json

--- request body ---
{"handle":"qa-71d5226a2f26","displayName":"QA 71d5226a2f26","password":"****","region":"eu"}

--- response: 201 in 381 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc71674e-d7a3-483c-8250-81e713c58658
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-71d5226a2f26
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5d89deb6-5fde-4c83-a991-6edeef0e5509","handle":"qa-71d5226a2f26","displayName":"QA 71d5226a2f26","region":"eu","role":"user","createdAt":"2026-12-06T10:32:55.615153518Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0d3968d4-02e9-437b-9879-5931568c0945

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d3968d4-02e9-437b-9879-5931568c0945
Content-Type: application/json

--- request body ---
{"handle":"qa-f3c085cb445b","displayName":"QA f3c085cb445b","password":"****","region":"us"}

--- response: 201 in 47 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d3968d4-02e9-437b-9879-5931568c0945
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-f3c085cb445b
X-Served-Region: us
Content-Length: 181

{"id":"acc_d1b7cadc-ccb3-42fa-8c33-73a7f9e26d36","handle":"qa-f3c085cb445b","displayName":"QA f3c085cb445b","region":"us","role":"user","createdAt":"2026-12-06T10:32:56.044892623Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-cd6b5cf4-067d-47aa-ada9-ae301040bfd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd6b5cf4-067d-47aa-ada9-ae301040bfd9
Content-Type: application/json

--- request body ---
{"handle":"qa-dc3ac6b539f5","displayName":"QA dc3ac6b539f5","password":"****","region":"in"}

--- response: 201 in 41 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd6b5cf4-067d-47aa-ada9-ae301040bfd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Location: /v1/accounts/qa-dc3ac6b539f5
X-Served-Region: in
Content-Length: 181

{"id":"acc_c11789b0-fc76-4b26-89b6-0a6beefe5b03","handle":"qa-dc3ac6b539f5","displayName":"QA dc3ac6b539f5","region":"in","role":"user","createdAt":"2026-12-06T10:32:56.121119799Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-e4b1f797-9967-4628-9940-49da12458026

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4b1f797-9967-4628-9940-49da12458026
Content-Type: application/json

--- request body ---
{"handle":"qa-71d5226a2f26","password":"****"}

--- response: 200 in 32 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4b1f797-9967-4628-9940-49da12458026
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5d89deb6-5fde-4c83-a991-6edeef0e5509"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-5e591b80-b908-42f1-b750-a572f521242b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e591b80-b908-42f1-b750-a572f521242b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f3c085cb445b","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 17 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e591b80-b908-42f1-b750-a572f521242b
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
Location: /v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579
X-Data-Region: us
Content-Length: 238

{"id":"cnv_14c66305-aa32-4073-8906-2cff689c3579","subject":"Project kickoff","status":"open","region":"us","participants":["qa-71d5226a2f26","qa-f3c085cb445b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:32:56.233601484Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3ade0adb-948c-498c-a252-6ef076668a8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ade0adb-948c-498c-a252-6ef076668a8f
Content-Type: application/json

--- request body ---
{"handle":"qa-f3c085cb445b","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ade0adb-948c-498c-a252-6ef076668a8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d1b7cadc-ccb3-42fa-8c33-73a7f9e26d36"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-55d5dd2e-fb15-4f04-a346-352844ff1128

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55d5dd2e-fb15-4f04-a346-352844ff1128
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-55d5dd2e-fb15-4f04-a346-352844ff1128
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

{"items":[{"id":"cnv_14c66305-aa32-4073-8906-2cff689c3579","subject":"Project kickoff","status":"open","region":"us","participants":["qa-71d5226a2f26","qa-f3c085cb445b"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-06T10:32:56.233601484Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579/messages
correlation: qa-3e85ab99-e43c-4b2d-ae13-59631efc405b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e85ab99-e43c-4b2d-ae13-59631efc405b
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e85ab99-e43c-4b2d-ae13-59631efc405b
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

{"items":[{"id":"msg_e6bcfb22-103a-4b48-b3b4-4e2436b28d52","conversationId":"cnv_14c66305-aa32-4073-8906-2cff689c3579","sender":"qa-71d5226a2f26","body":"Hi Ben, got a minute?","createdAt":"2026-12-06T10:32:56.233609727Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579/read
correlation: qa-86a797b5-30c9-435a-930f-605daf2b370a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86a797b5-30c9-435a-930f-605daf2b370a
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-86a797b5-30c9-435a-930f-605daf2b370a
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

{"conversationId":"cnv_14c66305-aa32-4073-8906-2cff689c3579","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579
correlation: qa-95d23623-bb80-4beb-99e6-fc673557da96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95d23623-bb80-4beb-99e6-fc673557da96
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-95d23623-bb80-4beb-99e6-fc673557da96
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

{"id":"cnv_14c66305-aa32-4073-8906-2cff689c3579","subject":"Project kickoff","status":"open","region":"us","participants":["qa-71d5226a2f26","qa-f3c085cb445b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:32:56.233601484Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579/messages
correlation: qa-8d8c177f-ba70-4cdb-924d-f9699e487c9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d8c177f-ba70-4cdb-924d-f9699e487c9d
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 14 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d8c177f-ba70-4cdb-924d-f9699e487c9d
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

{"id":"msg_47776aeb-8225-4b4e-ba86-751037caa06a","conversationId":"cnv_14c66305-aa32-4073-8906-2cff689c3579","sender":"qa-f3c085cb445b","body":"Sure, now works","createdAt":"2026-12-06T10:32:56.775018201Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579/messages
correlation: qa-29b20e63-875f-4e9c-9db9-23567e7f4296

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29b20e63-875f-4e9c-9db9-23567e7f4296
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 28 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-29b20e63-875f-4e9c-9db9-23567e7f4296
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

{"id":"msg_51ac5c41-752e-4b36-86ae-db213e55bcde","conversationId":"cnv_14c66305-aa32-4073-8906-2cff689c3579","sender":"qa-f3c085cb445b","body":"Calling you","createdAt":"2026-12-06T10:32:56.842780590Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579
correlation: qa-4959085f-3e56-4ce0-b9a2-29599b337513

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4959085f-3e56-4ce0-b9a2-29599b337513
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-4959085f-3e56-4ce0-b9a2-29599b337513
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

{"id":"cnv_14c66305-aa32-4073-8906-2cff689c3579","subject":"Project kickoff","status":"open","region":"us","participants":["qa-71d5226a2f26","qa-f3c085cb445b"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-06T10:32:56.233601484Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579/messages
correlation: qa-46c9e36e-e996-4f9d-80df-2c36f27fa128

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46c9e36e-e996-4f9d-80df-2c36f27fa128
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-46c9e36e-e996-4f9d-80df-2c36f27fa128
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

{"items":[{"id":"msg_e6bcfb22-103a-4b48-b3b4-4e2436b28d52","conversationId":"cnv_14c66305-aa32-4073-8906-2cff689c3579","sender":"qa-71d5226a2f26","body":"Hi Ben, got a minute?","createdAt":"2026-12-06T10:32:56.233609727Z"},{"id":"msg_47776aeb-8225-4b4e-ba86-751037caa06a","conversationId":"cnv_14c66305-aa32-4073-8906-2cff689c3579","sender":"qa-f3c085cb445b","body":"Sure, now works","createdAt":"2026-12-06T10:32:56.775018201Z"},{"id":"msg_51ac5c41-752e-4b36-86ae-db213e55bcde","conversationId":"cnv_14c66305-aa32-4073-8906-2cff689c3579","sender":"qa-f3c085cb445b","body":"Calling you","createdAt":"2026-12-06T10:32:56.842780590Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-ad25df0a-f7e5-492a-a695-91c43be02484

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad25df0a-f7e5-492a-a695-91c43be02484
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad25df0a-f7e5-492a-a695-91c43be02484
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

{"balance":4,"currency":"credits","accountId":"acc_5d89deb6-5fde-4c83-a991-6edeef0e5509"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-06d42eb0-6d1f-44bb-8c7e-6176a4a688fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06d42eb0-6d1f-44bb-8c7e-6176a4a688fe
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-06d42eb0-6d1f-44bb-8c7e-6176a4a688fe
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

{"balance":3,"currency":"credits","accountId":"acc_d1b7cadc-ccb3-42fa-8c33-73a7f9e26d36"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-02b18240-252a-4ade-a23f-3da6f34e69ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02b18240-252a-4ade-a23f-3da6f34e69ed
Content-Type: application/json

--- request body ---
{"handle":"qa-dc3ac6b539f5","password":"****"}

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-02b18240-252a-4ade-a23f-3da6f34e69ed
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c11789b0-fc76-4b26-89b6-0a6beefe5b03"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579
correlation: qa-7cfbab96-3432-48ec-9385-5b60cd1e8fff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cfbab96-3432-48ec-9385-5b60cd1e8fff
Content-Type: application/json

--- response: 403 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7cfbab96-3432-48ec-9385-5b60cd1e8fff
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579","correlationId":"qa-7cfbab96-3432-48ec-9385-5b60cd1e8fff"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579/messages
correlation: qa-2534bcaa-a43f-4083-a4e4-4c485073df76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2534bcaa-a43f-4083-a4e4-4c485073df76
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2534bcaa-a43f-4083-a4e4-4c485073df76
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579/messages","correlationId":"qa-2534bcaa-a43f-4083-a4e4-4c485073df76"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579/messages
correlation: qa-f9749a80-9962-43c8-851e-92c8ae109157

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9749a80-9962-43c8-851e-92c8ae109157
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f9749a80-9962-43c8-851e-92c8ae109157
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579/messages","correlationId":"qa-f9749a80-9962-43c8-851e-92c8ae109157"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-068d42e1-0702-4e8c-94e8-26658c50bee8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-068d42e1-0702-4e8c-94e8-26658c50bee8
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-068d42e1-0702-4e8c-94e8-26658c50bee8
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
correlation: qa-c019d60f-1f6c-4030-a690-19e606207a09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c019d60f-1f6c-4030-a690-19e606207a09
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-c019d60f-1f6c-4030-a690-19e606207a09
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

{"balance":5,"currency":"credits","accountId":"acc_c11789b0-fc76-4b26-89b6-0a6beefe5b03"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579/close
correlation: qa-37ab3538-00b7-4c11-8e2f-1df325c0a72f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37ab3538-00b7-4c11-8e2f-1df325c0a72f
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-37ab3538-00b7-4c11-8e2f-1df325c0a72f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_14c66305-aa32-4073-8906-2cff689c3579","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-71d5226a2f26","qa-f3c085cb445b"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-06T10:32:56.233601484Z","closedAt":"2026-12-06T10:32:57.279157404Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579/close
correlation: qa-1a944a32-14a5-403b-a13a-7a78e2e06c06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a944a32-14a5-403b-a13a-7a78e2e06c06
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a944a32-14a5-403b-a13a-7a78e2e06c06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_14c66305-aa32-4073-8906-2cff689c3579","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-71d5226a2f26","qa-f3c085cb445b"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-06T10:32:56.233601484Z","closedAt":"2026-12-06T10:32:57.279157404Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579/messages
correlation: qa-d61eb27b-9ac7-42c5-9e93-a16aa4478ee7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d61eb27b-9ac7-42c5-9e93-a16aa4478ee7
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-d61eb27b-9ac7-42c5-9e93-a16aa4478ee7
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

{"items":[{"id":"msg_e6bcfb22-103a-4b48-b3b4-4e2436b28d52","conversationId":"cnv_14c66305-aa32-4073-8906-2cff689c3579","sender":"qa-71d5226a2f26","body":"Hi Ben, got a minute?","createdAt":"2026-12-06T10:32:56.233609727Z"},{"id":"msg_47776aeb-8225-4b4e-ba86-751037caa06a","conversationId":"cnv_14c66305-aa32-4073-8906-2cff689c3579","sender":"qa-f3c085cb445b","body":"Sure, now works","createdAt":"2026-12-06T10:32:56.775018201Z"},{"id":"msg_51ac5c41-752e-4b36-86ae-db213e55bcde","conversationId":"cnv_14c66305-aa32-4073-8906-2cff689c3579","sender":"qa-f3c085cb445b","body":"Calling you","createdAt":"2026-12-06T10:32:56.842780590Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579/messages
correlation: qa-7497af14-9fc4-4f05-98c8-6f3a13b9382a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7497af14-9fc4-4f05-98c8-6f3a13b9382a
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7497af14-9fc4-4f05-98c8-6f3a13b9382a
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_14c66305-aa32-4073-8906-2cff689c3579/messages","correlationId":"qa-7497af14-9fc4-4f05-98c8-6f3a13b9382a"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-35f71ccb-4083-45e5-89f3-e5900f09f6e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35f71ccb-4083-45e5-89f3-e5900f09f6e4
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-35f71ccb-4083-45e5-89f3-e5900f09f6e4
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

{"balance":3,"currency":"credits","accountId":"acc_d1b7cadc-ccb3-42fa-8c33-73a7f9e26d36"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-61c0a0a8-d161-4d99-b72b-90c345e45b72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61c0a0a8-d161-4d99-b72b-90c345e45b72
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-61c0a0a8-d161-4d99-b72b-90c345e45b72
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
correlation: qa-32caec56-e298-426d-8f03-3b9a412e1d27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32caec56-e298-426d-8f03-3b9a412e1d27
Content-Type: application/json

--- request body ---
{"handle":"qa-dc3ac6b539f5","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-32caec56-e298-426d-8f03-3b9a412e1d27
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-32caec56-e298-426d-8f03-3b9a412e1d27"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-86982835-feec-4b17-bca6-b4bc677e0ead

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86982835-feec-4b17-bca6-b4bc677e0ead
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-86982835-feec-4b17-bca6-b4bc677e0ead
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
correlation: qa-63807422-4115-416a-9f5a-304358ea61ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63807422-4115-416a-9f5a-304358ea61ad
Content-Type: application/json

--- request body ---
{"handle":"qa-f3c085cb445b","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-63807422-4115-416a-9f5a-304358ea61ad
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-63807422-4115-416a-9f5a-304358ea61ad"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-967eb261-d6c2-457e-945b-3f340da5fbde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-967eb261-d6c2-457e-945b-3f340da5fbde
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-967eb261-d6c2-457e-945b-3f340da5fbde
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 9
X-Served-Region: eu
```

## 33. POST /v1/auth/token

```text
#33 POST http://localhost:7070/v1/auth/token
correlation: qa-4ad41d0a-d74c-4889-b144-479a48edc8f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ad41d0a-d74c-4889-b144-479a48edc8f9
Content-Type: application/json

--- request body ---
{"handle":"qa-71d5226a2f26","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4ad41d0a-d74c-4889-b144-479a48edc8f9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4ad41d0a-d74c-4889-b144-479a48edc8f9"}
```
