# Transcript: Someone outside a conversation gets 403, not its content

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.AuthBoundaryTest#outsiderCannotReadOrWriteAConversation` |
| Features | FEAT-AUTHZ-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 370 | `qa-fe09e06b-1787-4c26-b237-c9109c2dac6d` |
| 2 | `POST /v1/accounts` | 201 | 58 | `qa-7b5b974d-6b2e-4d1a-8a38-ef0dd8e5e472` |
| 3 | `POST /v1/accounts` | 201 | 28 | `qa-3623993f-e8a6-431c-9b80-e8632ce674f1` |
| 4 | `POST /v1/auth/token` | 200 | 33 | `qa-26d6ddb4-9e99-4a10-b656-e3e98e47db54` |
| 5 | `POST /v1/conversations` | 201 | 27 | `qa-6f9e0499-d9f0-4c09-ab35-ffac7a5485fc` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-055a1b9d-b9d0-4cad-8bef-29b544c6b5cc` |
| 7 | `GET /v1/conversations/{id}` | 403 | 16 | `qa-b3c9f7b6-ec51-4e19-b04d-791c5b73b7cc` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 12 | `qa-2c106017-96e3-4b2c-84eb-5cd10a9d76cc` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 13 | `qa-2ac83e2e-faee-4eb0-a9ba-795912845392` |
| 10 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-4acf9ee4-67a5-4d26-a384-dea88625a720` |
| 11 | `POST /v1/auth/token` | 401 | 17 | `qa-17364fd5-7a7c-4976-bb9b-b1710369e7a3` |
| 12 | `POST /v1/auth/token` | 200 | 20 | `qa-796dd2ee-c8dd-46aa-981d-bc8d8cd51e8f` |
| 13 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-3f899d16-19b5-4953-9822-eab20a33664c` |
| 14 | `POST /v1/auth/token` | 401 | 13 | `qa-55d3ff34-cb41-4ba2-a1a9-be4681bb69d9` |
| 15 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-8e7a3637-b176-4979-85c5-d94d54e5cd20` |
| 16 | `POST /v1/auth/token` | 401 | 13 | `qa-7ed03eb4-0b7f-4faf-b63c-79ea2dd4248c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fe09e06b-1787-4c26-b237-c9109c2dac6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe09e06b-1787-4c26-b237-c9109c2dac6d
Content-Type: application/json

--- request body ---
{"handle":"qa-3f7f734f5194","displayName":"QA 3f7f734f5194","password":"****","region":"eu"}

--- response: 201 in 370 ms ---
Date: Fri, 11 Dec 2026 18:22:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe09e06b-1787-4c26-b237-c9109c2dac6d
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
Location: /v1/accounts/qa-3f7f734f5194
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e1677cb6-474c-4d8d-89ad-3c38b4111266","handle":"qa-3f7f734f5194","displayName":"QA 3f7f734f5194","region":"eu","role":"user","createdAt":"2026-12-11T18:22:07.013967493Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7b5b974d-6b2e-4d1a-8a38-ef0dd8e5e472

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b5b974d-6b2e-4d1a-8a38-ef0dd8e5e472
Content-Type: application/json

--- request body ---
{"handle":"qa-1724f6747125","displayName":"QA 1724f6747125","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Fri, 11 Dec 2026 18:22:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b5b974d-6b2e-4d1a-8a38-ef0dd8e5e472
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
Location: /v1/accounts/qa-1724f6747125
X-Served-Region: eu
Content-Length: 181

{"id":"acc_61c2a305-223c-405e-9edb-a2e3f2662ce0","handle":"qa-1724f6747125","displayName":"QA 1724f6747125","region":"eu","role":"user","createdAt":"2026-12-11T18:22:07.356917307Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-3623993f-e8a6-431c-9b80-e8632ce674f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3623993f-e8a6-431c-9b80-e8632ce674f1
Content-Type: application/json

--- request body ---
{"handle":"qa-224b31cddb2a","displayName":"QA 224b31cddb2a","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-3623993f-e8a6-431c-9b80-e8632ce674f1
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
Location: /v1/accounts/qa-224b31cddb2a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1efb5dfc-42e7-424f-bf79-c79ea2c98fae","handle":"qa-224b31cddb2a","displayName":"QA 224b31cddb2a","region":"eu","role":"user","createdAt":"2026-12-11T18:22:07.414921472Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-26d6ddb4-9e99-4a10-b656-e3e98e47db54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26d6ddb4-9e99-4a10-b656-e3e98e47db54
Content-Type: application/json

--- request body ---
{"handle":"qa-3f7f734f5194","password":"****"}

--- response: 200 in 33 ms ---
Date: Fri, 11 Dec 2026 18:22:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-26d6ddb4-9e99-4a10-b656-e3e98e47db54
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e1677cb6-474c-4d8d-89ad-3c38b4111266"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-6f9e0499-d9f0-4c09-ab35-ffac7a5485fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f9e0499-d9f0-4c09-ab35-ffac7a5485fc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1724f6747125","subject":"Private","message":"Just us"}

--- response: 201 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f9e0499-d9f0-4c09-ab35-ffac7a5485fc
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
Location: /v1/conversations/cnv_4394766c-cfd6-4bde-913a-4115410477cc
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_4394766c-cfd6-4bde-913a-4115410477cc","subject":"Private","status":"open","region":"eu","participants":["qa-3f7f734f5194","qa-1724f6747125"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:07.518659865Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-055a1b9d-b9d0-4cad-8bef-29b544c6b5cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-055a1b9d-b9d0-4cad-8bef-29b544c6b5cc
Content-Type: application/json

--- request body ---
{"handle":"qa-224b31cddb2a","password":"****"}

--- response: 200 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-055a1b9d-b9d0-4cad-8bef-29b544c6b5cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1efb5dfc-42e7-424f-bf79-c79ea2c98fae"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_4394766c-cfd6-4bde-913a-4115410477cc
correlation: qa-b3c9f7b6-ec51-4e19-b04d-791c5b73b7cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3c9f7b6-ec51-4e19-b04d-791c5b73b7cc
Content-Type: application/json

--- response: 403 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b3c9f7b6-ec51-4e19-b04d-791c5b73b7cc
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_4394766c-cfd6-4bde-913a-4115410477cc","correlationId":"qa-b3c9f7b6-ec51-4e19-b04d-791c5b73b7cc"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_4394766c-cfd6-4bde-913a-4115410477cc/messages
correlation: qa-2c106017-96e3-4b2c-84eb-5cd10a9d76cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c106017-96e3-4b2c-84eb-5cd10a9d76cc
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c106017-96e3-4b2c-84eb-5cd10a9d76cc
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_4394766c-cfd6-4bde-913a-4115410477cc/messages","correlationId":"qa-2c106017-96e3-4b2c-84eb-5cd10a9d76cc"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_4394766c-cfd6-4bde-913a-4115410477cc/messages
correlation: qa-2ac83e2e-faee-4eb0-a9ba-795912845392

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ac83e2e-faee-4eb0-a9ba-795912845392
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2ac83e2e-faee-4eb0-a9ba-795912845392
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_4394766c-cfd6-4bde-913a-4115410477cc/messages","correlationId":"qa-2ac83e2e-faee-4eb0-a9ba-795912845392"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4acf9ee4-67a5-4d26-a384-dea88625a720

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4acf9ee4-67a5-4d26-a384-dea88625a720
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4acf9ee4-67a5-4d26-a384-dea88625a720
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-17364fd5-7a7c-4976-bb9b-b1710369e7a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17364fd5-7a7c-4976-bb9b-b1710369e7a3
Content-Type: application/json

--- request body ---
{"handle":"qa-224b31cddb2a","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17364fd5-7a7c-4976-bb9b-b1710369e7a3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-17364fd5-7a7c-4976-bb9b-b1710369e7a3"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-796dd2ee-c8dd-46aa-981d-bc8d8cd51e8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-796dd2ee-c8dd-46aa-981d-bc8d8cd51e8f
Content-Type: application/json

--- request body ---
{"handle":"qa-1724f6747125","password":"****"}

--- response: 200 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-796dd2ee-c8dd-46aa-981d-bc8d8cd51e8f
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_61c2a305-223c-405e-9edb-a2e3f2662ce0"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3f899d16-19b5-4953-9822-eab20a33664c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f899d16-19b5-4953-9822-eab20a33664c
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3f899d16-19b5-4953-9822-eab20a33664c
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
correlation: qa-55d3ff34-cb41-4ba2-a1a9-be4681bb69d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55d3ff34-cb41-4ba2-a1a9-be4681bb69d9
Content-Type: application/json

--- request body ---
{"handle":"qa-1724f6747125","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55d3ff34-cb41-4ba2-a1a9-be4681bb69d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-55d3ff34-cb41-4ba2-a1a9-be4681bb69d9"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8e7a3637-b176-4979-85c5-d94d54e5cd20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e7a3637-b176-4979-85c5-d94d54e5cd20
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8e7a3637-b176-4979-85c5-d94d54e5cd20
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
```

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-7ed03eb4-0b7f-4faf-b63c-79ea2dd4248c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ed03eb4-0b7f-4faf-b63c-79ea2dd4248c
Content-Type: application/json

--- request body ---
{"handle":"qa-3f7f734f5194","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ed03eb4-0b7f-4faf-b63c-79ea2dd4248c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7ed03eb4-0b7f-4faf-b63c-79ea2dd4248c"}
```
