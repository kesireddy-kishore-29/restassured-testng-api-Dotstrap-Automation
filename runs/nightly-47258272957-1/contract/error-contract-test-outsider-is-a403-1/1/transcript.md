# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 56 | `qa-06cfdc1d-abb0-4b21-a15c-7077ad068db0` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-e80d7a57-1ef4-4f56-9665-6e339463be7f` |
| 3 | `POST /v1/accounts` | 201 | 40 | `qa-0eb3eda3-c31a-4408-bbb7-e830d176cf57` |
| 4 | `POST /v1/auth/token` | 200 | 29 | `qa-72da3561-a7a0-4757-bd52-fb07e00efb1e` |
| 5 | `POST /v1/conversations` | 201 | 9 | `qa-e4e63e46-7198-42ac-8407-da62157ba819` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-7141b262-655a-48d9-b95e-3e3f06b5251c` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 15 | `qa-b193a66a-a246-49d9-a691-bdda173e3b62` |
| 8 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-584ea00d-a860-4686-a3af-648707cd766a` |
| 9 | `POST /v1/auth/token` | 401 | 27 | `qa-ad8cfe4e-00f8-49f3-8c5f-f0241b7ee5d5` |
| 10 | `POST /v1/auth/token` | 200 | 46 | `qa-ee036413-f6a2-4ecc-ad75-e3b5c347ec26` |
| 11 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-13775f10-a1f4-45fa-99c9-02c8b9b4030b` |
| 12 | `POST /v1/auth/token` | 401 | 61 | `qa-28f47c9e-8335-48dd-87bb-7c9fec9b4d37` |
| 13 | `DELETE /v1/accounts/me` | 204 | 45 | `qa-367a70e1-1c99-464d-b636-06cdc063c859` |
| 14 | `POST /v1/auth/token` | 401 | 17 | `qa-677a8137-dc27-4ad3-b4cc-9143b113b21d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-06cfdc1d-abb0-4b21-a15c-7077ad068db0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06cfdc1d-abb0-4b21-a15c-7077ad068db0
Content-Type: application/json

--- request body ---
{"handle":"qa-08d0ab5763f4","displayName":"QA 08d0ab5763f4","password":"****","region":"eu"}

--- response: 201 in 56 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-06cfdc1d-abb0-4b21-a15c-7077ad068db0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 9
Location: /v1/accounts/qa-08d0ab5763f4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f8a12ca1-7096-46ad-acc3-a94fcdf84e0a","handle":"qa-08d0ab5763f4","displayName":"QA 08d0ab5763f4","region":"eu","role":"user","createdAt":"2026-12-04T03:19:53.089634832Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e80d7a57-1ef4-4f56-9665-6e339463be7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e80d7a57-1ef4-4f56-9665-6e339463be7f
Content-Type: application/json

--- request body ---
{"handle":"qa-f4e0aeb5cefe","displayName":"QA f4e0aeb5cefe","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-e80d7a57-1ef4-4f56-9665-6e339463be7f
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
Location: /v1/accounts/qa-f4e0aeb5cefe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b9f1775c-9e78-4fcb-8ff2-ca62539ca84a","handle":"qa-f4e0aeb5cefe","displayName":"QA f4e0aeb5cefe","region":"eu","role":"user","createdAt":"2026-12-04T03:19:53.152537370Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-0eb3eda3-c31a-4408-bbb7-e830d176cf57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0eb3eda3-c31a-4408-bbb7-e830d176cf57
Content-Type: application/json

--- request body ---
{"handle":"qa-298ba8479bf7","displayName":"QA 298ba8479bf7","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-0eb3eda3-c31a-4408-bbb7-e830d176cf57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Location: /v1/accounts/qa-298ba8479bf7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_99e0a6c7-6ad4-48f8-9a07-993e6f553742","handle":"qa-298ba8479bf7","displayName":"QA 298ba8479bf7","region":"eu","role":"user","createdAt":"2026-12-04T03:19:53.206203110Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-72da3561-a7a0-4757-bd52-fb07e00efb1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72da3561-a7a0-4757-bd52-fb07e00efb1e
Content-Type: application/json

--- request body ---
{"handle":"qa-08d0ab5763f4","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-72da3561-a7a0-4757-bd52-fb07e00efb1e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f8a12ca1-7096-46ad-acc3-a94fcdf84e0a"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-e4e63e46-7198-42ac-8407-da62157ba819

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4e63e46-7198-42ac-8407-da62157ba819
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f4e0aeb5cefe","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4e63e46-7198-42ac-8407-da62157ba819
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
Location: /v1/conversations/cnv_df588d77-d542-4ea1-8483-ff747016e5e1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_df588d77-d542-4ea1-8483-ff747016e5e1","subject":"Error contract","status":"open","region":"eu","participants":["qa-08d0ab5763f4","qa-f4e0aeb5cefe"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:53.275924230Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7141b262-655a-48d9-b95e-3e3f06b5251c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7141b262-655a-48d9-b95e-3e3f06b5251c
Content-Type: application/json

--- request body ---
{"handle":"qa-298ba8479bf7","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-7141b262-655a-48d9-b95e-3e3f06b5251c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_99e0a6c7-6ad4-48f8-9a07-993e6f553742"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_df588d77-d542-4ea1-8483-ff747016e5e1/messages
correlation: qa-b193a66a-a246-49d9-a691-bdda173e3b62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b193a66a-a246-49d9-a691-bdda173e3b62
Content-Type: application/json

--- response: 403 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b193a66a-a246-49d9-a691-bdda173e3b62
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_df588d77-d542-4ea1-8483-ff747016e5e1/messages","correlationId":"qa-b193a66a-a246-49d9-a691-bdda173e3b62"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-584ea00d-a860-4686-a3af-648707cd766a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-584ea00d-a860-4686-a3af-648707cd766a
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-584ea00d-a860-4686-a3af-648707cd766a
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
correlation: qa-ad8cfe4e-00f8-49f3-8c5f-f0241b7ee5d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad8cfe4e-00f8-49f3-8c5f-f0241b7ee5d5
Content-Type: application/json

--- request body ---
{"handle":"qa-298ba8479bf7","password":"****"}

--- response: 401 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad8cfe4e-00f8-49f3-8c5f-f0241b7ee5d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ad8cfe4e-00f8-49f3-8c5f-f0241b7ee5d5"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-ee036413-f6a2-4ecc-ad75-e3b5c347ec26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee036413-f6a2-4ecc-ad75-e3b5c347ec26
Content-Type: application/json

--- request body ---
{"handle":"qa-f4e0aeb5cefe","password":"****"}

--- response: 200 in 46 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee036413-f6a2-4ecc-ad75-e3b5c347ec26
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b9f1775c-9e78-4fcb-8ff2-ca62539ca84a"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-13775f10-a1f4-45fa-99c9-02c8b9b4030b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13775f10-a1f4-45fa-99c9-02c8b9b4030b
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-13775f10-a1f4-45fa-99c9-02c8b9b4030b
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
correlation: qa-28f47c9e-8335-48dd-87bb-7c9fec9b4d37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28f47c9e-8335-48dd-87bb-7c9fec9b4d37
Content-Type: application/json

--- request body ---
{"handle":"qa-f4e0aeb5cefe","password":"****"}

--- response: 401 in 61 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28f47c9e-8335-48dd-87bb-7c9fec9b4d37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-28f47c9e-8335-48dd-87bb-7c9fec9b4d37"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-367a70e1-1c99-464d-b636-06cdc063c859

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-367a70e1-1c99-464d-b636-06cdc063c859
Content-Type: application/json

--- response: 204 in 45 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-367a70e1-1c99-464d-b636-06cdc063c859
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
correlation: qa-677a8137-dc27-4ad3-b4cc-9143b113b21d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-677a8137-dc27-4ad3-b4cc-9143b113b21d
Content-Type: application/json

--- request body ---
{"handle":"qa-08d0ab5763f4","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-677a8137-dc27-4ad3-b4cc-9143b113b21d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-677a8137-dc27-4ad3-b4cc-9143b113b21d"}
```
