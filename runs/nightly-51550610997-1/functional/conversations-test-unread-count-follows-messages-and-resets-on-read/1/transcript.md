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
| 1 | `POST /v1/accounts` | 201 | 374 | `qa-70694551-6a94-4171-b182-619bfe2d7723` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-168cde3b-b5d5-4350-ad5b-2757f45acc59` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-a188caa4-216b-42fc-8dd8-64490f9ed0d0` |
| 4 | `POST /v1/conversations` | 201 | 56 | `qa-02afe456-9737-4b4b-8e54-10e28626ace7` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 41 | `qa-6bb7d916-1804-40dc-a544-c599c6c9ef68` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-eff07e87-6212-43f4-9b12-5c80e136a5de` |
| 7 | `GET /v1/conversations/{id}` | 200 | 16 | `qa-05cc3d27-50c7-4740-bedb-1d350ae2ecc6` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 12 | `qa-555626b1-a3b8-4b0f-9fee-6fc82d01a1db` |
| 9 | `GET /v1/conversations/{id}` | 200 | 14 | `qa-c760741d-401f-4c7b-8306-50f7c247c910` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-7111ef23-b9a7-4810-8757-f199e0eb0ebe` |
| 11 | `POST /v1/auth/token` | 401 | 13 | `qa-e1af9bcb-447d-42b9-abc3-14ec07800873` |
| 12 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-de40b538-b7c3-4999-9c3f-b95dfde26da7` |
| 13 | `POST /v1/auth/token` | 401 | 5 | `qa-2c217ad2-4600-4cb4-8a78-f3b6e6372b82` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-70694551-6a94-4171-b182-619bfe2d7723

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70694551-6a94-4171-b182-619bfe2d7723
Content-Type: application/json

--- request body ---
{"handle":"qa-e55cca6e4343","displayName":"QA e55cca6e4343","password":"****","region":"eu"}

--- response: 201 in 374 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-70694551-6a94-4171-b182-619bfe2d7723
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
Location: /v1/accounts/qa-e55cca6e4343
X-Served-Region: eu
Content-Length: 181

{"id":"acc_801de135-cfd9-452b-a73a-273802b1714c","handle":"qa-e55cca6e4343","displayName":"QA e55cca6e4343","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.166097600Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-168cde3b-b5d5-4350-ad5b-2757f45acc59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-168cde3b-b5d5-4350-ad5b-2757f45acc59
Content-Type: application/json

--- request body ---
{"handle":"qa-4ef2f772d764","displayName":"QA 4ef2f772d764","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-168cde3b-b5d5-4350-ad5b-2757f45acc59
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
Location: /v1/accounts/qa-4ef2f772d764
X-Served-Region: eu
Content-Length: 181

{"id":"acc_51d552e6-b7ed-443d-ad46-6359a7b882e7","handle":"qa-4ef2f772d764","displayName":"QA 4ef2f772d764","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.476925988Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a188caa4-216b-42fc-8dd8-64490f9ed0d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a188caa4-216b-42fc-8dd8-64490f9ed0d0
Content-Type: application/json

--- request body ---
{"handle":"qa-e55cca6e4343","password":"****"}

--- response: 200 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-a188caa4-216b-42fc-8dd8-64490f9ed0d0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_801de135-cfd9-452b-a73a-273802b1714c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-02afe456-9737-4b4b-8e54-10e28626ace7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02afe456-9737-4b4b-8e54-10e28626ace7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4ef2f772d764","subject":"Updates","message":"First"}

--- response: 201 in 56 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-02afe456-9737-4b4b-8e54-10e28626ace7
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
Location: /v1/conversations/cnv_999bc891-f16f-4fde-b3b8-83eadcdc56ae
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_999bc891-f16f-4fde-b3b8-83eadcdc56ae","subject":"Updates","status":"open","region":"eu","participants":["qa-e55cca6e4343","qa-4ef2f772d764"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:09.587204175Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_999bc891-f16f-4fde-b3b8-83eadcdc56ae/messages
correlation: qa-6bb7d916-1804-40dc-a544-c599c6c9ef68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bb7d916-1804-40dc-a544-c599c6c9ef68
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 41 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-6bb7d916-1804-40dc-a544-c599c6c9ef68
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

{"id":"msg_cc6d47b0-ebf1-4426-a513-a5495c712fe1","conversationId":"cnv_999bc891-f16f-4fde-b3b8-83eadcdc56ae","sender":"qa-e55cca6e4343","body":"Second","createdAt":"2026-12-24T08:59:09.671541514Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-eff07e87-6212-43f4-9b12-5c80e136a5de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eff07e87-6212-43f4-9b12-5c80e136a5de
Content-Type: application/json

--- request body ---
{"handle":"qa-4ef2f772d764","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-eff07e87-6212-43f4-9b12-5c80e136a5de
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_51d552e6-b7ed-443d-ad46-6359a7b882e7"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_999bc891-f16f-4fde-b3b8-83eadcdc56ae
correlation: qa-05cc3d27-50c7-4740-bedb-1d350ae2ecc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05cc3d27-50c7-4740-bedb-1d350ae2ecc6
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-05cc3d27-50c7-4740-bedb-1d350ae2ecc6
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

{"id":"cnv_999bc891-f16f-4fde-b3b8-83eadcdc56ae","subject":"Updates","status":"open","region":"eu","participants":["qa-e55cca6e4343","qa-4ef2f772d764"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-24T08:59:09.587204175Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_999bc891-f16f-4fde-b3b8-83eadcdc56ae/read
correlation: qa-555626b1-a3b8-4b0f-9fee-6fc82d01a1db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-555626b1-a3b8-4b0f-9fee-6fc82d01a1db
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-555626b1-a3b8-4b0f-9fee-6fc82d01a1db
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

{"conversationId":"cnv_999bc891-f16f-4fde-b3b8-83eadcdc56ae","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_999bc891-f16f-4fde-b3b8-83eadcdc56ae
correlation: qa-c760741d-401f-4c7b-8306-50f7c247c910

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c760741d-401f-4c7b-8306-50f7c247c910
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-c760741d-401f-4c7b-8306-50f7c247c910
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

{"id":"cnv_999bc891-f16f-4fde-b3b8-83eadcdc56ae","subject":"Updates","status":"open","region":"eu","participants":["qa-e55cca6e4343","qa-4ef2f772d764"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-24T08:59:09.587204175Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7111ef23-b9a7-4810-8757-f199e0eb0ebe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7111ef23-b9a7-4810-8757-f199e0eb0ebe
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7111ef23-b9a7-4810-8757-f199e0eb0ebe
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
correlation: qa-e1af9bcb-447d-42b9-abc3-14ec07800873

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1af9bcb-447d-42b9-abc3-14ec07800873
Content-Type: application/json

--- request body ---
{"handle":"qa-4ef2f772d764","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1af9bcb-447d-42b9-abc3-14ec07800873
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e1af9bcb-447d-42b9-abc3-14ec07800873"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-de40b538-b7c3-4999-9c3f-b95dfde26da7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de40b538-b7c3-4999-9c3f-b95dfde26da7
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-de40b538-b7c3-4999-9c3f-b95dfde26da7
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
correlation: qa-2c217ad2-4600-4cb4-8a78-f3b6e6372b82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c217ad2-4600-4cb4-8a78-f3b6e6372b82
Content-Type: application/json

--- request body ---
{"handle":"qa-e55cca6e4343","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c217ad2-4600-4cb4-8a78-f3b6e6372b82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2c217ad2-4600-4cb4-8a78-f3b6e6372b82"}
```
