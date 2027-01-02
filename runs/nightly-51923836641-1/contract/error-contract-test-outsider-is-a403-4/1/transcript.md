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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-2bf1070c-7a0c-4727-9f43-791ce50c994f` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-35ea07db-2025-48b3-b2ec-09f81331be2e` |
| 3 | `POST /v1/accounts` | 201 | 83 | `qa-2e491e25-8e1a-450e-9ee5-61504668d18a` |
| 4 | `POST /v1/auth/token` | 200 | 36 | `qa-146d1d11-bce4-4b9a-82fd-35831480e4a7` |
| 5 | `POST /v1/conversations` | 201 | 34 | `qa-f9cee391-758c-43a9-906b-196907fd8c65` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-ed5ce300-1881-496d-a274-2bbaa39233c2` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 21 | `qa-5be38983-b4c9-4c67-8f94-d3de6b055391` |
| 8 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-1a24d4f9-0739-44fb-b149-15827a42003e` |
| 9 | `POST /v1/auth/token` | 401 | 78 | `qa-70c2d153-1613-4b71-820b-0e36d6d5f0b2` |
| 10 | `POST /v1/auth/token` | 200 | 40 | `qa-8cc2d907-36d0-4f04-a703-8e5f1f96c1e1` |
| 11 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-9b0e8689-308f-432f-ae49-efec0b3ef746` |
| 12 | `POST /v1/auth/token` | 401 | 20 | `qa-778282ba-a866-4c12-846e-cb5279b32472` |
| 13 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-fd219884-1e4c-4149-8d58-a2be25d69a2e` |
| 14 | `POST /v1/auth/token` | 401 | 21 | `qa-6b80e624-65b0-479f-8a98-09b3680cda18` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2bf1070c-7a0c-4727-9f43-791ce50c994f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bf1070c-7a0c-4727-9f43-791ce50c994f
Content-Type: application/json

--- request body ---
{"handle":"qa-3031dcc423c1","displayName":"QA 3031dcc423c1","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bf1070c-7a0c-4727-9f43-791ce50c994f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 8
Location: /v1/accounts/qa-3031dcc423c1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_32d30b64-5264-41d8-a497-661fcecee246","handle":"qa-3031dcc423c1","displayName":"QA 3031dcc423c1","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.747152976Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-35ea07db-2025-48b3-b2ec-09f81331be2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35ea07db-2025-48b3-b2ec-09f81331be2e
Content-Type: application/json

--- request body ---
{"handle":"qa-4e332f05128e","displayName":"QA 4e332f05128e","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-35ea07db-2025-48b3-b2ec-09f81331be2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 8
Location: /v1/accounts/qa-4e332f05128e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6f1949eb-1f67-44e6-840e-7c86b455a7ae","handle":"qa-4e332f05128e","displayName":"QA 4e332f05128e","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.803448490Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-2e491e25-8e1a-450e-9ee5-61504668d18a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e491e25-8e1a-450e-9ee5-61504668d18a
Content-Type: application/json

--- request body ---
{"handle":"qa-b7beeb0c715d","displayName":"QA b7beeb0c715d","password":"****","region":"eu"}

--- response: 201 in 83 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e491e25-8e1a-450e-9ee5-61504668d18a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 8
Location: /v1/accounts/qa-b7beeb0c715d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9bfded36-c918-4610-9479-796db292398f","handle":"qa-b7beeb0c715d","displayName":"QA b7beeb0c715d","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.927450595Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-146d1d11-bce4-4b9a-82fd-35831480e4a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-146d1d11-bce4-4b9a-82fd-35831480e4a7
Content-Type: application/json

--- request body ---
{"handle":"qa-3031dcc423c1","password":"****"}

--- response: 200 in 36 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-146d1d11-bce4-4b9a-82fd-35831480e4a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_32d30b64-5264-41d8-a497-661fcecee246"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-f9cee391-758c-43a9-906b-196907fd8c65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9cee391-758c-43a9-906b-196907fd8c65
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4e332f05128e","subject":"Error contract","message":"Hi"}

--- response: 201 in 34 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9cee391-758c-43a9-906b-196907fd8c65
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
Location: /v1/conversations/cnv_407fb137-0b5b-41ca-9ca3-6a891a20f3c8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_407fb137-0b5b-41ca-9ca3-6a891a20f3c8","subject":"Error contract","status":"open","region":"eu","participants":["qa-3031dcc423c1","qa-4e332f05128e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.047925421Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ed5ce300-1881-496d-a274-2bbaa39233c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed5ce300-1881-496d-a274-2bbaa39233c2
Content-Type: application/json

--- request body ---
{"handle":"qa-b7beeb0c715d","password":"****"}

--- response: 200 in 42 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed5ce300-1881-496d-a274-2bbaa39233c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9bfded36-c918-4610-9479-796db292398f"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_407fb137-0b5b-41ca-9ca3-6a891a20f3c8/close
correlation: qa-5be38983-b4c9-4c67-8f94-d3de6b055391

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5be38983-b4c9-4c67-8f94-d3de6b055391
Content-Type: application/json

--- response: 403 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5be38983-b4c9-4c67-8f94-d3de6b055391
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_407fb137-0b5b-41ca-9ca3-6a891a20f3c8/close","correlationId":"qa-5be38983-b4c9-4c67-8f94-d3de6b055391"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1a24d4f9-0739-44fb-b149-15827a42003e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a24d4f9-0739-44fb-b149-15827a42003e
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1a24d4f9-0739-44fb-b149-15827a42003e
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
correlation: qa-70c2d153-1613-4b71-820b-0e36d6d5f0b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70c2d153-1613-4b71-820b-0e36d6d5f0b2
Content-Type: application/json

--- request body ---
{"handle":"qa-b7beeb0c715d","password":"****"}

--- response: 401 in 78 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-70c2d153-1613-4b71-820b-0e36d6d5f0b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-70c2d153-1613-4b71-820b-0e36d6d5f0b2"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-8cc2d907-36d0-4f04-a703-8e5f1f96c1e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cc2d907-36d0-4f04-a703-8e5f1f96c1e1
Content-Type: application/json

--- request body ---
{"handle":"qa-4e332f05128e","password":"****"}

--- response: 200 in 40 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cc2d907-36d0-4f04-a703-8e5f1f96c1e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6f1949eb-1f67-44e6-840e-7c86b455a7ae"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b0e8689-308f-432f-ae49-efec0b3ef746

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b0e8689-308f-432f-ae49-efec0b3ef746
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b0e8689-308f-432f-ae49-efec0b3ef746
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
correlation: qa-778282ba-a866-4c12-846e-cb5279b32472

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-778282ba-a866-4c12-846e-cb5279b32472
Content-Type: application/json

--- request body ---
{"handle":"qa-4e332f05128e","password":"****"}

--- response: 401 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-778282ba-a866-4c12-846e-cb5279b32472
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-778282ba-a866-4c12-846e-cb5279b32472"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fd219884-1e4c-4149-8d58-a2be25d69a2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd219884-1e4c-4149-8d58-a2be25d69a2e
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fd219884-1e4c-4149-8d58-a2be25d69a2e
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
correlation: qa-6b80e624-65b0-479f-8a98-09b3680cda18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b80e624-65b0-479f-8a98-09b3680cda18
Content-Type: application/json

--- request body ---
{"handle":"qa-3031dcc423c1","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b80e624-65b0-479f-8a98-09b3680cda18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6b80e624-65b0-479f-8a98-09b3680cda18"}
```
