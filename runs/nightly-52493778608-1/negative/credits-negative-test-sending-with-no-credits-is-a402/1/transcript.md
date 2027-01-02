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
| 1 | `POST /v1/accounts` | 201 | 482 | `qa-b50a5b41-d35f-4347-bc91-c2506fbca41e` |
| 2 | `POST /v1/accounts` | 201 | 93 | `qa-36bdf180-1c6d-496c-97d0-f88452fff06b` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-10e44688-4b53-42ba-ab7f-7dfed011e911` |
| 4 | `POST /v1/conversations` | 201 | 44 | `qa-710fdbad-fa1e-4ec3-84be-890774ec7120` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 54 | `qa-c09b0d2c-022a-454a-a731-746b8ee7b1e8` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 24 | `qa-184c7f86-4c8a-4ea5-a0d5-b1e112d42aa2` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 34 | `qa-5d647dae-48c2-41e0-8751-5edf2bd58a20` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 23 | `qa-a453c29b-ca05-4119-8889-1d9acee72640` |
| 9 | `GET /v1/credits/balance` | 200 | 15 | `qa-46ac7184-1f6b-45dd-ab5c-cc9c9221e3c3` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 19 | `qa-c3bb5acf-9ba4-476d-a17e-6e076bc7bda3` |
| 11 | `GET /v1/credits/ledger` | 200 | 24 | `qa-fa1a5ae1-5517-42d8-900f-cb0a3f96aeb8` |
| 12 | `POST /v1/auth/token` | 200 | 39 | `qa-00b56457-c4ab-4505-bcb8-6fac2dadfb0d` |
| 13 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-4064cac8-ba36-442b-89e7-e5ca7ad9d257` |
| 14 | `POST /v1/auth/token` | 401 | 11 | `qa-7d496802-4ee6-4c16-a4f4-de1099f59722` |
| 15 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-cc6a11c6-6aa3-42de-94bc-daf81f6ad1f7` |
| 16 | `POST /v1/auth/token` | 401 | 6 | `qa-00c7568e-c634-4f7b-875e-357792fb9f77` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b50a5b41-d35f-4347-bc91-c2506fbca41e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b50a5b41-d35f-4347-bc91-c2506fbca41e
Content-Type: application/json

--- request body ---
{"handle":"qa-5dce03a2df1c","displayName":"QA 5dce03a2df1c","password":"****","region":"eu"}

--- response: 201 in 482 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b50a5b41-d35f-4347-bc91-c2506fbca41e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-5dce03a2df1c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_abc7f84c-e8e0-4ab6-ab8e-dede1952459f","handle":"qa-5dce03a2df1c","displayName":"QA 5dce03a2df1c","region":"eu","role":"user","createdAt":"2026-12-29T09:44:18.270436858Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-36bdf180-1c6d-496c-97d0-f88452fff06b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36bdf180-1c6d-496c-97d0-f88452fff06b
Content-Type: application/json

--- request body ---
{"handle":"qa-ba6845caca41","displayName":"QA ba6845caca41","password":"****","region":"eu"}

--- response: 201 in 93 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-36bdf180-1c6d-496c-97d0-f88452fff06b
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
Location: /v1/accounts/qa-ba6845caca41
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ce0295b4-89fa-4f6c-b258-42053398ee05","handle":"qa-ba6845caca41","displayName":"QA ba6845caca41","region":"eu","role":"user","createdAt":"2026-12-29T09:44:18.757239064Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-10e44688-4b53-42ba-ab7f-7dfed011e911

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10e44688-4b53-42ba-ab7f-7dfed011e911
Content-Type: application/json

--- request body ---
{"handle":"qa-5dce03a2df1c","password":"****"}

--- response: 200 in 41 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-10e44688-4b53-42ba-ab7f-7dfed011e911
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abc7f84c-e8e0-4ab6-ab8e-dede1952459f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-710fdbad-fa1e-4ec3-84be-890774ec7120

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-710fdbad-fa1e-4ec3-84be-890774ec7120
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ba6845caca41","subject":"Many messages","message":"1"}

--- response: 201 in 44 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-710fdbad-fa1e-4ec3-84be-890774ec7120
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
Location: /v1/conversations/cnv_d6703261-96f9-4999-b4ca-0cd6c774abf8
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_d6703261-96f9-4999-b4ca-0cd6c774abf8","subject":"Many messages","status":"open","region":"eu","participants":["qa-5dce03a2df1c","qa-ba6845caca41"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:18.911950045Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_d6703261-96f9-4999-b4ca-0cd6c774abf8/messages
correlation: qa-c09b0d2c-022a-454a-a731-746b8ee7b1e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c09b0d2c-022a-454a-a731-746b8ee7b1e8
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 54 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c09b0d2c-022a-454a-a731-746b8ee7b1e8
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

{"id":"msg_37d3c093-a25d-4313-aa42-4946212c4f0d","conversationId":"cnv_d6703261-96f9-4999-b4ca-0cd6c774abf8","sender":"qa-5dce03a2df1c","body":"2","createdAt":"2026-12-29T09:44:19.028415713Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_d6703261-96f9-4999-b4ca-0cd6c774abf8/messages
correlation: qa-184c7f86-4c8a-4ea5-a0d5-b1e112d42aa2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-184c7f86-4c8a-4ea5-a0d5-b1e112d42aa2
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-184c7f86-4c8a-4ea5-a0d5-b1e112d42aa2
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

{"id":"msg_aca2b3f1-bd9b-4721-a7e5-5be92e0a6203","conversationId":"cnv_d6703261-96f9-4999-b4ca-0cd6c774abf8","sender":"qa-5dce03a2df1c","body":"3","createdAt":"2026-12-29T09:44:19.095335007Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_d6703261-96f9-4999-b4ca-0cd6c774abf8/messages
correlation: qa-5d647dae-48c2-41e0-8751-5edf2bd58a20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d647dae-48c2-41e0-8751-5edf2bd58a20
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 34 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d647dae-48c2-41e0-8751-5edf2bd58a20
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

{"id":"msg_b08907cd-036f-407c-8419-d5e6ab601ac5","conversationId":"cnv_d6703261-96f9-4999-b4ca-0cd6c774abf8","sender":"qa-5dce03a2df1c","body":"4","createdAt":"2026-12-29T09:44:19.159944019Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_d6703261-96f9-4999-b4ca-0cd6c774abf8/messages
correlation: qa-a453c29b-ca05-4119-8889-1d9acee72640

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a453c29b-ca05-4119-8889-1d9acee72640
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a453c29b-ca05-4119-8889-1d9acee72640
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

{"id":"msg_4b8bd7d0-6be4-4a14-b5a7-09be65ed0451","conversationId":"cnv_d6703261-96f9-4999-b4ca-0cd6c774abf8","sender":"qa-5dce03a2df1c","body":"5","createdAt":"2026-12-29T09:44:19.202540098Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-46ac7184-1f6b-45dd-ab5c-cc9c9221e3c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46ac7184-1f6b-45dd-ab5c-cc9c9221e3c3
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-46ac7184-1f6b-45dd-ab5c-cc9c9221e3c3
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

{"balance":0,"currency":"credits","accountId":"acc_abc7f84c-e8e0-4ab6-ab8e-dede1952459f"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_d6703261-96f9-4999-b4ca-0cd6c774abf8/messages
correlation: qa-c3bb5acf-9ba4-476d-a17e-6e076bc7bda3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3bb5acf-9ba4-476d-a17e-6e076bc7bda3
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c3bb5acf-9ba4-476d-a17e-6e076bc7bda3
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_d6703261-96f9-4999-b4ca-0cd6c774abf8/messages","correlationId":"qa-c3bb5acf-9ba4-476d-a17e-6e076bc7bda3"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-fa1a5ae1-5517-42d8-900f-cb0a3f96aeb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa1a5ae1-5517-42d8-900f-cb0a3f96aeb8
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa1a5ae1-5517-42d8-900f-cb0a3f96aeb8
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

{"items":[{"id":"led_0c7fe558-759e-41ad-9815-7610757d7682","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-29T09:44:18.270450263Z"},{"id":"led_be096b5e-c79f-4c29-823e-a58c36bc624e","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_d6703261-96f9-4999-b4ca-0cd6c774abf8","createdAt":"2026-12-29T09:44:18.911449669Z"},{"id":"led_3a4a8295-397f-4b71-b486-ec4309e6d4e1","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_37d3c093-a25d-4313-aa42-4946212c4f0d","createdAt":"2026-12-29T09:44:19.028360239Z"},{"id":"led_dbc8f476-a70a-4e77-9106-2900fc903726","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_aca2b3f1-bd9b-4721-a7e5-5be92e0a6203","createdAt":"2026-12-29T09:44:19.095317354Z"},{"id":"led_9a284843-db89-4509-9c3d-da1ad4cd148b","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_b08907cd-036f-407c-8419-d5e6ab601ac5","createdAt":"2026-12-29T09:44:19.159907741Z"},{"id":"led_263f016d-190e-44cc-9604-9be9fb861d09","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_4b8bd7d0-6be4-4a14-b5a7-09be65ed0451","createdAt":"2026-12-29T09:44:19.202497218Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-00b56457-c4ab-4505-bcb8-6fac2dadfb0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00b56457-c4ab-4505-bcb8-6fac2dadfb0d
Content-Type: application/json

--- request body ---
{"handle":"qa-ba6845caca41","password":"****"}

--- response: 200 in 39 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-00b56457-c4ab-4505-bcb8-6fac2dadfb0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ce0295b4-89fa-4f6c-b258-42053398ee05"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4064cac8-ba36-442b-89e7-e5ca7ad9d257

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4064cac8-ba36-442b-89e7-e5ca7ad9d257
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4064cac8-ba36-442b-89e7-e5ca7ad9d257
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
correlation: qa-7d496802-4ee6-4c16-a4f4-de1099f59722

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d496802-4ee6-4c16-a4f4-de1099f59722
Content-Type: application/json

--- request body ---
{"handle":"qa-ba6845caca41","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d496802-4ee6-4c16-a4f4-de1099f59722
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7d496802-4ee6-4c16-a4f4-de1099f59722"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cc6a11c6-6aa3-42de-94bc-daf81f6ad1f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc6a11c6-6aa3-42de-94bc-daf81f6ad1f7
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cc6a11c6-6aa3-42de-94bc-daf81f6ad1f7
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
correlation: qa-00c7568e-c634-4f7b-875e-357792fb9f77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00c7568e-c634-4f7b-875e-357792fb9f77
Content-Type: application/json

--- request body ---
{"handle":"qa-5dce03a2df1c","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-00c7568e-c634-4f7b-875e-357792fb9f77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-00c7568e-c634-4f7b-875e-357792fb9f77"}
```
