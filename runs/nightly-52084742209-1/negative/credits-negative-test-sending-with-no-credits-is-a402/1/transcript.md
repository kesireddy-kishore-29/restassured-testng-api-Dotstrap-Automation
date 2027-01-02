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
| 1 | `POST /v1/accounts` | 201 | 467 | `qa-0f633f14-44ea-458d-9dc3-a5939b010034` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-815362c4-eb93-4eeb-b3aa-7d55f1f8759b` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-41d82818-ff31-494c-ae62-67343663c941` |
| 4 | `POST /v1/conversations` | 201 | 58 | `qa-fac2e0cc-eb42-43dc-b0c5-e0312ab9336d` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 31 | `qa-44ce269f-e86a-4480-9495-e3a79a8e19b2` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 21 | `qa-39aacfb2-2873-4b4c-b4b4-16b538b6d27c` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-c8292ffe-7d24-44d1-a356-f8ee612616b8` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 13 | `qa-5f8a4352-fdb3-4315-876d-5f5f455997da` |
| 9 | `GET /v1/credits/balance` | 200 | 18 | `qa-c38fadcf-5d32-4025-83bd-43322cf4fd3d` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 18 | `qa-50ae503c-2c9f-4022-be06-db502daa8711` |
| 11 | `GET /v1/credits/ledger` | 200 | 58 | `qa-8d8beedd-7985-46c9-a162-ff47bdc861e5` |
| 12 | `POST /v1/auth/token` | 200 | 18 | `qa-c5ccc82b-5cdf-434c-8655-be7e6b7bb28b` |
| 13 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-7253e2d5-6bb6-4bac-aba0-b101e83e234a` |
| 14 | `POST /v1/auth/token` | 401 | 21 | `qa-23725525-cb9c-489e-858c-bda0e15d2c0c` |
| 15 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-12ea4d18-52f0-4fc7-b671-14872b76da39` |
| 16 | `POST /v1/auth/token` | 401 | 22 | `qa-67af485e-81ca-4456-9f50-84d7e0740b78` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0f633f14-44ea-458d-9dc3-a5939b010034

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f633f14-44ea-458d-9dc3-a5939b010034
Content-Type: application/json

--- request body ---
{"handle":"qa-8305016a0b35","displayName":"QA 8305016a0b35","password":"****","region":"eu"}

--- response: 201 in 467 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f633f14-44ea-458d-9dc3-a5939b010034
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 11
Location: /v1/accounts/qa-8305016a0b35
X-Served-Region: eu
Content-Length: 181

{"id":"acc_69252e1c-c0ea-46f2-926d-c8c4735ae179","handle":"qa-8305016a0b35","displayName":"QA 8305016a0b35","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.172961902Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-815362c4-eb93-4eeb-b3aa-7d55f1f8759b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-815362c4-eb93-4eeb-b3aa-7d55f1f8759b
Content-Type: application/json

--- request body ---
{"handle":"qa-df989084a404","displayName":"QA df989084a404","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-815362c4-eb93-4eeb-b3aa-7d55f1f8759b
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
Location: /v1/accounts/qa-df989084a404
X-Served-Region: eu
Content-Length: 181

{"id":"acc_13fb862e-9404-43e7-a28f-a4fafbdc6214","handle":"qa-df989084a404","displayName":"QA df989084a404","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.596269118Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-41d82818-ff31-494c-ae62-67343663c941

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41d82818-ff31-494c-ae62-67343663c941
Content-Type: application/json

--- request body ---
{"handle":"qa-8305016a0b35","password":"****"}

--- response: 200 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-41d82818-ff31-494c-ae62-67343663c941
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_69252e1c-c0ea-46f2-926d-c8c4735ae179"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fac2e0cc-eb42-43dc-b0c5-e0312ab9336d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fac2e0cc-eb42-43dc-b0c5-e0312ab9336d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-df989084a404","subject":"Many messages","message":"1"}

--- response: 201 in 58 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-fac2e0cc-eb42-43dc-b0c5-e0312ab9336d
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
Location: /v1/conversations/cnv_dba361a1-37ae-4911-9e29-d961c8784f1a
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_dba361a1-37ae-4911-9e29-d961c8784f1a","subject":"Many messages","status":"open","region":"eu","participants":["qa-8305016a0b35","qa-df989084a404"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:09.708348048Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_dba361a1-37ae-4911-9e29-d961c8784f1a/messages
correlation: qa-44ce269f-e86a-4480-9495-e3a79a8e19b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44ce269f-e86a-4480-9495-e3a79a8e19b2
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 31 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-44ce269f-e86a-4480-9495-e3a79a8e19b2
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

{"id":"msg_0bb0afbb-8740-4596-a3e0-29a745321cc7","conversationId":"cnv_dba361a1-37ae-4911-9e29-d961c8784f1a","sender":"qa-8305016a0b35","body":"2","createdAt":"2026-12-27T08:59:09.831498644Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_dba361a1-37ae-4911-9e29-d961c8784f1a/messages
correlation: qa-39aacfb2-2873-4b4c-b4b4-16b538b6d27c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39aacfb2-2873-4b4c-b4b4-16b538b6d27c
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 21 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-39aacfb2-2873-4b4c-b4b4-16b538b6d27c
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

{"id":"msg_ab9b7c86-e133-43b0-a92b-cfec7f95def5","conversationId":"cnv_dba361a1-37ae-4911-9e29-d961c8784f1a","sender":"qa-8305016a0b35","body":"3","createdAt":"2026-12-27T08:59:09.867415751Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_dba361a1-37ae-4911-9e29-d961c8784f1a/messages
correlation: qa-c8292ffe-7d24-44d1-a356-f8ee612616b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8292ffe-7d24-44d1-a356-f8ee612616b8
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8292ffe-7d24-44d1-a356-f8ee612616b8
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

{"id":"msg_aadb0b86-cd30-448e-9973-40550339148a","conversationId":"cnv_dba361a1-37ae-4911-9e29-d961c8784f1a","sender":"qa-8305016a0b35","body":"4","createdAt":"2026-12-27T08:59:09.890253137Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_dba361a1-37ae-4911-9e29-d961c8784f1a/messages
correlation: qa-5f8a4352-fdb3-4315-876d-5f5f455997da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f8a4352-fdb3-4315-876d-5f5f455997da
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f8a4352-fdb3-4315-876d-5f5f455997da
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

{"id":"msg_05ea564e-3805-45d8-80a5-2ef9435373ab","conversationId":"cnv_dba361a1-37ae-4911-9e29-d961c8784f1a","sender":"qa-8305016a0b35","body":"5","createdAt":"2026-12-27T08:59:09.917100697Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-c38fadcf-5d32-4025-83bd-43322cf4fd3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c38fadcf-5d32-4025-83bd-43322cf4fd3d
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-c38fadcf-5d32-4025-83bd-43322cf4fd3d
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

{"balance":0,"currency":"credits","accountId":"acc_69252e1c-c0ea-46f2-926d-c8c4735ae179"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_dba361a1-37ae-4911-9e29-d961c8784f1a/messages
correlation: qa-50ae503c-2c9f-4022-be06-db502daa8711

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50ae503c-2c9f-4022-be06-db502daa8711
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50ae503c-2c9f-4022-be06-db502daa8711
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_dba361a1-37ae-4911-9e29-d961c8784f1a/messages","correlationId":"qa-50ae503c-2c9f-4022-be06-db502daa8711"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-8d8beedd-7985-46c9-a162-ff47bdc861e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d8beedd-7985-46c9-a162-ff47bdc861e5
Content-Type: application/json

--- response: 200 in 58 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d8beedd-7985-46c9-a162-ff47bdc861e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 1169

{"items":[{"id":"led_89e0434c-310c-4203-9ea0-f17036978141","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-27T08:59:09.173238121Z"},{"id":"led_cd7bb564-e18d-4eda-b1c7-8ce0102a4034","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_dba361a1-37ae-4911-9e29-d961c8784f1a","createdAt":"2026-12-27T08:59:09.707770710Z"},{"id":"led_20ed980b-ff15-42f9-88cf-236106873c1b","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_0bb0afbb-8740-4596-a3e0-29a745321cc7","createdAt":"2026-12-27T08:59:09.831460606Z"},{"id":"led_b646f02d-b3b1-46d2-bd55-4e889663a9c0","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_ab9b7c86-e133-43b0-a92b-cfec7f95def5","createdAt":"2026-12-27T08:59:09.867402222Z"},{"id":"led_b6d4fca7-b0df-4482-8e03-bc1f279450ab","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_aadb0b86-cd30-448e-9973-40550339148a","createdAt":"2026-12-27T08:59:09.890225178Z"},{"id":"led_1c2a23f5-e872-41e0-9821-2a5f9a80f615","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_05ea564e-3805-45d8-80a5-2ef9435373ab","createdAt":"2026-12-27T08:59:09.917071020Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-c5ccc82b-5cdf-434c-8655-be7e6b7bb28b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5ccc82b-5cdf-434c-8655-be7e6b7bb28b
Content-Type: application/json

--- request body ---
{"handle":"qa-df989084a404","password":"****"}

--- response: 200 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5ccc82b-5cdf-434c-8655-be7e6b7bb28b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_13fb862e-9404-43e7-a28f-a4fafbdc6214"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7253e2d5-6bb6-4bac-aba0-b101e83e234a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7253e2d5-6bb6-4bac-aba0-b101e83e234a
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7253e2d5-6bb6-4bac-aba0-b101e83e234a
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
correlation: qa-23725525-cb9c-489e-858c-bda0e15d2c0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23725525-cb9c-489e-858c-bda0e15d2c0c
Content-Type: application/json

--- request body ---
{"handle":"qa-df989084a404","password":"****"}

--- response: 401 in 21 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23725525-cb9c-489e-858c-bda0e15d2c0c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-23725525-cb9c-489e-858c-bda0e15d2c0c"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-12ea4d18-52f0-4fc7-b671-14872b76da39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12ea4d18-52f0-4fc7-b671-14872b76da39
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-12ea4d18-52f0-4fc7-b671-14872b76da39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 9
X-Served-Region: eu
```

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-67af485e-81ca-4456-9f50-84d7e0740b78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67af485e-81ca-4456-9f50-84d7e0740b78
Content-Type: application/json

--- request body ---
{"handle":"qa-8305016a0b35","password":"****"}

--- response: 401 in 22 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-67af485e-81ca-4456-9f50-84d7e0740b78
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-67af485e-81ca-4456-9f50-84d7e0740b78"}
```
