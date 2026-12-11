# Transcript: With no credits left, starting a conversation is a 402 and nothing is charged

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#startingAConversationWithNoCreditsIsA402` |
| Features | FEAT-LEDGER-02, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-f2d0a077-1d20-43b3-9143-b93b0767dcd2` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-01671c13-812d-49bb-bee3-677f1d0a3245` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-f0ae46f6-771c-489f-9daa-5d69db8ca21f` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-976624f2-5c85-48fe-86f5-527c6f873823` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 18 | `qa-9e5876d1-9a24-45dc-8e3d-578212021247` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 28 | `qa-f0bcc4d9-40cc-4278-8121-ee0a0ad4aa52` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 31 | `qa-ba46ca4e-fb52-46dd-8486-b960334527d0` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 29 | `qa-df166eb8-84e0-4eec-b5ec-7a2384b8cc8e` |
| 9 | `GET /v1/credits/balance` | 200 | 29 | `qa-041492dc-7576-45e9-97bf-8ac3ed30b4b5` |
| 10 | `POST /v1/conversations` | 402 | 10 | `qa-513eab73-d3c6-48bd-b2b7-1edfaee6d1fc` |
| 11 | `GET /v1/credits/ledger` | 200 | 11 | `qa-25e3cf7d-3599-4680-83b6-f4bab5def112` |
| 12 | `POST /v1/auth/token` | 200 | 24 | `qa-aaaa9c3c-c6c2-4de7-bda7-76932b5d857f` |
| 13 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-16887ca0-497c-453f-8638-f10699317bbf` |
| 14 | `POST /v1/auth/token` | 401 | 52 | `qa-536157b1-16e9-46f9-a63c-c807a3512031` |
| 15 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-697e5a68-4a94-4558-9cbe-942938b6a35b` |
| 16 | `POST /v1/auth/token` | 401 | 21 | `qa-f0587742-e4f6-441e-ab07-a70b769fbbe0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f2d0a077-1d20-43b3-9143-b93b0767dcd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2d0a077-1d20-43b3-9143-b93b0767dcd2
Content-Type: application/json

--- request body ---
{"handle":"qa-6fa5cd1c7b5e","displayName":"QA 6fa5cd1c7b5e","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2d0a077-1d20-43b3-9143-b93b0767dcd2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 6
Location: /v1/accounts/qa-6fa5cd1c7b5e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_51084b43-ec2f-4f9b-b2cc-e98bbbe8ea49","handle":"qa-6fa5cd1c7b5e","displayName":"QA 6fa5cd1c7b5e","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.648129853Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-01671c13-812d-49bb-bee3-677f1d0a3245

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01671c13-812d-49bb-bee3-677f1d0a3245
Content-Type: application/json

--- request body ---
{"handle":"qa-da13a87516b0","displayName":"QA da13a87516b0","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-01671c13-812d-49bb-bee3-677f1d0a3245
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 6
Location: /v1/accounts/qa-da13a87516b0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_685512ca-658d-43b9-9d98-74f65f240d09","handle":"qa-da13a87516b0","displayName":"QA da13a87516b0","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.710173557Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f0ae46f6-771c-489f-9daa-5d69db8ca21f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0ae46f6-771c-489f-9daa-5d69db8ca21f
Content-Type: application/json

--- request body ---
{"handle":"qa-6fa5cd1c7b5e","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0ae46f6-771c-489f-9daa-5d69db8ca21f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_51084b43-ec2f-4f9b-b2cc-e98bbbe8ea49"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-976624f2-5c85-48fe-86f5-527c6f873823

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-976624f2-5c85-48fe-86f5-527c6f873823
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-da13a87516b0","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-976624f2-5c85-48fe-86f5-527c6f873823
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
Location: /v1/conversations/cnv_7009c475-040d-4c11-9c83-6d7fe0e131b5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7009c475-040d-4c11-9c83-6d7fe0e131b5","subject":"Error contract","status":"open","region":"eu","participants":["qa-6fa5cd1c7b5e","qa-da13a87516b0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:55.801514820Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_7009c475-040d-4c11-9c83-6d7fe0e131b5/messages
correlation: qa-9e5876d1-9a24-45dc-8e3d-578212021247

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e5876d1-9a24-45dc-8e3d-578212021247
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e5876d1-9a24-45dc-8e3d-578212021247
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

{"id":"msg_5cfd8ba0-b72a-4008-92bb-ecc10456b7bc","conversationId":"cnv_7009c475-040d-4c11-9c83-6d7fe0e131b5","sender":"qa-6fa5cd1c7b5e","body":"2","createdAt":"2026-12-04T03:19:55.845755653Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_7009c475-040d-4c11-9c83-6d7fe0e131b5/messages
correlation: qa-f0bcc4d9-40cc-4278-8121-ee0a0ad4aa52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0bcc4d9-40cc-4278-8121-ee0a0ad4aa52
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0bcc4d9-40cc-4278-8121-ee0a0ad4aa52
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

{"id":"msg_dd855d14-5dd2-4ca6-99b3-52dc9dd10b57","conversationId":"cnv_7009c475-040d-4c11-9c83-6d7fe0e131b5","sender":"qa-6fa5cd1c7b5e","body":"3","createdAt":"2026-12-04T03:19:55.895319261Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_7009c475-040d-4c11-9c83-6d7fe0e131b5/messages
correlation: qa-ba46ca4e-fb52-46dd-8486-b960334527d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba46ca4e-fb52-46dd-8486-b960334527d0
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba46ca4e-fb52-46dd-8486-b960334527d0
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

{"id":"msg_a2b2de14-6865-4ee6-9f74-fc82ed7d33c7","conversationId":"cnv_7009c475-040d-4c11-9c83-6d7fe0e131b5","sender":"qa-6fa5cd1c7b5e","body":"4","createdAt":"2026-12-04T03:19:55.944072388Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_7009c475-040d-4c11-9c83-6d7fe0e131b5/messages
correlation: qa-df166eb8-84e0-4eec-b5ec-7a2384b8cc8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df166eb8-84e0-4eec-b5ec-7a2384b8cc8e
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-df166eb8-84e0-4eec-b5ec-7a2384b8cc8e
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

{"id":"msg_806c0f47-f386-4a9a-a675-bb04aaf0a3c7","conversationId":"cnv_7009c475-040d-4c11-9c83-6d7fe0e131b5","sender":"qa-6fa5cd1c7b5e","body":"5","createdAt":"2026-12-04T03:19:55.985912349Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-041492dc-7576-45e9-97bf-8ac3ed30b4b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-041492dc-7576-45e9-97bf-8ac3ed30b4b5
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-041492dc-7576-45e9-97bf-8ac3ed30b4b5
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

{"balance":0,"currency":"credits","accountId":"acc_51084b43-ec2f-4f9b-b2cc-e98bbbe8ea49"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-513eab73-d3c6-48bd-b2b7-1edfaee6d1fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-513eab73-d3c6-48bd-b2b7-1edfaee6d1fc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-da13a87516b0","subject":"One more","message":"Hi"}

--- response: 402 in 10 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-513eab73-d3c6-48bd-b2b7-1edfaee6d1fc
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
Content-Length: 270

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-513eab73-d3c6-48bd-b2b7-1edfaee6d1fc"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-25e3cf7d-3599-4680-83b6-f4bab5def112

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25e3cf7d-3599-4680-83b6-f4bab5def112
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-25e3cf7d-3599-4680-83b6-f4bab5def112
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

{"items":[{"id":"led_9389348b-9eb7-4cd6-9578-a4d55f27e16f","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-04T03:19:55.648160370Z"},{"id":"led_b5dd9a48-85b2-4b3b-87df-dd5ed9bf5f74","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_7009c475-040d-4c11-9c83-6d7fe0e131b5","createdAt":"2026-12-04T03:19:55.801503269Z"},{"id":"led_ed953c5e-aa3c-4c87-b5cd-9467f5d94e3b","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_5cfd8ba0-b72a-4008-92bb-ecc10456b7bc","createdAt":"2026-12-04T03:19:55.845750644Z"},{"id":"led_e824f24f-4e0e-4044-9a7c-11b0342e4f66","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_dd855d14-5dd2-4ca6-99b3-52dc9dd10b57","createdAt":"2026-12-04T03:19:55.895307549Z"},{"id":"led_51a51531-a7c7-424e-8349-d9d0bb6fc604","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_a2b2de14-6865-4ee6-9f74-fc82ed7d33c7","createdAt":"2026-12-04T03:19:55.944056749Z"},{"id":"led_ebf561f5-d38b-4def-afae-7eb3d745fdaa","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_806c0f47-f386-4a9a-a675-bb04aaf0a3c7","createdAt":"2026-12-04T03:19:55.985904004Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-aaaa9c3c-c6c2-4de7-bda7-76932b5d857f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aaaa9c3c-c6c2-4de7-bda7-76932b5d857f
Content-Type: application/json

--- request body ---
{"handle":"qa-da13a87516b0","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-aaaa9c3c-c6c2-4de7-bda7-76932b5d857f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_685512ca-658d-43b9-9d98-74f65f240d09"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-16887ca0-497c-453f-8638-f10699317bbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16887ca0-497c-453f-8638-f10699317bbf
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-16887ca0-497c-453f-8638-f10699317bbf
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
correlation: qa-536157b1-16e9-46f9-a63c-c807a3512031

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-536157b1-16e9-46f9-a63c-c807a3512031
Content-Type: application/json

--- request body ---
{"handle":"qa-da13a87516b0","password":"****"}

--- response: 401 in 52 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-536157b1-16e9-46f9-a63c-c807a3512031
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-536157b1-16e9-46f9-a63c-c807a3512031"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-697e5a68-4a94-4558-9cbe-942938b6a35b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-697e5a68-4a94-4558-9cbe-942938b6a35b
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-697e5a68-4a94-4558-9cbe-942938b6a35b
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
correlation: qa-f0587742-e4f6-441e-ab07-a70b769fbbe0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0587742-e4f6-441e-ab07-a70b769fbbe0
Content-Type: application/json

--- request body ---
{"handle":"qa-6fa5cd1c7b5e","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0587742-e4f6-441e-ab07-a70b769fbbe0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f0587742-e4f6-441e-ab07-a70b769fbbe0"}
```
