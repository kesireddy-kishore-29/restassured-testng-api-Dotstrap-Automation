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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-91df3d8a-32c6-49ea-ad2b-88e6139c4185` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-dfedd1cc-80a3-4072-9f22-d36fe0f44df4` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-e1f30fc2-bdcc-4b8b-9e06-f3630afd3d1b` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-d17e96ea-f0e9-4d29-84f6-f35c973bc9d8` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 23 | `qa-c46575b0-64c8-4430-a53e-029eeeab9cfc` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-8c19e668-f798-4e74-b863-e757f021f002` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-fba6a2e8-2f93-4d90-bbbb-ac88907237cd` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-546a736c-3289-486b-87e8-01d69c952d46` |
| 9 | `GET /v1/credits/balance` | 200 | 11 | `qa-88107b79-6832-4703-b108-1f21290e487f` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 7 | `qa-0627a3c7-b2c6-4847-9f3a-8ce923a3e3e6` |
| 11 | `GET /v1/credits/ledger` | 200 | 11 | `qa-0a666ea1-adce-48e4-a868-5829655cc9b2` |
| 12 | `POST /v1/auth/token` | 200 | 10 | `qa-bf2f4ad7-d4f4-4f11-9580-4da3c6dcc8d8` |
| 13 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-33f97c95-0554-40df-92a7-8812112dd083` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-b5ae8fd0-76dc-4b0a-ab61-3c67a6defd12` |
| 15 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-0b22d499-aaac-4089-9ac1-87766c5c456f` |
| 16 | `POST /v1/auth/token` | 401 | 7 | `qa-82a3e40c-62c3-42e5-ae1b-216276a60a2a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-91df3d8a-32c6-49ea-ad2b-88e6139c4185

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91df3d8a-32c6-49ea-ad2b-88e6139c4185
Content-Type: application/json

--- request body ---
{"handle":"qa-b5a2590dbe09","displayName":"QA b5a2590dbe09","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-91df3d8a-32c6-49ea-ad2b-88e6139c4185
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
Location: /v1/accounts/qa-b5a2590dbe09
X-Served-Region: eu
Content-Length: 181

{"id":"acc_30998095-f342-4180-956a-e13d5282080f","handle":"qa-b5a2590dbe09","displayName":"QA b5a2590dbe09","region":"eu","role":"user","createdAt":"2026-12-15T21:50:26.893107488Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dfedd1cc-80a3-4072-9f22-d36fe0f44df4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfedd1cc-80a3-4072-9f22-d36fe0f44df4
Content-Type: application/json

--- request body ---
{"handle":"qa-d1fcc7c1bb49","displayName":"QA d1fcc7c1bb49","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-dfedd1cc-80a3-4072-9f22-d36fe0f44df4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Location: /v1/accounts/qa-d1fcc7c1bb49
X-Served-Region: eu
Content-Length: 181

{"id":"acc_af468128-b243-4fd1-82e8-b388cc3df4c8","handle":"qa-d1fcc7c1bb49","displayName":"QA d1fcc7c1bb49","region":"eu","role":"user","createdAt":"2026-12-15T21:50:26.920591810Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e1f30fc2-bdcc-4b8b-9e06-f3630afd3d1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1f30fc2-bdcc-4b8b-9e06-f3630afd3d1b
Content-Type: application/json

--- request body ---
{"handle":"qa-b5a2590dbe09","password":"****"}

--- response: 200 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1f30fc2-bdcc-4b8b-9e06-f3630afd3d1b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_30998095-f342-4180-956a-e13d5282080f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d17e96ea-f0e9-4d29-84f6-f35c973bc9d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d17e96ea-f0e9-4d29-84f6-f35c973bc9d8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d1fcc7c1bb49","subject":"Many messages","message":"1"}

--- response: 201 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-d17e96ea-f0e9-4d29-84f6-f35c973bc9d8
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
Location: /v1/conversations/cnv_7cfc5afd-d513-4275-9bf3-969f13056e3a
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_7cfc5afd-d513-4275-9bf3-969f13056e3a","subject":"Many messages","status":"open","region":"eu","participants":["qa-b5a2590dbe09","qa-d1fcc7c1bb49"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:26.981464474Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_7cfc5afd-d513-4275-9bf3-969f13056e3a/messages
correlation: qa-c46575b0-64c8-4430-a53e-029eeeab9cfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c46575b0-64c8-4430-a53e-029eeeab9cfc
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-c46575b0-64c8-4430-a53e-029eeeab9cfc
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

{"id":"msg_ca49ab6c-9a1e-4a75-9e3d-6270344a2b4f","conversationId":"cnv_7cfc5afd-d513-4275-9bf3-969f13056e3a","sender":"qa-b5a2590dbe09","body":"2","createdAt":"2026-12-15T21:50:27.023959675Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_7cfc5afd-d513-4275-9bf3-969f13056e3a/messages
correlation: qa-8c19e668-f798-4e74-b863-e757f021f002

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c19e668-f798-4e74-b863-e757f021f002
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c19e668-f798-4e74-b863-e757f021f002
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

{"id":"msg_62eb38a5-e1ef-40b1-8053-4fc49b9b7bff","conversationId":"cnv_7cfc5afd-d513-4275-9bf3-969f13056e3a","sender":"qa-b5a2590dbe09","body":"3","createdAt":"2026-12-15T21:50:27.060657328Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_7cfc5afd-d513-4275-9bf3-969f13056e3a/messages
correlation: qa-fba6a2e8-2f93-4d90-bbbb-ac88907237cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fba6a2e8-2f93-4d90-bbbb-ac88907237cd
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-fba6a2e8-2f93-4d90-bbbb-ac88907237cd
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

{"id":"msg_d0c6cc0b-3f5a-4c50-b016-1ac88cd7e21d","conversationId":"cnv_7cfc5afd-d513-4275-9bf3-969f13056e3a","sender":"qa-b5a2590dbe09","body":"4","createdAt":"2026-12-15T21:50:27.080857731Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_7cfc5afd-d513-4275-9bf3-969f13056e3a/messages
correlation: qa-546a736c-3289-486b-87e8-01d69c952d46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-546a736c-3289-486b-87e8-01d69c952d46
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-546a736c-3289-486b-87e8-01d69c952d46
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

{"id":"msg_7c24fd18-977a-48fb-9439-709cff09e5e2","conversationId":"cnv_7cfc5afd-d513-4275-9bf3-969f13056e3a","sender":"qa-b5a2590dbe09","body":"5","createdAt":"2026-12-15T21:50:27.102439692Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-88107b79-6832-4703-b108-1f21290e487f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88107b79-6832-4703-b108-1f21290e487f
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-88107b79-6832-4703-b108-1f21290e487f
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

{"balance":0,"currency":"credits","accountId":"acc_30998095-f342-4180-956a-e13d5282080f"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_7cfc5afd-d513-4275-9bf3-969f13056e3a/messages
correlation: qa-0627a3c7-b2c6-4847-9f3a-8ce923a3e3e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0627a3c7-b2c6-4847-9f3a-8ce923a3e3e6
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0627a3c7-b2c6-4847-9f3a-8ce923a3e3e6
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_7cfc5afd-d513-4275-9bf3-969f13056e3a/messages","correlationId":"qa-0627a3c7-b2c6-4847-9f3a-8ce923a3e3e6"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-0a666ea1-adce-48e4-a868-5829655cc9b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a666ea1-adce-48e4-a868-5829655cc9b2
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a666ea1-adce-48e4-a868-5829655cc9b2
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

{"items":[{"id":"led_9b80eb8c-756e-45fb-b27c-bf0d8d2f9ad0","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-15T21:50:26.893121489Z"},{"id":"led_f418ed35-7837-4158-a6b8-e454ea80d4b9","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_7cfc5afd-d513-4275-9bf3-969f13056e3a","createdAt":"2026-12-15T21:50:26.981425996Z"},{"id":"led_0828d44c-cafd-4726-85a7-a87274639d4c","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_ca49ab6c-9a1e-4a75-9e3d-6270344a2b4f","createdAt":"2026-12-15T21:50:27.023899955Z"},{"id":"led_cb5d70d7-95c9-413f-9b1d-740f924a7e4d","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_62eb38a5-e1ef-40b1-8053-4fc49b9b7bff","createdAt":"2026-12-15T21:50:27.060621804Z"},{"id":"led_bc2a5529-0e7b-4516-91d9-5fa75ad1d609","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_d0c6cc0b-3f5a-4c50-b016-1ac88cd7e21d","createdAt":"2026-12-15T21:50:27.080814145Z"},{"id":"led_9f0d6ce4-0207-46a8-8766-e9c50a4ad693","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_7c24fd18-977a-48fb-9439-709cff09e5e2","createdAt":"2026-12-15T21:50:27.102403006Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-bf2f4ad7-d4f4-4f11-9580-4da3c6dcc8d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf2f4ad7-d4f4-4f11-9580-4da3c6dcc8d8
Content-Type: application/json

--- request body ---
{"handle":"qa-d1fcc7c1bb49","password":"****"}

--- response: 200 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf2f4ad7-d4f4-4f11-9580-4da3c6dcc8d8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_af468128-b243-4fd1-82e8-b388cc3df4c8"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-33f97c95-0554-40df-92a7-8812112dd083

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33f97c95-0554-40df-92a7-8812112dd083
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-33f97c95-0554-40df-92a7-8812112dd083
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
correlation: qa-b5ae8fd0-76dc-4b0a-ab61-3c67a6defd12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5ae8fd0-76dc-4b0a-ab61-3c67a6defd12
Content-Type: application/json

--- request body ---
{"handle":"qa-d1fcc7c1bb49","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5ae8fd0-76dc-4b0a-ab61-3c67a6defd12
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b5ae8fd0-76dc-4b0a-ab61-3c67a6defd12"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0b22d499-aaac-4089-9ac1-87766c5c456f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b22d499-aaac-4089-9ac1-87766c5c456f
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0b22d499-aaac-4089-9ac1-87766c5c456f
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
correlation: qa-82a3e40c-62c3-42e5-ae1b-216276a60a2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82a3e40c-62c3-42e5-ae1b-216276a60a2a
Content-Type: application/json

--- request body ---
{"handle":"qa-b5a2590dbe09","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82a3e40c-62c3-42e5-ae1b-216276a60a2a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-82a3e40c-62c3-42e5-ae1b-216276a60a2a"}
```
