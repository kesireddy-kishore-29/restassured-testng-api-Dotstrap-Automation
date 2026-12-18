# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[4]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-5266dbb0-0047-4d09-9c10-e7b4c8da4b5e` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-0b9c7755-2434-4631-a656-85c9e6979b35` |
| 3 | `POST /v1/accounts` | 201 | 44 | `qa-abcd7d1b-9789-457a-8e5b-4c807067980c` |
| 4 | `POST /v1/auth/token` | 200 | 32 | `qa-4ca44259-897f-418d-b977-536a1c727c23` |
| 5 | `POST /v1/conversations` | 201 | 25 | `qa-ca474332-7fc1-4887-912b-46c0e75116a1` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-927c4c86-4ff9-4c1e-a628-c79803a697d8` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 56 | `qa-3c49342d-519d-40f2-bb6c-46d6efb4d0fb` |
| 8 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-dfd17c5e-d894-4d48-8bf2-25b306553aa8` |
| 9 | `POST /v1/auth/token` | 401 | 31 | `qa-0b188c36-c977-4a72-9a30-b4c47b82aed7` |
| 10 | `POST /v1/auth/token` | 200 | 33 | `qa-404b8fcc-d5f9-4090-8254-637c24aada01` |
| 11 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-ecad42ef-058f-41b1-9190-c90735180560` |
| 12 | `POST /v1/auth/token` | 401 | 17 | `qa-b11a1491-7552-491f-81b6-a69c72ee597f` |
| 13 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-0d08ba5a-527d-4a44-83ac-830c44914659` |
| 14 | `POST /v1/auth/token` | 401 | 14 | `qa-42cf5241-c0a1-4264-9133-74ba89d338c9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5266dbb0-0047-4d09-9c10-e7b4c8da4b5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5266dbb0-0047-4d09-9c10-e7b4c8da4b5e
Content-Type: application/json

--- request body ---
{"handle":"qa-e4c6fa2f1878","displayName":"QA e4c6fa2f1878","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-5266dbb0-0047-4d09-9c10-e7b4c8da4b5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Location: /v1/accounts/qa-e4c6fa2f1878
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fe6e6603-0581-4a0b-a2de-b1b4e74cb556","handle":"qa-e4c6fa2f1878","displayName":"QA e4c6fa2f1878","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.487749999Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0b9c7755-2434-4631-a656-85c9e6979b35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b9c7755-2434-4631-a656-85c9e6979b35
Content-Type: application/json

--- request body ---
{"handle":"qa-0002fd9cef5d","displayName":"QA 0002fd9cef5d","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b9c7755-2434-4631-a656-85c9e6979b35
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 7
Location: /v1/accounts/qa-0002fd9cef5d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bd103877-99bc-4103-8441-e08007f5ff41","handle":"qa-0002fd9cef5d","displayName":"QA 0002fd9cef5d","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.555761015Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-abcd7d1b-9789-457a-8e5b-4c807067980c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abcd7d1b-9789-457a-8e5b-4c807067980c
Content-Type: application/json

--- request body ---
{"handle":"qa-f4d251a94599","displayName":"QA f4d251a94599","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-abcd7d1b-9789-457a-8e5b-4c807067980c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 7
Location: /v1/accounts/qa-f4d251a94599
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b3c3d85d-a820-477b-8b12-18d822f6f76a","handle":"qa-f4d251a94599","displayName":"QA f4d251a94599","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.607766946Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-4ca44259-897f-418d-b977-536a1c727c23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ca44259-897f-418d-b977-536a1c727c23
Content-Type: application/json

--- request body ---
{"handle":"qa-e4c6fa2f1878","password":"****"}

--- response: 200 in 32 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ca44259-897f-418d-b977-536a1c727c23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe6e6603-0581-4a0b-a2de-b1b4e74cb556"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-ca474332-7fc1-4887-912b-46c0e75116a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca474332-7fc1-4887-912b-46c0e75116a1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0002fd9cef5d","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca474332-7fc1-4887-912b-46c0e75116a1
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
Location: /v1/conversations/cnv_d6f4c5b6-2db0-4c89-9346-002182378530
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d6f4c5b6-2db0-4c89-9346-002182378530","subject":"Error contract","status":"open","region":"eu","participants":["qa-e4c6fa2f1878","qa-0002fd9cef5d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:17.715794718Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-927c4c86-4ff9-4c1e-a628-c79803a697d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-927c4c86-4ff9-4c1e-a628-c79803a697d8
Content-Type: application/json

--- request body ---
{"handle":"qa-f4d251a94599","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-927c4c86-4ff9-4c1e-a628-c79803a697d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b3c3d85d-a820-477b-8b12-18d822f6f76a"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_d6f4c5b6-2db0-4c89-9346-002182378530/close
correlation: qa-3c49342d-519d-40f2-bb6c-46d6efb4d0fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c49342d-519d-40f2-bb6c-46d6efb4d0fb
Content-Type: application/json

--- response: 403 in 56 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c49342d-519d-40f2-bb6c-46d6efb4d0fb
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
Content-Length: 291

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_d6f4c5b6-2db0-4c89-9346-002182378530/close","correlationId":"qa-3c49342d-519d-40f2-bb6c-46d6efb4d0fb"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dfd17c5e-d894-4d48-8bf2-25b306553aa8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfd17c5e-d894-4d48-8bf2-25b306553aa8
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dfd17c5e-d894-4d48-8bf2-25b306553aa8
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-0b188c36-c977-4a72-9a30-b4c47b82aed7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b188c36-c977-4a72-9a30-b4c47b82aed7
Content-Type: application/json

--- request body ---
{"handle":"qa-f4d251a94599","password":"****"}

--- response: 401 in 31 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b188c36-c977-4a72-9a30-b4c47b82aed7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0b188c36-c977-4a72-9a30-b4c47b82aed7"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-404b8fcc-d5f9-4090-8254-637c24aada01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-404b8fcc-d5f9-4090-8254-637c24aada01
Content-Type: application/json

--- request body ---
{"handle":"qa-0002fd9cef5d","password":"****"}

--- response: 200 in 33 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-404b8fcc-d5f9-4090-8254-637c24aada01
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bd103877-99bc-4103-8441-e08007f5ff41"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ecad42ef-058f-41b1-9190-c90735180560

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecad42ef-058f-41b1-9190-c90735180560
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ecad42ef-058f-41b1-9190-c90735180560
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
correlation: qa-b11a1491-7552-491f-81b6-a69c72ee597f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b11a1491-7552-491f-81b6-a69c72ee597f
Content-Type: application/json

--- request body ---
{"handle":"qa-0002fd9cef5d","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b11a1491-7552-491f-81b6-a69c72ee597f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b11a1491-7552-491f-81b6-a69c72ee597f"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0d08ba5a-527d-4a44-83ac-830c44914659

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d08ba5a-527d-4a44-83ac-830c44914659
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0d08ba5a-527d-4a44-83ac-830c44914659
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-42cf5241-c0a1-4264-9133-74ba89d338c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42cf5241-c0a1-4264-9133-74ba89d338c9
Content-Type: application/json

--- request body ---
{"handle":"qa-e4c6fa2f1878","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-42cf5241-c0a1-4264-9133-74ba89d338c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-42cf5241-c0a1-4264-9133-74ba89d338c9"}
```
