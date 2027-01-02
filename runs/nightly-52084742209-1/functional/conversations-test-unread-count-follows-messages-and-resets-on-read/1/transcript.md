# Transcript: Unread counts follow messages and reset when read

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#unreadCountFollowsMessagesAndResetsOnRead` |
| Features | FEAT-CONV-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 13 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 430 | `qa-d2f05eaf-9153-44ca-87a1-8c4ac2609ad9` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-00082ff8-0e9a-4dda-919e-1aba280bfb58` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-d43c4207-6334-4138-8cb9-471cd74f5500` |
| 4 | `POST /v1/conversations` | 201 | 64 | `qa-6389749b-4e78-4538-8554-20bbe1756982` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 31 | `qa-ce32918c-6dcf-41cb-b1ab-0f9327835f6c` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-4e8a7a76-8729-4ee3-8601-7cd128844fda` |
| 7 | `GET /v1/conversations/{id}` | 200 | 20 | `qa-1f8c4c62-e4fa-4d06-8bb0-24351d63a66c` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 16 | `qa-f1343a02-bf61-46d2-8a48-27414ed4ab43` |
| 9 | `GET /v1/conversations/{id}` | 200 | 7 | `qa-e0c303e6-662e-49ed-8d85-b2cd392580e5` |
| 10 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-943b405f-dd03-4c79-ab65-27735d59479f` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-a462cab3-1cfe-4e45-b7cc-a8dec6015f27` |
| 12 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-094b577b-a2c4-4023-aa73-a8b467eafc5b` |
| 13 | `POST /v1/auth/token` | 401 | 13 | `qa-211e2ea5-d887-450b-862b-953c63153ff0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d2f05eaf-9153-44ca-87a1-8c4ac2609ad9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2f05eaf-9153-44ca-87a1-8c4ac2609ad9
Content-Type: application/json

--- request body ---
{"handle":"qa-b236d42beb3a","displayName":"QA b236d42beb3a","password":"****","region":"eu"}

--- response: 201 in 430 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2f05eaf-9153-44ca-87a1-8c4ac2609ad9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-b236d42beb3a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6f65fcb4-fd09-4c46-bd52-1a1011b9521a","handle":"qa-b236d42beb3a","displayName":"QA b236d42beb3a","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.535469924Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-00082ff8-0e9a-4dda-919e-1aba280bfb58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00082ff8-0e9a-4dda-919e-1aba280bfb58
Content-Type: application/json

--- request body ---
{"handle":"qa-9a19fea069c2","displayName":"QA 9a19fea069c2","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-00082ff8-0e9a-4dda-919e-1aba280bfb58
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
Location: /v1/accounts/qa-9a19fea069c2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_04f50ae7-9038-4dc4-a472-bcadee844685","handle":"qa-9a19fea069c2","displayName":"QA 9a19fea069c2","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.943182144Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d43c4207-6334-4138-8cb9-471cd74f5500

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d43c4207-6334-4138-8cb9-471cd74f5500
Content-Type: application/json

--- request body ---
{"handle":"qa-b236d42beb3a","password":"****"}

--- response: 200 in 32 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-d43c4207-6334-4138-8cb9-471cd74f5500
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6f65fcb4-fd09-4c46-bd52-1a1011b9521a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6389749b-4e78-4538-8554-20bbe1756982

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6389749b-4e78-4538-8554-20bbe1756982
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9a19fea069c2","subject":"Updates","message":"First"}

--- response: 201 in 64 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-6389749b-4e78-4538-8554-20bbe1756982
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
Location: /v1/conversations/cnv_052b4ade-fb72-476e-9f45-387106e37b45
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_052b4ade-fb72-476e-9f45-387106e37b45","subject":"Updates","status":"open","region":"eu","participants":["qa-b236d42beb3a","qa-9a19fea069c2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:10.088931568Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_052b4ade-fb72-476e-9f45-387106e37b45/messages
correlation: qa-ce32918c-6dcf-41cb-b1ab-0f9327835f6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce32918c-6dcf-41cb-b1ab-0f9327835f6c
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 31 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce32918c-6dcf-41cb-b1ab-0f9327835f6c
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
Content-Length: 197

{"id":"msg_dafad5cb-91db-403a-91bc-e43da077ba7e","conversationId":"cnv_052b4ade-fb72-476e-9f45-387106e37b45","sender":"qa-b236d42beb3a","body":"Second","createdAt":"2026-12-27T08:59:10.230106325Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4e8a7a76-8729-4ee3-8601-7cd128844fda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e8a7a76-8729-4ee3-8601-7cd128844fda
Content-Type: application/json

--- request body ---
{"handle":"qa-9a19fea069c2","password":"****"}

--- response: 200 in 30 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e8a7a76-8729-4ee3-8601-7cd128844fda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_04f50ae7-9038-4dc4-a472-bcadee844685"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_052b4ade-fb72-476e-9f45-387106e37b45
correlation: qa-1f8c4c62-e4fa-4d06-8bb0-24351d63a66c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f8c4c62-e4fa-4d06-8bb0-24351d63a66c
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f8c4c62-e4fa-4d06-8bb0-24351d63a66c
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
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_052b4ade-fb72-476e-9f45-387106e37b45","subject":"Updates","status":"open","region":"eu","participants":["qa-b236d42beb3a","qa-9a19fea069c2"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-27T08:59:10.088931568Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_052b4ade-fb72-476e-9f45-387106e37b45/read
correlation: qa-f1343a02-bf61-46d2-8a48-27414ed4ab43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1343a02-bf61-46d2-8a48-27414ed4ab43
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1343a02-bf61-46d2-8a48-27414ed4ab43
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
Content-Length: 77

{"conversationId":"cnv_052b4ade-fb72-476e-9f45-387106e37b45","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_052b4ade-fb72-476e-9f45-387106e37b45
correlation: qa-e0c303e6-662e-49ed-8d85-b2cd392580e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0c303e6-662e-49ed-8d85-b2cd392580e5
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0c303e6-662e-49ed-8d85-b2cd392580e5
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
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_052b4ade-fb72-476e-9f45-387106e37b45","subject":"Updates","status":"open","region":"eu","participants":["qa-b236d42beb3a","qa-9a19fea069c2"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-27T08:59:10.088931568Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-943b405f-dd03-4c79-ab65-27735d59479f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-943b405f-dd03-4c79-ab65-27735d59479f
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-943b405f-dd03-4c79-ab65-27735d59479f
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-a462cab3-1cfe-4e45-b7cc-a8dec6015f27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a462cab3-1cfe-4e45-b7cc-a8dec6015f27
Content-Type: application/json

--- request body ---
{"handle":"qa-9a19fea069c2","password":"****"}

--- response: 401 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a462cab3-1cfe-4e45-b7cc-a8dec6015f27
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a462cab3-1cfe-4e45-b7cc-a8dec6015f27"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-094b577b-a2c4-4023-aa73-a8b467eafc5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-094b577b-a2c4-4023-aa73-a8b467eafc5b
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-094b577b-a2c4-4023-aa73-a8b467eafc5b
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

## 13. POST /v1/auth/token

```text
#13 POST http://localhost:7070/v1/auth/token
correlation: qa-211e2ea5-d887-450b-862b-953c63153ff0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-211e2ea5-d887-450b-862b-953c63153ff0
Content-Type: application/json

--- request body ---
{"handle":"qa-b236d42beb3a","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-211e2ea5-d887-450b-862b-953c63153ff0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-211e2ea5-d887-450b-862b-953c63153ff0"}
```
