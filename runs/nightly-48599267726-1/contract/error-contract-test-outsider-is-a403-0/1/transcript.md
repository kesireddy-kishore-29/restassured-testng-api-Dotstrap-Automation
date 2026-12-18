# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[0]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 110 | `qa-a2f9eaab-3a09-4840-a66b-18013d996561` |
| 2 | `POST /v1/accounts` | 201 | 62 | `qa-d65c584c-491c-4b9b-a63f-819a3078360d` |
| 3 | `POST /v1/accounts` | 201 | 21 | `qa-527e9aaf-17b1-4e5e-9125-3b782d72bc06` |
| 4 | `POST /v1/auth/token` | 200 | 45 | `qa-827d9cef-6682-4a4b-a751-5b8f5334e75b` |
| 5 | `POST /v1/conversations` | 201 | 21 | `qa-ad794cad-564e-493b-b786-989346177c2a` |
| 6 | `POST /v1/auth/token` | 200 | 41 | `qa-771dca22-ea5b-44b6-9fad-37e72fb346bf` |
| 7 | `GET /v1/conversations/{id}` | 403 | 38 | `qa-4e33d587-b0da-4526-88be-669dc10834d6` |
| 8 | `DELETE /v1/accounts/me` | 204 | 60 | `qa-f1930c7e-c97d-4743-8cd9-c0099dc0d10b` |
| 9 | `POST /v1/auth/token` | 401 | 35 | `qa-2c6e9075-0ee2-4d59-a408-1a25b2339d37` |
| 10 | `POST /v1/auth/token` | 200 | 44 | `qa-4ce44cff-89ea-46f1-97dd-e5f8605b540e` |
| 11 | `DELETE /v1/accounts/me` | 204 | 51 | `qa-abb7af09-265a-4026-8ea9-acba57f73a18` |
| 12 | `POST /v1/auth/token` | 401 | 26 | `qa-5f25b18d-a8a1-45dc-8ef2-c04f4dbe7040` |
| 13 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-00d529cf-c444-44e5-a6c1-1432c966b2b8` |
| 14 | `POST /v1/auth/token` | 401 | 27 | `qa-d50de9ae-8b4b-476d-ba31-0b49863ba0f7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a2f9eaab-3a09-4840-a66b-18013d996561

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2f9eaab-3a09-4840-a66b-18013d996561
Content-Type: application/json

--- request body ---
{"handle":"qa-430595039aa5","displayName":"QA 430595039aa5","password":"****","region":"eu"}

--- response: 201 in 110 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2f9eaab-3a09-4840-a66b-18013d996561
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Location: /v1/accounts/qa-430595039aa5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_826e4cec-1624-4512-9027-07e1cf737293","handle":"qa-430595039aa5","displayName":"QA 430595039aa5","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.760471162Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d65c584c-491c-4b9b-a63f-819a3078360d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d65c584c-491c-4b9b-a63f-819a3078360d
Content-Type: application/json

--- request body ---
{"handle":"qa-4b498ff78905","displayName":"QA 4b498ff78905","password":"****","region":"eu"}

--- response: 201 in 62 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d65c584c-491c-4b9b-a63f-819a3078360d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Location: /v1/accounts/qa-4b498ff78905
X-Served-Region: eu
Content-Length: 181

{"id":"acc_99d2db58-d44a-4de8-b843-a203387d77a1","handle":"qa-4b498ff78905","displayName":"QA 4b498ff78905","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.849645394Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-527e9aaf-17b1-4e5e-9125-3b782d72bc06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-527e9aaf-17b1-4e5e-9125-3b782d72bc06
Content-Type: application/json

--- request body ---
{"handle":"qa-14756026659c","displayName":"QA 14756026659c","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-527e9aaf-17b1-4e5e-9125-3b782d72bc06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Location: /v1/accounts/qa-14756026659c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dbcc5eb4-b4f5-4854-a48b-d4589be8d2f4","handle":"qa-14756026659c","displayName":"QA 14756026659c","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.907461069Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-827d9cef-6682-4a4b-a751-5b8f5334e75b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-827d9cef-6682-4a4b-a751-5b8f5334e75b
Content-Type: application/json

--- request body ---
{"handle":"qa-430595039aa5","password":"****"}

--- response: 200 in 45 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-827d9cef-6682-4a4b-a751-5b8f5334e75b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_826e4cec-1624-4512-9027-07e1cf737293"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-ad794cad-564e-493b-b786-989346177c2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad794cad-564e-493b-b786-989346177c2a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4b498ff78905","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad794cad-564e-493b-b786-989346177c2a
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
Location: /v1/conversations/cnv_8774c0b6-cb93-4319-9944-d74e50e9c275
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8774c0b6-cb93-4319-9944-d74e50e9c275","subject":"Error contract","status":"open","region":"eu","participants":["qa-430595039aa5","qa-4b498ff78905"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:20.021134768Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-771dca22-ea5b-44b6-9fad-37e72fb346bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-771dca22-ea5b-44b6-9fad-37e72fb346bf
Content-Type: application/json

--- request body ---
{"handle":"qa-14756026659c","password":"****"}

--- response: 200 in 41 ms ---
Date: Thu, 10 Dec 2026 16:58:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-771dca22-ea5b-44b6-9fad-37e72fb346bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dbcc5eb4-b4f5-4854-a48b-d4589be8d2f4"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_8774c0b6-cb93-4319-9944-d74e50e9c275
correlation: qa-4e33d587-b0da-4526-88be-669dc10834d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e33d587-b0da-4526-88be-669dc10834d6
Content-Type: application/json

--- response: 403 in 38 ms ---
Date: Thu, 10 Dec 2026 16:58:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e33d587-b0da-4526-88be-669dc10834d6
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_8774c0b6-cb93-4319-9944-d74e50e9c275","correlationId":"qa-4e33d587-b0da-4526-88be-669dc10834d6"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f1930c7e-c97d-4743-8cd9-c0099dc0d10b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1930c7e-c97d-4743-8cd9-c0099dc0d10b
Content-Type: application/json

--- response: 204 in 60 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f1930c7e-c97d-4743-8cd9-c0099dc0d10b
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-2c6e9075-0ee2-4d59-a408-1a25b2339d37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c6e9075-0ee2-4d59-a408-1a25b2339d37
Content-Type: application/json

--- request body ---
{"handle":"qa-14756026659c","password":"****"}

--- response: 401 in 35 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c6e9075-0ee2-4d59-a408-1a25b2339d37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2c6e9075-0ee2-4d59-a408-1a25b2339d37"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-4ce44cff-89ea-46f1-97dd-e5f8605b540e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ce44cff-89ea-46f1-97dd-e5f8605b540e
Content-Type: application/json

--- request body ---
{"handle":"qa-4b498ff78905","password":"****"}

--- response: 200 in 44 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ce44cff-89ea-46f1-97dd-e5f8605b540e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_99d2db58-d44a-4de8-b843-a203387d77a1"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-abb7af09-265a-4026-8ea9-acba57f73a18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abb7af09-265a-4026-8ea9-acba57f73a18
Content-Type: application/json

--- response: 204 in 51 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-abb7af09-265a-4026-8ea9-acba57f73a18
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-5f25b18d-a8a1-45dc-8ef2-c04f4dbe7040

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f25b18d-a8a1-45dc-8ef2-c04f4dbe7040
Content-Type: application/json

--- request body ---
{"handle":"qa-4b498ff78905","password":"****"}

--- response: 401 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5f25b18d-a8a1-45dc-8ef2-c04f4dbe7040
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5f25b18d-a8a1-45dc-8ef2-c04f4dbe7040"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-00d529cf-c444-44e5-a6c1-1432c966b2b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00d529cf-c444-44e5-a6c1-1432c966b2b8
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-00d529cf-c444-44e5-a6c1-1432c966b2b8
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-d50de9ae-8b4b-476d-ba31-0b49863ba0f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d50de9ae-8b4b-476d-ba31-0b49863ba0f7
Content-Type: application/json

--- request body ---
{"handle":"qa-430595039aa5","password":"****"}

--- response: 401 in 27 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d50de9ae-8b4b-476d-ba31-0b49863ba0f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d50de9ae-8b4b-476d-ba31-0b49863ba0f7"}
```
