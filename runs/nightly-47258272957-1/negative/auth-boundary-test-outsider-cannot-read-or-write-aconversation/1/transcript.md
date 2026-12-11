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
| 1 | `POST /v1/accounts` | 201 | 452 | `qa-811f37be-73a9-4fb2-866c-068570f2c74a` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-5e8e972b-509b-40b4-86ff-284227493524` |
| 3 | `POST /v1/accounts` | 201 | 37 | `qa-2ab21182-9ec1-4707-b2f0-2d30831c7bd7` |
| 4 | `POST /v1/auth/token` | 200 | 54 | `qa-eb7b9058-7dbc-477c-b3e4-f4bcaca72b7b` |
| 5 | `POST /v1/conversations` | 201 | 52 | `qa-7391fa84-2a5d-43fe-b3d8-0ed7f281ad67` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-9c873893-4ca9-4b00-bb7b-45bf3fa87c34` |
| 7 | `GET /v1/conversations/{id}` | 403 | 19 | `qa-75703883-951e-4a8b-a784-9132dcd1e52e` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 39 | `qa-e6dd11be-d78b-4b88-aab1-35f61a65beac` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 24 | `qa-9b40c087-e12d-497b-85be-149c0da92c82` |
| 10 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-05bdd235-b159-4e9c-b453-88f860331234` |
| 11 | `POST /v1/auth/token` | 401 | 14 | `qa-d1bae8a5-53ea-4733-98eb-903a485c0198` |
| 12 | `POST /v1/auth/token` | 200 | 29 | `qa-2ac0249d-27ea-4c6b-93c0-b95ceb9f8977` |
| 13 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-4dce6a1e-a716-47a8-89e4-8a457e454ca3` |
| 14 | `POST /v1/auth/token` | 401 | 23 | `qa-d2fa669b-0d6f-47ed-8fc2-c3b2154a008e` |
| 15 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-8d4aad2a-7436-4bc6-a00e-5f793696858e` |
| 16 | `POST /v1/auth/token` | 401 | 16 | `qa-f2e7612a-ea57-49b6-8b32-701430048a46` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-811f37be-73a9-4fb2-866c-068570f2c74a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-811f37be-73a9-4fb2-866c-068570f2c74a
Content-Type: application/json

--- request body ---
{"handle":"qa-3226a4f2bad9","displayName":"QA 3226a4f2bad9","password":"****","region":"eu"}

--- response: 201 in 452 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-811f37be-73a9-4fb2-866c-068570f2c74a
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
Location: /v1/accounts/qa-3226a4f2bad9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_28445539-e162-4922-a9cb-5e50832d762c","handle":"qa-3226a4f2bad9","displayName":"QA 3226a4f2bad9","region":"eu","role":"user","createdAt":"2026-12-04T03:19:50.183803004Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5e8e972b-509b-40b4-86ff-284227493524

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e8e972b-509b-40b4-86ff-284227493524
Content-Type: application/json

--- request body ---
{"handle":"qa-65c08be5f03f","displayName":"QA 65c08be5f03f","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e8e972b-509b-40b4-86ff-284227493524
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
Location: /v1/accounts/qa-65c08be5f03f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_969041f6-3512-4bd4-9bd3-30db5fe5eac3","handle":"qa-65c08be5f03f","displayName":"QA 65c08be5f03f","region":"eu","role":"user","createdAt":"2026-12-04T03:19:50.568726612Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-2ab21182-9ec1-4707-b2f0-2d30831c7bd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ab21182-9ec1-4707-b2f0-2d30831c7bd7
Content-Type: application/json

--- request body ---
{"handle":"qa-ff184616d2dc","displayName":"QA ff184616d2dc","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ab21182-9ec1-4707-b2f0-2d30831c7bd7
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
Location: /v1/accounts/qa-ff184616d2dc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_af2427c0-652c-4f0b-858e-5e3dabf2e55f","handle":"qa-ff184616d2dc","displayName":"QA ff184616d2dc","region":"eu","role":"user","createdAt":"2026-12-04T03:19:50.623443496Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-eb7b9058-7dbc-477c-b3e4-f4bcaca72b7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb7b9058-7dbc-477c-b3e4-f4bcaca72b7b
Content-Type: application/json

--- request body ---
{"handle":"qa-3226a4f2bad9","password":"****"}

--- response: 200 in 54 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb7b9058-7dbc-477c-b3e4-f4bcaca72b7b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_28445539-e162-4922-a9cb-5e50832d762c"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-7391fa84-2a5d-43fe-b3d8-0ed7f281ad67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7391fa84-2a5d-43fe-b3d8-0ed7f281ad67
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-65c08be5f03f","subject":"Private","message":"Just us"}

--- response: 201 in 52 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-7391fa84-2a5d-43fe-b3d8-0ed7f281ad67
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
Location: /v1/conversations/cnv_51ec7bc4-2fa4-45e5-ad7d-a012afe0a0ce
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_51ec7bc4-2fa4-45e5-ad7d-a012afe0a0ce","subject":"Private","status":"open","region":"eu","participants":["qa-3226a4f2bad9","qa-65c08be5f03f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:50.798515031Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9c873893-4ca9-4b00-bb7b-45bf3fa87c34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c873893-4ca9-4b00-bb7b-45bf3fa87c34
Content-Type: application/json

--- request body ---
{"handle":"qa-ff184616d2dc","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c873893-4ca9-4b00-bb7b-45bf3fa87c34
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_af2427c0-652c-4f0b-858e-5e3dabf2e55f"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_51ec7bc4-2fa4-45e5-ad7d-a012afe0a0ce
correlation: qa-75703883-951e-4a8b-a784-9132dcd1e52e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75703883-951e-4a8b-a784-9132dcd1e52e
Content-Type: application/json

--- response: 403 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75703883-951e-4a8b-a784-9132dcd1e52e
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_51ec7bc4-2fa4-45e5-ad7d-a012afe0a0ce","correlationId":"qa-75703883-951e-4a8b-a784-9132dcd1e52e"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_51ec7bc4-2fa4-45e5-ad7d-a012afe0a0ce/messages
correlation: qa-e6dd11be-d78b-4b88-aab1-35f61a65beac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6dd11be-d78b-4b88-aab1-35f61a65beac
Content-Type: application/json

--- response: 403 in 39 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e6dd11be-d78b-4b88-aab1-35f61a65beac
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_51ec7bc4-2fa4-45e5-ad7d-a012afe0a0ce/messages","correlationId":"qa-e6dd11be-d78b-4b88-aab1-35f61a65beac"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_51ec7bc4-2fa4-45e5-ad7d-a012afe0a0ce/messages
correlation: qa-9b40c087-e12d-497b-85be-149c0da92c82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b40c087-e12d-497b-85be-149c0da92c82
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b40c087-e12d-497b-85be-149c0da92c82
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_51ec7bc4-2fa4-45e5-ad7d-a012afe0a0ce/messages","correlationId":"qa-9b40c087-e12d-497b-85be-149c0da92c82"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-05bdd235-b159-4e9c-b453-88f860331234

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05bdd235-b159-4e9c-b453-88f860331234
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-05bdd235-b159-4e9c-b453-88f860331234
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
correlation: qa-d1bae8a5-53ea-4733-98eb-903a485c0198

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1bae8a5-53ea-4733-98eb-903a485c0198
Content-Type: application/json

--- request body ---
{"handle":"qa-ff184616d2dc","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d1bae8a5-53ea-4733-98eb-903a485c0198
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d1bae8a5-53ea-4733-98eb-903a485c0198"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-2ac0249d-27ea-4c6b-93c0-b95ceb9f8977

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ac0249d-27ea-4c6b-93c0-b95ceb9f8977
Content-Type: application/json

--- request body ---
{"handle":"qa-65c08be5f03f","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ac0249d-27ea-4c6b-93c0-b95ceb9f8977
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_969041f6-3512-4bd4-9bd3-30db5fe5eac3"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4dce6a1e-a716-47a8-89e4-8a457e454ca3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4dce6a1e-a716-47a8-89e4-8a457e454ca3
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4dce6a1e-a716-47a8-89e4-8a457e454ca3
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
correlation: qa-d2fa669b-0d6f-47ed-8fc2-c3b2154a008e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2fa669b-0d6f-47ed-8fc2-c3b2154a008e
Content-Type: application/json

--- request body ---
{"handle":"qa-65c08be5f03f","password":"****"}

--- response: 401 in 23 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d2fa669b-0d6f-47ed-8fc2-c3b2154a008e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d2fa669b-0d6f-47ed-8fc2-c3b2154a008e"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8d4aad2a-7436-4bc6-a00e-5f793696858e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d4aad2a-7436-4bc6-a00e-5f793696858e
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8d4aad2a-7436-4bc6-a00e-5f793696858e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-f2e7612a-ea57-49b6-8b32-701430048a46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2e7612a-ea57-49b6-8b32-701430048a46
Content-Type: application/json

--- request body ---
{"handle":"qa-3226a4f2bad9","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f2e7612a-ea57-49b6-8b32-701430048a46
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f2e7612a-ea57-49b6-8b32-701430048a46"}
```
