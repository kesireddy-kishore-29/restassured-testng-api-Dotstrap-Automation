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
| 1 | `POST /v1/accounts` | 201 | 516 | `qa-f54810ac-15a5-48ac-bca7-088246cdad2c` |
| 2 | `POST /v1/accounts` | 201 | 95 | `qa-2ea3eb48-857c-4d21-ae30-8024f105cb4c` |
| 3 | `POST /v1/accounts` | 201 | 51 | `qa-547c2fbc-a712-40d0-8fc9-0cb45e4c588e` |
| 4 | `POST /v1/auth/token` | 200 | 26 | `qa-1429cdbb-0d11-41f1-b356-f95853535dc0` |
| 5 | `POST /v1/conversations` | 201 | 60 | `qa-bc0ffe1c-0b74-48a2-92b1-046fd915cab9` |
| 6 | `POST /v1/auth/token` | 200 | 59 | `qa-17946ab1-a0c8-42e7-b111-c39ad11a85f4` |
| 7 | `GET /v1/conversations/{id}` | 403 | 18 | `qa-73fa813f-6240-41f7-91e5-01550b500e6e` |
| 8 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-cab37c13-73cc-49c3-ab50-488caea6e9ca` |
| 9 | `POST /v1/auth/token` | 401 | 18 | `qa-c76e5442-f3c3-410d-93cb-860ed9f5efd9` |
| 10 | `POST /v1/auth/token` | 200 | 36 | `qa-01260ab3-015a-45af-90a2-98843d4ddb90` |
| 11 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-c7ae78cf-fb11-43e4-936a-564a12ecef68` |
| 12 | `POST /v1/auth/token` | 401 | 21 | `qa-12d36fdc-c911-4916-ad35-9542549e5433` |
| 13 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-ee21e028-dad2-411b-95a2-b45e4da0d5ba` |
| 14 | `POST /v1/auth/token` | 401 | 22 | `qa-b834025f-6872-476d-8e46-0197cbbfacf9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f54810ac-15a5-48ac-bca7-088246cdad2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f54810ac-15a5-48ac-bca7-088246cdad2c
Content-Type: application/json

--- request body ---
{"handle":"qa-586bd89bbaa9","displayName":"QA 586bd89bbaa9","password":"****","region":"eu"}

--- response: 201 in 516 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-f54810ac-15a5-48ac-bca7-088246cdad2c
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
Location: /v1/accounts/qa-586bd89bbaa9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_383dd9a3-3b0f-4d1f-be23-c7105962e0af","handle":"qa-586bd89bbaa9","displayName":"QA 586bd89bbaa9","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.729353407Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2ea3eb48-857c-4d21-ae30-8024f105cb4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ea3eb48-857c-4d21-ae30-8024f105cb4c
Content-Type: application/json

--- request body ---
{"handle":"qa-392c220d8abd","displayName":"QA 392c220d8abd","password":"****","region":"eu"}

--- response: 201 in 95 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ea3eb48-857c-4d21-ae30-8024f105cb4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Location: /v1/accounts/qa-392c220d8abd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5402a622-2137-47f5-abf7-8afbd5d2e3e1","handle":"qa-392c220d8abd","displayName":"QA 392c220d8abd","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.238022406Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-547c2fbc-a712-40d0-8fc9-0cb45e4c588e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-547c2fbc-a712-40d0-8fc9-0cb45e4c588e
Content-Type: application/json

--- request body ---
{"handle":"qa-8cdbeeb05d6c","displayName":"QA 8cdbeeb05d6c","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-547c2fbc-a712-40d0-8fc9-0cb45e4c588e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Location: /v1/accounts/qa-8cdbeeb05d6c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d5daa8ef-9d6c-41ac-99c4-e4831c111d39","handle":"qa-8cdbeeb05d6c","displayName":"QA 8cdbeeb05d6c","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.325369980Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-1429cdbb-0d11-41f1-b356-f95853535dc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1429cdbb-0d11-41f1-b356-f95853535dc0
Content-Type: application/json

--- request body ---
{"handle":"qa-586bd89bbaa9","password":"****"}

--- response: 200 in 26 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-1429cdbb-0d11-41f1-b356-f95853535dc0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_383dd9a3-3b0f-4d1f-be23-c7105962e0af"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-bc0ffe1c-0b74-48a2-92b1-046fd915cab9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc0ffe1c-0b74-48a2-92b1-046fd915cab9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-392c220d8abd","subject":"Error contract","message":"Hi"}

--- response: 201 in 60 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc0ffe1c-0b74-48a2-92b1-046fd915cab9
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
Location: /v1/conversations/cnv_7f5c3083-72ec-4ac9-b054-0260f7734603
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7f5c3083-72ec-4ac9-b054-0260f7734603","subject":"Error contract","status":"open","region":"eu","participants":["qa-586bd89bbaa9","qa-392c220d8abd"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:53.471434628Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-17946ab1-a0c8-42e7-b111-c39ad11a85f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17946ab1-a0c8-42e7-b111-c39ad11a85f4
Content-Type: application/json

--- request body ---
{"handle":"qa-8cdbeeb05d6c","password":"****"}

--- response: 200 in 59 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-17946ab1-a0c8-42e7-b111-c39ad11a85f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d5daa8ef-9d6c-41ac-99c4-e4831c111d39"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_7f5c3083-72ec-4ac9-b054-0260f7734603
correlation: qa-73fa813f-6240-41f7-91e5-01550b500e6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73fa813f-6240-41f7-91e5-01550b500e6e
Content-Type: application/json

--- response: 403 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73fa813f-6240-41f7-91e5-01550b500e6e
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_7f5c3083-72ec-4ac9-b054-0260f7734603","correlationId":"qa-73fa813f-6240-41f7-91e5-01550b500e6e"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cab37c13-73cc-49c3-ab50-488caea6e9ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cab37c13-73cc-49c3-ab50-488caea6e9ca
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cab37c13-73cc-49c3-ab50-488caea6e9ca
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
correlation: qa-c76e5442-f3c3-410d-93cb-860ed9f5efd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c76e5442-f3c3-410d-93cb-860ed9f5efd9
Content-Type: application/json

--- request body ---
{"handle":"qa-8cdbeeb05d6c","password":"****"}

--- response: 401 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c76e5442-f3c3-410d-93cb-860ed9f5efd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c76e5442-f3c3-410d-93cb-860ed9f5efd9"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-01260ab3-015a-45af-90a2-98843d4ddb90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01260ab3-015a-45af-90a2-98843d4ddb90
Content-Type: application/json

--- request body ---
{"handle":"qa-392c220d8abd","password":"****"}

--- response: 200 in 36 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-01260ab3-015a-45af-90a2-98843d4ddb90
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5402a622-2137-47f5-abf7-8afbd5d2e3e1"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c7ae78cf-fb11-43e4-936a-564a12ecef68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7ae78cf-fb11-43e4-936a-564a12ecef68
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c7ae78cf-fb11-43e4-936a-564a12ecef68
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
correlation: qa-12d36fdc-c911-4916-ad35-9542549e5433

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12d36fdc-c911-4916-ad35-9542549e5433
Content-Type: application/json

--- request body ---
{"handle":"qa-392c220d8abd","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-12d36fdc-c911-4916-ad35-9542549e5433
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-12d36fdc-c911-4916-ad35-9542549e5433"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ee21e028-dad2-411b-95a2-b45e4da0d5ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee21e028-dad2-411b-95a2-b45e4da0d5ba
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ee21e028-dad2-411b-95a2-b45e4da0d5ba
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
correlation: qa-b834025f-6872-476d-8e46-0197cbbfacf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b834025f-6872-476d-8e46-0197cbbfacf9
Content-Type: application/json

--- request body ---
{"handle":"qa-586bd89bbaa9","password":"****"}

--- response: 401 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b834025f-6872-476d-8e46-0197cbbfacf9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b834025f-6872-476d-8e46-0197cbbfacf9"}
```
