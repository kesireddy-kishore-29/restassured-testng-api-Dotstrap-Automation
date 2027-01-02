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
| 1 | `POST /v1/accounts` | 201 | 395 | `qa-3981d5aa-9dc4-4705-9fd9-be097ba8b7e2` |
| 2 | `POST /v1/accounts` | 201 | 12 | `qa-be09aa3f-d7ad-439b-a99d-d734c588bd56` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-1797faef-2777-4324-bce8-243b8945170a` |
| 4 | `POST /v1/conversations` | 201 | 34 | `qa-041093af-0aa5-45dd-94fc-795f5e24588c` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 19 | `qa-ee399736-713e-4b51-94c2-52aeb520f934` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-8e7fe7a9-eac2-41e1-bbdf-6a8329ee0e44` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 34 | `qa-ff5f2190-3def-41d2-aaf8-4828e85a7dae` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 13 | `qa-f8660947-f226-40a6-b7d6-4352509acef4` |
| 9 | `GET /v1/credits/balance` | 200 | 32 | `qa-7e84498c-eee4-446f-9323-9fffc3230853` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 18 | `qa-ff5e330e-d471-4113-8e79-41d6bb15e49c` |
| 11 | `GET /v1/credits/ledger` | 200 | 26 | `qa-571f10f4-c462-4f77-94a6-9bde97c21456` |
| 12 | `POST /v1/auth/token` | 200 | 10 | `qa-3b27409d-07ef-43aa-8bca-62e4c77fc415` |
| 13 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-c74bd75f-f79e-42ad-a59c-285ea1209bfd` |
| 14 | `POST /v1/auth/token` | 401 | 12 | `qa-4f46eed8-bcbf-4f61-afb7-776fd4178128` |
| 15 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-5ca81e37-55e5-426b-9e41-72bfb085f00a` |
| 16 | `POST /v1/auth/token` | 401 | 7 | `qa-a527384e-ccde-4cd9-be5b-9ef861b751e6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3981d5aa-9dc4-4705-9fd9-be097ba8b7e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3981d5aa-9dc4-4705-9fd9-be097ba8b7e2
Content-Type: application/json

--- request body ---
{"handle":"qa-49968c003d65","displayName":"QA 49968c003d65","password":"****","region":"eu"}

--- response: 201 in 395 ms ---
Date: Thu, 31 Dec 2026 09:35:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-3981d5aa-9dc4-4705-9fd9-be097ba8b7e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-49968c003d65
X-Served-Region: eu
Content-Length: 181

{"id":"acc_773a6f59-8422-4f2e-a512-f931fbb4d7f3","handle":"qa-49968c003d65","displayName":"QA 49968c003d65","region":"eu","role":"user","createdAt":"2026-12-31T09:35:34.539520263Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-be09aa3f-d7ad-439b-a99d-d734c588bd56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be09aa3f-d7ad-439b-a99d-d734c588bd56
Content-Type: application/json

--- request body ---
{"handle":"qa-de8e93e7508d","displayName":"QA de8e93e7508d","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-be09aa3f-d7ad-439b-a99d-d734c588bd56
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
Location: /v1/accounts/qa-de8e93e7508d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_24bbe1bf-253d-4867-942a-43108db54579","handle":"qa-de8e93e7508d","displayName":"QA de8e93e7508d","region":"eu","role":"user","createdAt":"2026-12-31T09:35:34.910176976Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1797faef-2777-4324-bce8-243b8945170a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1797faef-2777-4324-bce8-243b8945170a
Content-Type: application/json

--- request body ---
{"handle":"qa-49968c003d65","password":"****"}

--- response: 200 in 31 ms ---
Date: Thu, 31 Dec 2026 09:35:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-1797faef-2777-4324-bce8-243b8945170a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_773a6f59-8422-4f2e-a512-f931fbb4d7f3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-041093af-0aa5-45dd-94fc-795f5e24588c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-041093af-0aa5-45dd-94fc-795f5e24588c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-de8e93e7508d","subject":"Many messages","message":"1"}

--- response: 201 in 34 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-041093af-0aa5-45dd-94fc-795f5e24588c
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
Location: /v1/conversations/cnv_26c7dac6-f241-4daa-9505-87163a59e7f4
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_26c7dac6-f241-4daa-9505-87163a59e7f4","subject":"Many messages","status":"open","region":"eu","participants":["qa-49968c003d65","qa-de8e93e7508d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:35.042896625Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_26c7dac6-f241-4daa-9505-87163a59e7f4/messages
correlation: qa-ee399736-713e-4b51-94c2-52aeb520f934

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee399736-713e-4b51-94c2-52aeb520f934
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee399736-713e-4b51-94c2-52aeb520f934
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

{"id":"msg_5308b198-f5bc-4296-95d2-53655c1751c0","conversationId":"cnv_26c7dac6-f241-4daa-9505-87163a59e7f4","sender":"qa-49968c003d65","body":"2","createdAt":"2026-12-31T09:35:35.114088709Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_26c7dac6-f241-4daa-9505-87163a59e7f4/messages
correlation: qa-8e7fe7a9-eac2-41e1-bbdf-6a8329ee0e44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e7fe7a9-eac2-41e1-bbdf-6a8329ee0e44
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e7fe7a9-eac2-41e1-bbdf-6a8329ee0e44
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

{"id":"msg_1ccd4c4f-5d86-42b1-9541-dd0442eb84a1","conversationId":"cnv_26c7dac6-f241-4daa-9505-87163a59e7f4","sender":"qa-49968c003d65","body":"3","createdAt":"2026-12-31T09:35:35.134181881Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_26c7dac6-f241-4daa-9505-87163a59e7f4/messages
correlation: qa-ff5f2190-3def-41d2-aaf8-4828e85a7dae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff5f2190-3def-41d2-aaf8-4828e85a7dae
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 34 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff5f2190-3def-41d2-aaf8-4828e85a7dae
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

{"id":"msg_3faa8b64-d41a-4ac8-af00-ffa0bb64eef6","conversationId":"cnv_26c7dac6-f241-4daa-9505-87163a59e7f4","sender":"qa-49968c003d65","body":"4","createdAt":"2026-12-31T09:35:35.181655835Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_26c7dac6-f241-4daa-9505-87163a59e7f4/messages
correlation: qa-f8660947-f226-40a6-b7d6-4352509acef4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8660947-f226-40a6-b7d6-4352509acef4
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8660947-f226-40a6-b7d6-4352509acef4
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

{"id":"msg_8d6c8e8d-6b9c-452b-b732-c16ffd6dabec","conversationId":"cnv_26c7dac6-f241-4daa-9505-87163a59e7f4","sender":"qa-49968c003d65","body":"5","createdAt":"2026-12-31T09:35:35.209199185Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-7e84498c-eee4-446f-9323-9fffc3230853

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e84498c-eee4-446f-9323-9fffc3230853
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e84498c-eee4-446f-9323-9fffc3230853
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

{"balance":0,"currency":"credits","accountId":"acc_773a6f59-8422-4f2e-a512-f931fbb4d7f3"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_26c7dac6-f241-4daa-9505-87163a59e7f4/messages
correlation: qa-ff5e330e-d471-4113-8e79-41d6bb15e49c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff5e330e-d471-4113-8e79-41d6bb15e49c
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff5e330e-d471-4113-8e79-41d6bb15e49c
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_26c7dac6-f241-4daa-9505-87163a59e7f4/messages","correlationId":"qa-ff5e330e-d471-4113-8e79-41d6bb15e49c"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-571f10f4-c462-4f77-94a6-9bde97c21456

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-571f10f4-c462-4f77-94a6-9bde97c21456
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-571f10f4-c462-4f77-94a6-9bde97c21456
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

{"items":[{"id":"led_bc4a52b2-1518-4a2f-9c39-94d5eb091837","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-31T09:35:34.539529719Z"},{"id":"led_c6e25e44-c3f4-45ed-8575-3dce3c383462","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_26c7dac6-f241-4daa-9505-87163a59e7f4","createdAt":"2026-12-31T09:35:35.042431538Z"},{"id":"led_7e3b315c-d9cd-40b9-b0f7-72fac7778c4f","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_5308b198-f5bc-4296-95d2-53655c1751c0","createdAt":"2026-12-31T09:35:35.114065622Z"},{"id":"led_a53db8c3-f741-4791-a097-ad3b4727daab","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_1ccd4c4f-5d86-42b1-9541-dd0442eb84a1","createdAt":"2026-12-31T09:35:35.134170743Z"},{"id":"led_b490c865-0d23-4f3e-9fa5-78e20982c32e","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_3faa8b64-d41a-4ac8-af00-ffa0bb64eef6","createdAt":"2026-12-31T09:35:35.181633851Z"},{"id":"led_5b5936cc-a6ae-409d-9263-c3415df45693","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_8d6c8e8d-6b9c-452b-b732-c16ffd6dabec","createdAt":"2026-12-31T09:35:35.209175426Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-3b27409d-07ef-43aa-8bca-62e4c77fc415

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b27409d-07ef-43aa-8bca-62e4c77fc415
Content-Type: application/json

--- request body ---
{"handle":"qa-de8e93e7508d","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b27409d-07ef-43aa-8bca-62e4c77fc415
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_24bbe1bf-253d-4867-942a-43108db54579"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c74bd75f-f79e-42ad-a59c-285ea1209bfd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c74bd75f-f79e-42ad-a59c-285ea1209bfd
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c74bd75f-f79e-42ad-a59c-285ea1209bfd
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
correlation: qa-4f46eed8-bcbf-4f61-afb7-776fd4178128

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f46eed8-bcbf-4f61-afb7-776fd4178128
Content-Type: application/json

--- request body ---
{"handle":"qa-de8e93e7508d","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f46eed8-bcbf-4f61-afb7-776fd4178128
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4f46eed8-bcbf-4f61-afb7-776fd4178128"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5ca81e37-55e5-426b-9e41-72bfb085f00a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ca81e37-55e5-426b-9e41-72bfb085f00a
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5ca81e37-55e5-426b-9e41-72bfb085f00a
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
correlation: qa-a527384e-ccde-4cd9-be5b-9ef861b751e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a527384e-ccde-4cd9-be5b-9ef861b751e6
Content-Type: application/json

--- request body ---
{"handle":"qa-49968c003d65","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a527384e-ccde-4cd9-be5b-9ef861b751e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a527384e-ccde-4cd9-be5b-9ef861b751e6"}
```
