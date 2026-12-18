# Transcript: With no credits left, a message is a 402 and nothing is charged

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#sendingWithNoCreditsIsA402` |
| Features | FEAT-LEDGER-02, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-4d879b66-e3a1-4ede-90e5-034f7a21dd30` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-725f07b5-2bb6-4419-b716-3840b9c92df7` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-dcacc031-9aa7-4588-9a1b-c4617b0846e8` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-df13fa83-df01-4732-b2d4-a771a5d98b91` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-7a7dfc54-38bf-4fd4-b54d-d507af80cf33` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-a569f70b-49dd-46f2-85b1-47f57414de1a` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-40a8767b-1cb5-4b53-a1c0-6fa14d849746` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 8 | `qa-a9dd4ad6-cfd2-4f54-b5a5-62f12f771904` |
| 9 | `GET /v1/credits/balance` | 200 | 10 | `qa-918c50f3-64b5-4ca0-9ac8-a80a1aec3f38` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 6 | `qa-b5ef13f3-83be-46b8-a7de-51bbb6558477` |
| 11 | `GET /v1/credits/ledger` | 200 | 9 | `qa-8952a5ac-daae-4a3d-9c0d-cdd84cbf0be7` |
| 12 | `POST /v1/auth/token` | 200 | 8 | `qa-c85f727e-5537-4769-80af-aab93a9d8139` |
| 13 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-4b2f9f06-ac7d-4c30-9fd4-c06e89d5026f` |
| 14 | `POST /v1/auth/token` | 401 | 6 | `qa-ec55a4e4-94db-4a63-b2a2-c887f3c73cff` |
| 15 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-492e2e1b-8fdd-451e-ab19-bfdb122bf32d` |
| 16 | `POST /v1/auth/token` | 401 | 12 | `qa-10d41133-51e7-40f0-88b9-14a8693c0d04` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4d879b66-e3a1-4ede-90e5-034f7a21dd30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d879b66-e3a1-4ede-90e5-034f7a21dd30
Content-Type: application/json

--- request body ---
{"handle":"qa-a3b3960adea1","displayName":"QA a3b3960adea1","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d879b66-e3a1-4ede-90e5-034f7a21dd30
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Location: /v1/accounts/qa-a3b3960adea1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7f0526ab-9ab9-4959-8b12-45c69ba10864","handle":"qa-a3b3960adea1","displayName":"QA a3b3960adea1","region":"eu","role":"user","createdAt":"2026-12-16T13:34:37.982460205Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-725f07b5-2bb6-4419-b716-3840b9c92df7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-725f07b5-2bb6-4419-b716-3840b9c92df7
Content-Type: application/json

--- request body ---
{"handle":"qa-6191d87e7be1","displayName":"QA 6191d87e7be1","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-725f07b5-2bb6-4419-b716-3840b9c92df7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Location: /v1/accounts/qa-6191d87e7be1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1d541509-1af2-4c30-b5a7-ee7d525121c0","handle":"qa-6191d87e7be1","displayName":"QA 6191d87e7be1","region":"eu","role":"user","createdAt":"2026-12-16T13:34:38.020782685Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-dcacc031-9aa7-4588-9a1b-c4617b0846e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcacc031-9aa7-4588-9a1b-c4617b0846e8
Content-Type: application/json

--- request body ---
{"handle":"qa-a3b3960adea1","password":"****"}

--- response: 200 in 14 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcacc031-9aa7-4588-9a1b-c4617b0846e8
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7f0526ab-9ab9-4959-8b12-45c69ba10864"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-df13fa83-df01-4732-b2d4-a771a5d98b91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df13fa83-df01-4732-b2d4-a771a5d98b91
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6191d87e7be1","subject":"Many messages","message":"1"}

--- response: 201 in 16 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-df13fa83-df01-4732-b2d4-a771a5d98b91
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
Location: /v1/conversations/cnv_84d81487-c864-4d70-bc62-b661b676bad5
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_84d81487-c864-4d70-bc62-b661b676bad5","subject":"Many messages","status":"open","region":"eu","participants":["qa-a3b3960adea1","qa-6191d87e7be1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-16T13:34:38.086245877Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_84d81487-c864-4d70-bc62-b661b676bad5/messages
correlation: qa-7a7dfc54-38bf-4fd4-b54d-d507af80cf33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a7dfc54-38bf-4fd4-b54d-d507af80cf33
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 9 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a7dfc54-38bf-4fd4-b54d-d507af80cf33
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
Content-Length: 192

{"id":"msg_8ae18d71-a12b-431a-a4da-cf8490302b68","conversationId":"cnv_84d81487-c864-4d70-bc62-b661b676bad5","sender":"qa-a3b3960adea1","body":"2","createdAt":"2026-12-16T13:34:38.100474170Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_84d81487-c864-4d70-bc62-b661b676bad5/messages
correlation: qa-a569f70b-49dd-46f2-85b1-47f57414de1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a569f70b-49dd-46f2-85b1-47f57414de1a
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-a569f70b-49dd-46f2-85b1-47f57414de1a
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
Content-Length: 192

{"id":"msg_07acd0ef-5034-4c2e-84ec-d7d188ab2ef2","conversationId":"cnv_84d81487-c864-4d70-bc62-b661b676bad5","sender":"qa-a3b3960adea1","body":"3","createdAt":"2026-12-16T13:34:38.121218078Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_84d81487-c864-4d70-bc62-b661b676bad5/messages
correlation: qa-40a8767b-1cb5-4b53-a1c0-6fa14d849746

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40a8767b-1cb5-4b53-a1c0-6fa14d849746
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-40a8767b-1cb5-4b53-a1c0-6fa14d849746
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
Content-Length: 192

{"id":"msg_0cc6e45f-ce58-4c7f-800a-5bc15d94be64","conversationId":"cnv_84d81487-c864-4d70-bc62-b661b676bad5","sender":"qa-a3b3960adea1","body":"4","createdAt":"2026-12-16T13:34:38.140180325Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_84d81487-c864-4d70-bc62-b661b676bad5/messages
correlation: qa-a9dd4ad6-cfd2-4f54-b5a5-62f12f771904

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9dd4ad6-cfd2-4f54-b5a5-62f12f771904
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 8 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9dd4ad6-cfd2-4f54-b5a5-62f12f771904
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
Content-Length: 192

{"id":"msg_235eb4ff-f744-44ec-9ce7-1e59a16658b5","conversationId":"cnv_84d81487-c864-4d70-bc62-b661b676bad5","sender":"qa-a3b3960adea1","body":"5","createdAt":"2026-12-16T13:34:38.160371132Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-918c50f3-64b5-4ca0-9ac8-a80a1aec3f38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-918c50f3-64b5-4ca0-9ac8-a80a1aec3f38
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-918c50f3-64b5-4ca0-9ac8-a80a1aec3f38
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
Content-Length: 89

{"balance":0,"currency":"credits","accountId":"acc_7f0526ab-9ab9-4959-8b12-45c69ba10864"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_84d81487-c864-4d70-bc62-b661b676bad5/messages
correlation: qa-b5ef13f3-83be-46b8-a7de-51bbb6558477

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5ef13f3-83be-46b8-a7de-51bbb6558477
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5ef13f3-83be-46b8-a7de-51bbb6558477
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
Content-Length: 320

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_84d81487-c864-4d70-bc62-b661b676bad5/messages","correlationId":"qa-b5ef13f3-83be-46b8-a7de-51bbb6558477"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-8952a5ac-daae-4a3d-9c0d-cdd84cbf0be7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8952a5ac-daae-4a3d-9c0d-cdd84cbf0be7
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-8952a5ac-daae-4a3d-9c0d-cdd84cbf0be7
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
X-Served-Region: eu
Content-Length: 1169

{"items":[{"id":"led_af92c5af-1f34-40c7-9f5d-d2e40633fc52","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-16T13:34:37.982477561Z"},{"id":"led_e993ada4-a968-40df-96de-566c4cde6df0","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_84d81487-c864-4d70-bc62-b661b676bad5","createdAt":"2026-12-16T13:34:38.086221030Z"},{"id":"led_5bbe79e9-ab4e-46c5-89a8-6d4bfe28b8c7","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_8ae18d71-a12b-431a-a4da-cf8490302b68","createdAt":"2026-12-16T13:34:38.100444175Z"},{"id":"led_290b9b4c-d3eb-4bcc-b692-e97107cf53d9","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_07acd0ef-5034-4c2e-84ec-d7d188ab2ef2","createdAt":"2026-12-16T13:34:38.121192069Z"},{"id":"led_7c5aa96e-3168-4f8e-876a-28e5f66fc58a","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_0cc6e45f-ce58-4c7f-800a-5bc15d94be64","createdAt":"2026-12-16T13:34:38.140144421Z"},{"id":"led_ef26e1a4-bd4e-494a-98ec-f35b13cdf371","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_235eb4ff-f744-44ec-9ce7-1e59a16658b5","createdAt":"2026-12-16T13:34:38.160347607Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-c85f727e-5537-4769-80af-aab93a9d8139

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c85f727e-5537-4769-80af-aab93a9d8139
Content-Type: application/json

--- request body ---
{"handle":"qa-6191d87e7be1","password":"****"}

--- response: 200 in 8 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-c85f727e-5537-4769-80af-aab93a9d8139
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1d541509-1af2-4c30-b5a7-ee7d525121c0"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4b2f9f06-ac7d-4c30-9fd4-c06e89d5026f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b2f9f06-ac7d-4c30-9fd4-c06e89d5026f
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4b2f9f06-ac7d-4c30-9fd4-c06e89d5026f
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-ec55a4e4-94db-4a63-b2a2-c887f3c73cff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec55a4e4-94db-4a63-b2a2-c887f3c73cff
Content-Type: application/json

--- request body ---
{"handle":"qa-6191d87e7be1","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ec55a4e4-94db-4a63-b2a2-c887f3c73cff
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ec55a4e4-94db-4a63-b2a2-c887f3c73cff"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-492e2e1b-8fdd-451e-ab19-bfdb122bf32d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-492e2e1b-8fdd-451e-ab19-bfdb122bf32d
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-492e2e1b-8fdd-451e-ab19-bfdb122bf32d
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
X-Served-Region: eu
```

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-10d41133-51e7-40f0-88b9-14a8693c0d04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10d41133-51e7-40f0-88b9-14a8693c0d04
Content-Type: application/json

--- request body ---
{"handle":"qa-a3b3960adea1","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-10d41133-51e7-40f0-88b9-14a8693c0d04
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-10d41133-51e7-40f0-88b9-14a8693c0d04"}
```
