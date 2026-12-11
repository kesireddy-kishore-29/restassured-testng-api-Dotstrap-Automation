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
| 1 | `POST /v1/accounts` | 201 | 457 | `qa-502713f3-38bc-41a6-aac0-aa537d67f9be` |
| 2 | `POST /v1/accounts` | 201 | 96 | `qa-3fd694e5-de54-4af7-b14d-a47eee20af2c` |
| 3 | `POST /v1/accounts` | 201 | 65 | `qa-c3bfd348-3d86-4c03-9d7a-f72f09aba205` |
| 4 | `POST /v1/auth/token` | 200 | 69 | `qa-9e101e0d-3056-47f9-a1c7-5ffa8d79599a` |
| 5 | `POST /v1/conversations` | 201 | 50 | `qa-bdc59a22-e127-44c7-a5da-b3be513f1c77` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-645687e3-9b94-45ec-a672-a4388f08d0a1` |
| 7 | `GET /v1/conversations/{id}` | 403 | 28 | `qa-22f7d5b7-8a19-4357-9c5d-9e2f00faa72b` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 20 | `qa-e3ba2855-a8ee-41bf-a1c7-b390e8f765f6` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 16 | `qa-6c8b993e-6df2-4f6f-bec4-cc9d49b01216` |
| 10 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-fbc44147-e268-4953-8e68-82f2a10d1517` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-c7d71eeb-f1b7-47c5-8c57-1269baf804ba` |
| 12 | `POST /v1/auth/token` | 200 | 33 | `qa-e0e2511d-d902-4c3e-b5d8-be599d9a4dcd` |
| 13 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-cf7821e2-ef32-4e45-a5dc-e8260c784353` |
| 14 | `POST /v1/auth/token` | 401 | 29 | `qa-0c1fd6e4-e293-4c28-9f40-409834bf1416` |
| 15 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-5def4a92-baf3-48e1-94df-02678c0a1fe2` |
| 16 | `POST /v1/auth/token` | 401 | 12 | `qa-f172c84a-0217-4baf-90bd-ac8d1bd6c45c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-502713f3-38bc-41a6-aac0-aa537d67f9be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-502713f3-38bc-41a6-aac0-aa537d67f9be
Content-Type: application/json

--- request body ---
{"handle":"qa-d3efb2dc4508","displayName":"QA d3efb2dc4508","password":"****","region":"eu"}

--- response: 201 in 457 ms ---
Date: Thu, 03 Dec 2026 00:40:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-502713f3-38bc-41a6-aac0-aa537d67f9be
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
Location: /v1/accounts/qa-d3efb2dc4508
X-Served-Region: eu
Content-Length: 181

{"id":"acc_206b64ac-1ae4-4395-889d-3cb77360537a","handle":"qa-d3efb2dc4508","displayName":"QA d3efb2dc4508","region":"eu","role":"user","createdAt":"2026-12-03T00:40:51.541528999Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3fd694e5-de54-4af7-b14d-a47eee20af2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fd694e5-de54-4af7-b14d-a47eee20af2c
Content-Type: application/json

--- request body ---
{"handle":"qa-ead2fd27ac7e","displayName":"QA ead2fd27ac7e","password":"****","region":"eu"}

--- response: 201 in 96 ms ---
Date: Thu, 03 Dec 2026 00:40:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fd694e5-de54-4af7-b14d-a47eee20af2c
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
Location: /v1/accounts/qa-ead2fd27ac7e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1aade035-23d8-4d65-9dc2-5ce1ef39f3e2","handle":"qa-ead2fd27ac7e","displayName":"QA ead2fd27ac7e","region":"eu","role":"user","createdAt":"2026-12-03T00:40:51.966218266Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-c3bfd348-3d86-4c03-9d7a-f72f09aba205

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3bfd348-3d86-4c03-9d7a-f72f09aba205
Content-Type: application/json

--- request body ---
{"handle":"qa-1581646dc276","displayName":"QA 1581646dc276","password":"****","region":"eu"}

--- response: 201 in 65 ms ---
Date: Thu, 03 Dec 2026 00:40:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3bfd348-3d86-4c03-9d7a-f72f09aba205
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
Location: /v1/accounts/qa-1581646dc276
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8ba5def4-a67d-41bb-8971-697db40e380d","handle":"qa-1581646dc276","displayName":"QA 1581646dc276","region":"eu","role":"user","createdAt":"2026-12-03T00:40:52.055652687Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-9e101e0d-3056-47f9-a1c7-5ffa8d79599a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e101e0d-3056-47f9-a1c7-5ffa8d79599a
Content-Type: application/json

--- request body ---
{"handle":"qa-d3efb2dc4508","password":"****"}

--- response: 200 in 69 ms ---
Date: Thu, 03 Dec 2026 00:40:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e101e0d-3056-47f9-a1c7-5ffa8d79599a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_206b64ac-1ae4-4395-889d-3cb77360537a"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-bdc59a22-e127-44c7-a5da-b3be513f1c77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdc59a22-e127-44c7-a5da-b3be513f1c77
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ead2fd27ac7e","subject":"Private","message":"Just us"}

--- response: 201 in 50 ms ---
Date: Thu, 03 Dec 2026 00:40:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdc59a22-e127-44c7-a5da-b3be513f1c77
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
Location: /v1/conversations/cnv_fc78c96b-99da-4b85-8edb-b1a86204626c
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_fc78c96b-99da-4b85-8edb-b1a86204626c","subject":"Private","status":"open","region":"eu","participants":["qa-d3efb2dc4508","qa-ead2fd27ac7e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:52.247348917Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-645687e3-9b94-45ec-a672-a4388f08d0a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-645687e3-9b94-45ec-a672-a4388f08d0a1
Content-Type: application/json

--- request body ---
{"handle":"qa-1581646dc276","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-645687e3-9b94-45ec-a672-a4388f08d0a1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8ba5def4-a67d-41bb-8971-697db40e380d"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_fc78c96b-99da-4b85-8edb-b1a86204626c
correlation: qa-22f7d5b7-8a19-4357-9c5d-9e2f00faa72b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22f7d5b7-8a19-4357-9c5d-9e2f00faa72b
Content-Type: application/json

--- response: 403 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-22f7d5b7-8a19-4357-9c5d-9e2f00faa72b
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_fc78c96b-99da-4b85-8edb-b1a86204626c","correlationId":"qa-22f7d5b7-8a19-4357-9c5d-9e2f00faa72b"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_fc78c96b-99da-4b85-8edb-b1a86204626c/messages
correlation: qa-e3ba2855-a8ee-41bf-a1c7-b390e8f765f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3ba2855-a8ee-41bf-a1c7-b390e8f765f6
Content-Type: application/json

--- response: 403 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e3ba2855-a8ee-41bf-a1c7-b390e8f765f6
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_fc78c96b-99da-4b85-8edb-b1a86204626c/messages","correlationId":"qa-e3ba2855-a8ee-41bf-a1c7-b390e8f765f6"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_fc78c96b-99da-4b85-8edb-b1a86204626c/messages
correlation: qa-6c8b993e-6df2-4f6f-bec4-cc9d49b01216

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c8b993e-6df2-4f6f-bec4-cc9d49b01216
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c8b993e-6df2-4f6f-bec4-cc9d49b01216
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_fc78c96b-99da-4b85-8edb-b1a86204626c/messages","correlationId":"qa-6c8b993e-6df2-4f6f-bec4-cc9d49b01216"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fbc44147-e268-4953-8e68-82f2a10d1517

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbc44147-e268-4953-8e68-82f2a10d1517
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fbc44147-e268-4953-8e68-82f2a10d1517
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
correlation: qa-c7d71eeb-f1b7-47c5-8c57-1269baf804ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7d71eeb-f1b7-47c5-8c57-1269baf804ba
Content-Type: application/json

--- request body ---
{"handle":"qa-1581646dc276","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c7d71eeb-f1b7-47c5-8c57-1269baf804ba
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c7d71eeb-f1b7-47c5-8c57-1269baf804ba"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-e0e2511d-d902-4c3e-b5d8-be599d9a4dcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0e2511d-d902-4c3e-b5d8-be599d9a4dcd
Content-Type: application/json

--- request body ---
{"handle":"qa-ead2fd27ac7e","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0e2511d-d902-4c3e-b5d8-be599d9a4dcd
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1aade035-23d8-4d65-9dc2-5ce1ef39f3e2"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cf7821e2-ef32-4e45-a5dc-e8260c784353

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf7821e2-ef32-4e45-a5dc-e8260c784353
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cf7821e2-ef32-4e45-a5dc-e8260c784353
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
correlation: qa-0c1fd6e4-e293-4c28-9f40-409834bf1416

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c1fd6e4-e293-4c28-9f40-409834bf1416
Content-Type: application/json

--- request body ---
{"handle":"qa-ead2fd27ac7e","password":"****"}

--- response: 401 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c1fd6e4-e293-4c28-9f40-409834bf1416
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0c1fd6e4-e293-4c28-9f40-409834bf1416"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5def4a92-baf3-48e1-94df-02678c0a1fe2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5def4a92-baf3-48e1-94df-02678c0a1fe2
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5def4a92-baf3-48e1-94df-02678c0a1fe2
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
correlation: qa-f172c84a-0217-4baf-90bd-ac8d1bd6c45c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f172c84a-0217-4baf-90bd-ac8d1bd6c45c
Content-Type: application/json

--- request body ---
{"handle":"qa-d3efb2dc4508","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f172c84a-0217-4baf-90bd-ac8d1bd6c45c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f172c84a-0217-4baf-90bd-ac8d1bd6c45c"}
```
