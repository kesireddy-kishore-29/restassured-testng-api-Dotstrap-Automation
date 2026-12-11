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
| 1 | `POST /v1/accounts` | 201 | 473 | `qa-5a59bee1-6df7-4a4a-bf67-a76bdc10cb22` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-b103a094-4ee1-4b46-9892-3e9c7875de52` |
| 3 | `POST /v1/accounts` | 201 | 33 | `qa-e50173b8-c191-40a6-9397-9204701b7863` |
| 4 | `POST /v1/auth/token` | 200 | 40 | `qa-c52504ae-09e2-4473-b39d-cd8e2575f7a8` |
| 5 | `POST /v1/conversations` | 201 | 48 | `qa-52d84b14-ef64-4176-8a29-17558690c7a7` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-760a61c4-e552-4304-b0e3-d5dbb2d323da` |
| 7 | `GET /v1/conversations/{id}` | 403 | 18 | `qa-8b4981b2-21bc-4ee6-bd1f-dfcab9d16873` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 18 | `qa-25d3833a-e4b3-4505-ae69-b3fedd2cdcb1` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 28 | `qa-339febbf-b5db-44e7-b91a-86ca683b1cb6` |
| 10 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-336f3ed6-fc01-49c3-a285-448ba120d03f` |
| 11 | `POST /v1/auth/token` | 401 | 13 | `qa-1d7c6cbd-97ef-4b60-8156-69f3e19ba3bd` |
| 12 | `POST /v1/auth/token` | 200 | 12 | `qa-d45d5082-bd70-496b-9c55-ea11d550e570` |
| 13 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-81b578a3-e40d-45e3-b970-18986c260d63` |
| 14 | `POST /v1/auth/token` | 401 | 17 | `qa-017b573d-69e1-412b-a35f-b85be75001f3` |
| 15 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-26d47034-c7b4-4fec-bfc2-ca11eea27122` |
| 16 | `POST /v1/auth/token` | 401 | 26 | `qa-c74f7268-cf80-461e-adbb-62186f73d6c8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5a59bee1-6df7-4a4a-bf67-a76bdc10cb22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a59bee1-6df7-4a4a-bf67-a76bdc10cb22
Content-Type: application/json

--- request body ---
{"handle":"qa-0e24c556d994","displayName":"QA 0e24c556d994","password":"****","region":"eu"}

--- response: 201 in 473 ms ---
Date: Tue, 08 Dec 2026 13:25:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a59bee1-6df7-4a4a-bf67-a76bdc10cb22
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
Location: /v1/accounts/qa-0e24c556d994
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e4180d0c-bcd2-47ab-b26d-8e8a58a67f45","handle":"qa-0e24c556d994","displayName":"QA 0e24c556d994","region":"eu","role":"user","createdAt":"2026-12-08T13:25:16.110659362Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b103a094-4ee1-4b46-9892-3e9c7875de52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b103a094-4ee1-4b46-9892-3e9c7875de52
Content-Type: application/json

--- request body ---
{"handle":"qa-2a4b52969125","displayName":"QA 2a4b52969125","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Tue, 08 Dec 2026 13:25:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-b103a094-4ee1-4b46-9892-3e9c7875de52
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
Location: /v1/accounts/qa-2a4b52969125
X-Served-Region: eu
Content-Length: 181

{"id":"acc_593884c8-496e-499d-81a5-1516aea6f076","handle":"qa-2a4b52969125","displayName":"QA 2a4b52969125","region":"eu","role":"user","createdAt":"2026-12-08T13:25:16.510247790Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-e50173b8-c191-40a6-9397-9204701b7863

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e50173b8-c191-40a6-9397-9204701b7863
Content-Type: application/json

--- request body ---
{"handle":"qa-8de71c0a03c2","displayName":"QA 8de71c0a03c2","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-e50173b8-c191-40a6-9397-9204701b7863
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
Location: /v1/accounts/qa-8de71c0a03c2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8d475932-d00d-4eba-9899-c38da3d7932c","handle":"qa-8de71c0a03c2","displayName":"QA 8de71c0a03c2","region":"eu","role":"user","createdAt":"2026-12-08T13:25:16.571775869Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-c52504ae-09e2-4473-b39d-cd8e2575f7a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c52504ae-09e2-4473-b39d-cd8e2575f7a8
Content-Type: application/json

--- request body ---
{"handle":"qa-0e24c556d994","password":"****"}

--- response: 200 in 40 ms ---
Date: Tue, 08 Dec 2026 13:25:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-c52504ae-09e2-4473-b39d-cd8e2575f7a8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e4180d0c-bcd2-47ab-b26d-8e8a58a67f45"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-52d84b14-ef64-4176-8a29-17558690c7a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52d84b14-ef64-4176-8a29-17558690c7a7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2a4b52969125","subject":"Private","message":"Just us"}

--- response: 201 in 48 ms ---
Date: Tue, 08 Dec 2026 13:25:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-52d84b14-ef64-4176-8a29-17558690c7a7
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
Location: /v1/conversations/cnv_1511128d-66d1-4956-a646-54c46e116a07
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_1511128d-66d1-4956-a646-54c46e116a07","subject":"Private","status":"open","region":"eu","participants":["qa-0e24c556d994","qa-2a4b52969125"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:16.723853788Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-760a61c4-e552-4304-b0e3-d5dbb2d323da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-760a61c4-e552-4304-b0e3-d5dbb2d323da
Content-Type: application/json

--- request body ---
{"handle":"qa-8de71c0a03c2","password":"****"}

--- response: 200 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-760a61c4-e552-4304-b0e3-d5dbb2d323da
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8d475932-d00d-4eba-9899-c38da3d7932c"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_1511128d-66d1-4956-a646-54c46e116a07
correlation: qa-8b4981b2-21bc-4ee6-bd1f-dfcab9d16873

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b4981b2-21bc-4ee6-bd1f-dfcab9d16873
Content-Type: application/json

--- response: 403 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b4981b2-21bc-4ee6-bd1f-dfcab9d16873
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_1511128d-66d1-4956-a646-54c46e116a07","correlationId":"qa-8b4981b2-21bc-4ee6-bd1f-dfcab9d16873"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_1511128d-66d1-4956-a646-54c46e116a07/messages
correlation: qa-25d3833a-e4b3-4505-ae69-b3fedd2cdcb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25d3833a-e4b3-4505-ae69-b3fedd2cdcb1
Content-Type: application/json

--- response: 403 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25d3833a-e4b3-4505-ae69-b3fedd2cdcb1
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_1511128d-66d1-4956-a646-54c46e116a07/messages","correlationId":"qa-25d3833a-e4b3-4505-ae69-b3fedd2cdcb1"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_1511128d-66d1-4956-a646-54c46e116a07/messages
correlation: qa-339febbf-b5db-44e7-b91a-86ca683b1cb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-339febbf-b5db-44e7-b91a-86ca683b1cb6
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 28 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-339febbf-b5db-44e7-b91a-86ca683b1cb6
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_1511128d-66d1-4956-a646-54c46e116a07/messages","correlationId":"qa-339febbf-b5db-44e7-b91a-86ca683b1cb6"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-336f3ed6-fc01-49c3-a285-448ba120d03f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-336f3ed6-fc01-49c3-a285-448ba120d03f
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-336f3ed6-fc01-49c3-a285-448ba120d03f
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
correlation: qa-1d7c6cbd-97ef-4b60-8156-69f3e19ba3bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d7c6cbd-97ef-4b60-8156-69f3e19ba3bd
Content-Type: application/json

--- request body ---
{"handle":"qa-8de71c0a03c2","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d7c6cbd-97ef-4b60-8156-69f3e19ba3bd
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1d7c6cbd-97ef-4b60-8156-69f3e19ba3bd"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-d45d5082-bd70-496b-9c55-ea11d550e570

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d45d5082-bd70-496b-9c55-ea11d550e570
Content-Type: application/json

--- request body ---
{"handle":"qa-2a4b52969125","password":"****"}

--- response: 200 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-d45d5082-bd70-496b-9c55-ea11d550e570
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_593884c8-496e-499d-81a5-1516aea6f076"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-81b578a3-e40d-45e3-b970-18986c260d63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81b578a3-e40d-45e3-b970-18986c260d63
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-81b578a3-e40d-45e3-b970-18986c260d63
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
correlation: qa-017b573d-69e1-412b-a35f-b85be75001f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-017b573d-69e1-412b-a35f-b85be75001f3
Content-Type: application/json

--- request body ---
{"handle":"qa-2a4b52969125","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-017b573d-69e1-412b-a35f-b85be75001f3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-017b573d-69e1-412b-a35f-b85be75001f3"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-26d47034-c7b4-4fec-bfc2-ca11eea27122

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26d47034-c7b4-4fec-bfc2-ca11eea27122
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-26d47034-c7b4-4fec-bfc2-ca11eea27122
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
correlation: qa-c74f7268-cf80-461e-adbb-62186f73d6c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c74f7268-cf80-461e-adbb-62186f73d6c8
Content-Type: application/json

--- request body ---
{"handle":"qa-0e24c556d994","password":"****"}

--- response: 401 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c74f7268-cf80-461e-adbb-62186f73d6c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c74f7268-cf80-461e-adbb-62186f73d6c8"}
```
