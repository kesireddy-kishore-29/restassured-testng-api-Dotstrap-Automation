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
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-2504308b-1f7b-4472-ace1-b25b451b3c30` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-26fd898c-88f5-476c-a3bb-ff04b3d887cc` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-ec5aded7-0284-4f76-97f9-a8344648d4e5` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-ee87023e-c97a-4c57-a2c5-ba30352899db` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 29 | `qa-dad9528c-f392-430a-b628-4b93b10cefb7` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 17 | `qa-86e8908b-a2a4-4574-8778-161e128754dd` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-7873da83-e896-4f9f-bf39-e27f748fb6cc` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 15 | `qa-932c90a1-0e93-452e-ad44-cd8c8e5764d8` |
| 9 | `GET /v1/credits/balance` | 200 | 5 | `qa-6e977122-6120-44f5-8fa3-8281665a0f05` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 10 | `qa-3ce33746-9e72-4336-80c5-e769e17abffa` |
| 11 | `GET /v1/credits/ledger` | 200 | 15 | `qa-592e32ee-f0aa-4ae5-b06b-2c1a830efdec` |
| 12 | `POST /v1/auth/token` | 200 | 9 | `qa-a85288b0-cd7a-4dbc-a819-2a347bebcdf8` |
| 13 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-9d497c5b-8894-4a93-860b-1d806b3973b4` |
| 14 | `POST /v1/auth/token` | 401 | 6 | `qa-80f0b083-d892-4ef0-9f74-27935280b3f1` |
| 15 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-ca60c10a-61d2-47cb-b9d2-56fe27ca4e35` |
| 16 | `POST /v1/auth/token` | 401 | 7 | `qa-667e4be0-d381-458a-93d9-c38da74aea79` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2504308b-1f7b-4472-ace1-b25b451b3c30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2504308b-1f7b-4472-ace1-b25b451b3c30
Content-Type: application/json

--- request body ---
{"handle":"qa-59c5d37563e8","displayName":"QA 59c5d37563e8","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-2504308b-1f7b-4472-ace1-b25b451b3c30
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
Location: /v1/accounts/qa-59c5d37563e8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9dec56ef-b8e8-4adc-98bd-9294e8e934ce","handle":"qa-59c5d37563e8","displayName":"QA 59c5d37563e8","region":"eu","role":"user","createdAt":"2026-12-05T10:53:53.576519635Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-26fd898c-88f5-476c-a3bb-ff04b3d887cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26fd898c-88f5-476c-a3bb-ff04b3d887cc
Content-Type: application/json

--- request body ---
{"handle":"qa-ba6ca4b1e930","displayName":"QA ba6ca4b1e930","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-26fd898c-88f5-476c-a3bb-ff04b3d887cc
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
Location: /v1/accounts/qa-ba6ca4b1e930
X-Served-Region: eu
Content-Length: 181

{"id":"acc_add56fb9-6bfb-4100-a3e4-3de60c41aeb4","handle":"qa-ba6ca4b1e930","displayName":"QA ba6ca4b1e930","region":"eu","role":"user","createdAt":"2026-12-05T10:53:53.602699511Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ec5aded7-0284-4f76-97f9-a8344648d4e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec5aded7-0284-4f76-97f9-a8344648d4e5
Content-Type: application/json

--- request body ---
{"handle":"qa-59c5d37563e8","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec5aded7-0284-4f76-97f9-a8344648d4e5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9dec56ef-b8e8-4adc-98bd-9294e8e934ce"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ee87023e-c97a-4c57-a2c5-ba30352899db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee87023e-c97a-4c57-a2c5-ba30352899db
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ba6ca4b1e930","subject":"Many messages","message":"1"}

--- response: 201 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee87023e-c97a-4c57-a2c5-ba30352899db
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
Location: /v1/conversations/cnv_6fb6fba7-47ac-4d18-9eca-5d24ebdea67f
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_6fb6fba7-47ac-4d18-9eca-5d24ebdea67f","subject":"Many messages","status":"open","region":"eu","participants":["qa-59c5d37563e8","qa-ba6ca4b1e930"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:53.661422826Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_6fb6fba7-47ac-4d18-9eca-5d24ebdea67f/messages
correlation: qa-dad9528c-f392-430a-b628-4b93b10cefb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dad9528c-f392-430a-b628-4b93b10cefb7
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 29 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-dad9528c-f392-430a-b628-4b93b10cefb7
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

{"id":"msg_e80f032a-7907-40c4-90a3-330fdfdf5dcf","conversationId":"cnv_6fb6fba7-47ac-4d18-9eca-5d24ebdea67f","sender":"qa-59c5d37563e8","body":"2","createdAt":"2026-12-05T10:53:53.686176916Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_6fb6fba7-47ac-4d18-9eca-5d24ebdea67f/messages
correlation: qa-86e8908b-a2a4-4574-8778-161e128754dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86e8908b-a2a4-4574-8778-161e128754dd
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-86e8908b-a2a4-4574-8778-161e128754dd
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

{"id":"msg_aafb27f0-527c-4700-a1c9-1ebfa293ef2b","conversationId":"cnv_6fb6fba7-47ac-4d18-9eca-5d24ebdea67f","sender":"qa-59c5d37563e8","body":"3","createdAt":"2026-12-05T10:53:53.729974637Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_6fb6fba7-47ac-4d18-9eca-5d24ebdea67f/messages
correlation: qa-7873da83-e896-4f9f-bf39-e27f748fb6cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7873da83-e896-4f9f-bf39-e27f748fb6cc
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-7873da83-e896-4f9f-bf39-e27f748fb6cc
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

{"id":"msg_1e7f7aaa-5321-4fc3-866a-e988ee7d1472","conversationId":"cnv_6fb6fba7-47ac-4d18-9eca-5d24ebdea67f","sender":"qa-59c5d37563e8","body":"4","createdAt":"2026-12-05T10:53:53.758429518Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_6fb6fba7-47ac-4d18-9eca-5d24ebdea67f/messages
correlation: qa-932c90a1-0e93-452e-ad44-cd8c8e5764d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-932c90a1-0e93-452e-ad44-cd8c8e5764d8
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-932c90a1-0e93-452e-ad44-cd8c8e5764d8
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

{"id":"msg_da8fa521-6bfa-4f6f-9ea7-a9e29166a35c","conversationId":"cnv_6fb6fba7-47ac-4d18-9eca-5d24ebdea67f","sender":"qa-59c5d37563e8","body":"5","createdAt":"2026-12-05T10:53:53.781628879Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-6e977122-6120-44f5-8fa3-8281665a0f05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e977122-6120-44f5-8fa3-8281665a0f05
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e977122-6120-44f5-8fa3-8281665a0f05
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

{"balance":0,"currency":"credits","accountId":"acc_9dec56ef-b8e8-4adc-98bd-9294e8e934ce"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_6fb6fba7-47ac-4d18-9eca-5d24ebdea67f/messages
correlation: qa-3ce33746-9e72-4336-80c5-e769e17abffa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ce33746-9e72-4336-80c5-e769e17abffa
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ce33746-9e72-4336-80c5-e769e17abffa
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_6fb6fba7-47ac-4d18-9eca-5d24ebdea67f/messages","correlationId":"qa-3ce33746-9e72-4336-80c5-e769e17abffa"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-592e32ee-f0aa-4ae5-b06b-2c1a830efdec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-592e32ee-f0aa-4ae5-b06b-2c1a830efdec
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-592e32ee-f0aa-4ae5-b06b-2c1a830efdec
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

{"items":[{"id":"led_80013df1-de66-4257-8024-88e22bc76797","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-05T10:53:53.576533090Z"},{"id":"led_f8ef0358-08ed-4b6d-87f4-5545f44f8529","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_6fb6fba7-47ac-4d18-9eca-5d24ebdea67f","createdAt":"2026-12-05T10:53:53.661381158Z"},{"id":"led_897a9f68-5a21-420f-8dc4-b32591f9dd60","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_e80f032a-7907-40c4-90a3-330fdfdf5dcf","createdAt":"2026-12-05T10:53:53.686128896Z"},{"id":"led_a2b4a0de-34c9-4ad4-85ba-f25c4012b69f","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_aafb27f0-527c-4700-a1c9-1ebfa293ef2b","createdAt":"2026-12-05T10:53:53.729898434Z"},{"id":"led_a73150c7-2661-4597-a87e-370241717f43","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_1e7f7aaa-5321-4fc3-866a-e988ee7d1472","createdAt":"2026-12-05T10:53:53.758379343Z"},{"id":"led_c6147276-2a02-4dbf-bf7c-3c7d9bd510d4","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_da8fa521-6bfa-4f6f-9ea7-a9e29166a35c","createdAt":"2026-12-05T10:53:53.781589474Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-a85288b0-cd7a-4dbc-a819-2a347bebcdf8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a85288b0-cd7a-4dbc-a819-2a347bebcdf8
Content-Type: application/json

--- request body ---
{"handle":"qa-ba6ca4b1e930","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-a85288b0-cd7a-4dbc-a819-2a347bebcdf8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_add56fb9-6bfb-4100-a3e4-3de60c41aeb4"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9d497c5b-8894-4a93-860b-1d806b3973b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d497c5b-8894-4a93-860b-1d806b3973b4
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9d497c5b-8894-4a93-860b-1d806b3973b4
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
correlation: qa-80f0b083-d892-4ef0-9f74-27935280b3f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80f0b083-d892-4ef0-9f74-27935280b3f1
Content-Type: application/json

--- request body ---
{"handle":"qa-ba6ca4b1e930","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80f0b083-d892-4ef0-9f74-27935280b3f1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80f0b083-d892-4ef0-9f74-27935280b3f1"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ca60c10a-61d2-47cb-b9d2-56fe27ca4e35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca60c10a-61d2-47cb-b9d2-56fe27ca4e35
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ca60c10a-61d2-47cb-b9d2-56fe27ca4e35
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
correlation: qa-667e4be0-d381-458a-93d9-c38da74aea79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-667e4be0-d381-458a-93d9-c38da74aea79
Content-Type: application/json

--- request body ---
{"handle":"qa-59c5d37563e8","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-667e4be0-d381-458a-93d9-c38da74aea79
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-667e4be0-d381-458a-93d9-c38da74aea79"}
```
