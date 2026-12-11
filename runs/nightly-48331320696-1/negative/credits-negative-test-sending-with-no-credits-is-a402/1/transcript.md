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
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-10875f5e-b57b-4e7b-af84-d0ad50a55112` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-75202281-8101-42b4-9fd9-2223d7e129e8` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-1ad16ea6-522f-4160-a673-3d942feb17bc` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-604625d1-73d5-4c86-aafb-6089649885e2` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 32 | `qa-edc675d9-80f5-4c8c-913d-5e82bd7e551e` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 21 | `qa-197c2c54-b70a-4438-a4e4-4d0af2686d42` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-fa3e1f4d-a430-4bcc-8beb-826a3bdb0d65` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-b2c029bf-d840-496a-80e2-6bff55566cd6` |
| 9 | `GET /v1/credits/balance` | 200 | 9 | `qa-979b0a2f-f340-4e62-af92-0e788e8d192a` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 7 | `qa-09e479ab-6ea5-46e2-893d-f855d471e260` |
| 11 | `GET /v1/credits/ledger` | 200 | 19 | `qa-48cd8d34-ee01-4aa3-8378-d80ecee21396` |
| 12 | `POST /v1/auth/token` | 200 | 13 | `qa-a6a0a451-d891-4db9-9521-defe21cf601c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-e66ca1f4-94b1-46db-ace5-e53fe9f64e06` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-00c1eae0-63a1-4ac0-a269-e275330d644f` |
| 15 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-d0120ef6-2285-4078-b87a-6c4f630da861` |
| 16 | `POST /v1/auth/token` | 401 | 6 | `qa-ab9504d3-225b-4621-ac72-85b8de20772d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-10875f5e-b57b-4e7b-af84-d0ad50a55112

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10875f5e-b57b-4e7b-af84-d0ad50a55112
Content-Type: application/json

--- request body ---
{"handle":"qa-228fa972714a","displayName":"QA 228fa972714a","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-10875f5e-b57b-4e7b-af84-d0ad50a55112
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Location: /v1/accounts/qa-228fa972714a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fda9e722-3568-4442-8209-e6f3633fc385","handle":"qa-228fa972714a","displayName":"QA 228fa972714a","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.737394168Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-75202281-8101-42b4-9fd9-2223d7e129e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75202281-8101-42b4-9fd9-2223d7e129e8
Content-Type: application/json

--- request body ---
{"handle":"qa-21a5c8283fc3","displayName":"QA 21a5c8283fc3","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-75202281-8101-42b4-9fd9-2223d7e129e8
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
Location: /v1/accounts/qa-21a5c8283fc3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2f322e35-31b5-4fc1-8d2a-584222859607","handle":"qa-21a5c8283fc3","displayName":"QA 21a5c8283fc3","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.768193125Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1ad16ea6-522f-4160-a673-3d942feb17bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ad16ea6-522f-4160-a673-3d942feb17bc
Content-Type: application/json

--- request body ---
{"handle":"qa-228fa972714a","password":"****"}

--- response: 200 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ad16ea6-522f-4160-a673-3d942feb17bc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fda9e722-3568-4442-8209-e6f3633fc385"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-604625d1-73d5-4c86-aafb-6089649885e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-604625d1-73d5-4c86-aafb-6089649885e2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-21a5c8283fc3","subject":"Many messages","message":"1"}

--- response: 201 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-604625d1-73d5-4c86-aafb-6089649885e2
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
Location: /v1/conversations/cnv_3055806b-30f0-4917-96f3-125ff8d44ffa
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_3055806b-30f0-4917-96f3-125ff8d44ffa","subject":"Many messages","status":"open","region":"eu","participants":["qa-228fa972714a","qa-21a5c8283fc3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.828154540Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_3055806b-30f0-4917-96f3-125ff8d44ffa/messages
correlation: qa-edc675d9-80f5-4c8c-913d-5e82bd7e551e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edc675d9-80f5-4c8c-913d-5e82bd7e551e
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 32 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-edc675d9-80f5-4c8c-913d-5e82bd7e551e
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

{"id":"msg_3334fe7e-029c-44f2-b83b-b0dc597a71c4","conversationId":"cnv_3055806b-30f0-4917-96f3-125ff8d44ffa","sender":"qa-228fa972714a","body":"2","createdAt":"2026-12-09T15:03:20.873297506Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_3055806b-30f0-4917-96f3-125ff8d44ffa/messages
correlation: qa-197c2c54-b70a-4438-a4e4-4d0af2686d42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-197c2c54-b70a-4438-a4e4-4d0af2686d42
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-197c2c54-b70a-4438-a4e4-4d0af2686d42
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

{"id":"msg_5869f6a5-8b89-43f1-a56a-3cd903868660","conversationId":"cnv_3055806b-30f0-4917-96f3-125ff8d44ffa","sender":"qa-228fa972714a","body":"3","createdAt":"2026-12-09T15:03:20.917832755Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_3055806b-30f0-4917-96f3-125ff8d44ffa/messages
correlation: qa-fa3e1f4d-a430-4bcc-8beb-826a3bdb0d65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa3e1f4d-a430-4bcc-8beb-826a3bdb0d65
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa3e1f4d-a430-4bcc-8beb-826a3bdb0d65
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

{"id":"msg_53f7c68c-c08b-437b-8a1e-c3a300bcec6f","conversationId":"cnv_3055806b-30f0-4917-96f3-125ff8d44ffa","sender":"qa-228fa972714a","body":"4","createdAt":"2026-12-09T15:03:20.933189616Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_3055806b-30f0-4917-96f3-125ff8d44ffa/messages
correlation: qa-b2c029bf-d840-496a-80e2-6bff55566cd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2c029bf-d840-496a-80e2-6bff55566cd6
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2c029bf-d840-496a-80e2-6bff55566cd6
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

{"id":"msg_9004437d-8e02-4ed2-97a5-0d71edd05e61","conversationId":"cnv_3055806b-30f0-4917-96f3-125ff8d44ffa","sender":"qa-228fa972714a","body":"5","createdAt":"2026-12-09T15:03:20.957001950Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-979b0a2f-f340-4e62-af92-0e788e8d192a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-979b0a2f-f340-4e62-af92-0e788e8d192a
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-979b0a2f-f340-4e62-af92-0e788e8d192a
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

{"balance":0,"currency":"credits","accountId":"acc_fda9e722-3568-4442-8209-e6f3633fc385"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_3055806b-30f0-4917-96f3-125ff8d44ffa/messages
correlation: qa-09e479ab-6ea5-46e2-893d-f855d471e260

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09e479ab-6ea5-46e2-893d-f855d471e260
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-09e479ab-6ea5-46e2-893d-f855d471e260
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_3055806b-30f0-4917-96f3-125ff8d44ffa/messages","correlationId":"qa-09e479ab-6ea5-46e2-893d-f855d471e260"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-48cd8d34-ee01-4aa3-8378-d80ecee21396

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48cd8d34-ee01-4aa3-8378-d80ecee21396
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-48cd8d34-ee01-4aa3-8378-d80ecee21396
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

{"items":[{"id":"led_c8a116db-82fa-4957-8aa5-7de5f3625415","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-09T15:03:20.737406391Z"},{"id":"led_6c351e6c-ae41-4099-a720-29592017973b","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_3055806b-30f0-4917-96f3-125ff8d44ffa","createdAt":"2026-12-09T15:03:20.828106890Z"},{"id":"led_0557213d-9451-4c35-b9db-f309ad14e289","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_3334fe7e-029c-44f2-b83b-b0dc597a71c4","createdAt":"2026-12-09T15:03:20.873254425Z"},{"id":"led_9ad36fbe-1383-4c14-81db-73023ba04f0f","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_5869f6a5-8b89-43f1-a56a-3cd903868660","createdAt":"2026-12-09T15:03:20.917792169Z"},{"id":"led_40557bf7-8e1a-454e-a66e-cd4b616da132","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_53f7c68c-c08b-437b-8a1e-c3a300bcec6f","createdAt":"2026-12-09T15:03:20.933143899Z"},{"id":"led_ba5c9fb4-37b7-48a6-be08-a8656fb1319b","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_9004437d-8e02-4ed2-97a5-0d71edd05e61","createdAt":"2026-12-09T15:03:20.956962827Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-a6a0a451-d891-4db9-9521-defe21cf601c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6a0a451-d891-4db9-9521-defe21cf601c
Content-Type: application/json

--- request body ---
{"handle":"qa-21a5c8283fc3","password":"****"}

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6a0a451-d891-4db9-9521-defe21cf601c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2f322e35-31b5-4fc1-8d2a-584222859607"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e66ca1f4-94b1-46db-ace5-e53fe9f64e06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e66ca1f4-94b1-46db-ace5-e53fe9f64e06
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e66ca1f4-94b1-46db-ace5-e53fe9f64e06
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
correlation: qa-00c1eae0-63a1-4ac0-a269-e275330d644f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00c1eae0-63a1-4ac0-a269-e275330d644f
Content-Type: application/json

--- request body ---
{"handle":"qa-21a5c8283fc3","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-00c1eae0-63a1-4ac0-a269-e275330d644f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-00c1eae0-63a1-4ac0-a269-e275330d644f"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d0120ef6-2285-4078-b87a-6c4f630da861

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0120ef6-2285-4078-b87a-6c4f630da861
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d0120ef6-2285-4078-b87a-6c4f630da861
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
correlation: qa-ab9504d3-225b-4621-ac72-85b8de20772d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab9504d3-225b-4621-ac72-85b8de20772d
Content-Type: application/json

--- request body ---
{"handle":"qa-228fa972714a","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ab9504d3-225b-4621-ac72-85b8de20772d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ab9504d3-225b-4621-ac72-85b8de20772d"}
```
