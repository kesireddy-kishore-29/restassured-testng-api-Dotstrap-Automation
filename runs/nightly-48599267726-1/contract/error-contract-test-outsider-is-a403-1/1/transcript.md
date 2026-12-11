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
| 1 | `POST /v1/accounts` | 201 | 81 | `qa-38655462-0009-4681-995f-c058469dd4a1` |
| 2 | `POST /v1/accounts` | 201 | 68 | `qa-e3b6af05-3cdc-4227-8e27-b2a22307fcff` |
| 3 | `POST /v1/accounts` | 201 | 44 | `qa-f2865019-0f53-41fe-bead-87537979d441` |
| 4 | `POST /v1/auth/token` | 200 | 46 | `qa-f31bc095-32e3-42bf-baa4-7d8e551cdb21` |
| 5 | `POST /v1/conversations` | 201 | 26 | `qa-d01d31f4-e1b7-41d6-b8aa-996318b69283` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-578956c5-4f97-40a1-bbaf-877faa96f216` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 35 | `qa-250b76c5-b89b-41eb-8bbf-a661a99df78b` |
| 8 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-8c3b0164-c9f3-4ed7-9384-af50f2f34b20` |
| 9 | `POST /v1/auth/token` | 401 | 32 | `qa-53c3ff8c-849d-4f07-9ff3-5f49ec78f8ae` |
| 10 | `POST /v1/auth/token` | 200 | 42 | `qa-8110c899-b91c-4f35-a7b7-d964218fa995` |
| 11 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-f2d92381-c29f-4ddf-8687-e3f4649830f8` |
| 12 | `POST /v1/auth/token` | 401 | 63 | `qa-8a9da892-f82a-4357-857a-6481ebb94ca0` |
| 13 | `DELETE /v1/accounts/me` | 204 | 56 | `qa-be896400-2fd7-46d9-8faa-7d4ca3369b82` |
| 14 | `POST /v1/auth/token` | 401 | 39 | `qa-e82ec0a0-32a4-41ad-b9e1-9bc6d5565ce9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-38655462-0009-4681-995f-c058469dd4a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38655462-0009-4681-995f-c058469dd4a1
Content-Type: application/json

--- request body ---
{"handle":"qa-7e762d964508","displayName":"QA 7e762d964508","password":"****","region":"eu"}

--- response: 201 in 81 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-38655462-0009-4681-995f-c058469dd4a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 9
Location: /v1/accounts/qa-7e762d964508
X-Served-Region: eu
Content-Length: 181

{"id":"acc_80fac999-021c-41fd-bc4f-93b617646aad","handle":"qa-7e762d964508","displayName":"QA 7e762d964508","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.745115509Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e3b6af05-3cdc-4227-8e27-b2a22307fcff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3b6af05-3cdc-4227-8e27-b2a22307fcff
Content-Type: application/json

--- request body ---
{"handle":"qa-0b63e461f758","displayName":"QA 0b63e461f758","password":"****","region":"eu"}

--- response: 201 in 68 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3b6af05-3cdc-4227-8e27-b2a22307fcff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Location: /v1/accounts/qa-0b63e461f758
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1adc5fa3-c40d-4818-bcbd-aa148953b738","handle":"qa-0b63e461f758","displayName":"QA 0b63e461f758","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.859841617Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-f2865019-0f53-41fe-bead-87537979d441

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2865019-0f53-41fe-bead-87537979d441
Content-Type: application/json

--- request body ---
{"handle":"qa-17f78f6b444f","displayName":"QA 17f78f6b444f","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2865019-0f53-41fe-bead-87537979d441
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
Location: /v1/accounts/qa-17f78f6b444f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_076cecf4-5bab-4a15-90b2-4c0a46f54b12","handle":"qa-17f78f6b444f","displayName":"QA 17f78f6b444f","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.912702864Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-f31bc095-32e3-42bf-baa4-7d8e551cdb21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f31bc095-32e3-42bf-baa4-7d8e551cdb21
Content-Type: application/json

--- request body ---
{"handle":"qa-7e762d964508","password":"****"}

--- response: 200 in 46 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f31bc095-32e3-42bf-baa4-7d8e551cdb21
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_80fac999-021c-41fd-bc4f-93b617646aad"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-d01d31f4-e1b7-41d6-b8aa-996318b69283

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d01d31f4-e1b7-41d6-b8aa-996318b69283
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0b63e461f758","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d01d31f4-e1b7-41d6-b8aa-996318b69283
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
Location: /v1/conversations/cnv_6c40a4b4-1520-44be-bb05-a9f8e7a8a23b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6c40a4b4-1520-44be-bb05-a9f8e7a8a23b","subject":"Error contract","status":"open","region":"eu","participants":["qa-7e762d964508","qa-0b63e461f758"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:20.026563674Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-578956c5-4f97-40a1-bbaf-877faa96f216

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-578956c5-4f97-40a1-bbaf-877faa96f216
Content-Type: application/json

--- request body ---
{"handle":"qa-17f78f6b444f","password":"****"}

--- response: 200 in 31 ms ---
Date: Thu, 10 Dec 2026 16:58:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-578956c5-4f97-40a1-bbaf-877faa96f216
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_076cecf4-5bab-4a15-90b2-4c0a46f54b12"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_6c40a4b4-1520-44be-bb05-a9f8e7a8a23b/messages
correlation: qa-250b76c5-b89b-41eb-8bbf-a661a99df78b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-250b76c5-b89b-41eb-8bbf-a661a99df78b
Content-Type: application/json

--- response: 403 in 35 ms ---
Date: Thu, 10 Dec 2026 16:58:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-250b76c5-b89b-41eb-8bbf-a661a99df78b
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_6c40a4b4-1520-44be-bb05-a9f8e7a8a23b/messages","correlationId":"qa-250b76c5-b89b-41eb-8bbf-a661a99df78b"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8c3b0164-c9f3-4ed7-9384-af50f2f34b20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c3b0164-c9f3-4ed7-9384-af50f2f34b20
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8c3b0164-c9f3-4ed7-9384-af50f2f34b20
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
correlation: qa-53c3ff8c-849d-4f07-9ff3-5f49ec78f8ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53c3ff8c-849d-4f07-9ff3-5f49ec78f8ae
Content-Type: application/json

--- request body ---
{"handle":"qa-17f78f6b444f","password":"****"}

--- response: 401 in 32 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53c3ff8c-849d-4f07-9ff3-5f49ec78f8ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-53c3ff8c-849d-4f07-9ff3-5f49ec78f8ae"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-8110c899-b91c-4f35-a7b7-d964218fa995

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8110c899-b91c-4f35-a7b7-d964218fa995
Content-Type: application/json

--- request body ---
{"handle":"qa-0b63e461f758","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-8110c899-b91c-4f35-a7b7-d964218fa995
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1adc5fa3-c40d-4818-bcbd-aa148953b738"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f2d92381-c29f-4ddf-8687-e3f4649830f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2d92381-c29f-4ddf-8687-e3f4649830f8
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f2d92381-c29f-4ddf-8687-e3f4649830f8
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
correlation: qa-8a9da892-f82a-4357-857a-6481ebb94ca0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a9da892-f82a-4357-857a-6481ebb94ca0
Content-Type: application/json

--- request body ---
{"handle":"qa-0b63e461f758","password":"****"}

--- response: 401 in 63 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a9da892-f82a-4357-857a-6481ebb94ca0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a9da892-f82a-4357-857a-6481ebb94ca0"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-be896400-2fd7-46d9-8faa-7d4ca3369b82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be896400-2fd7-46d9-8faa-7d4ca3369b82
Content-Type: application/json

--- response: 204 in 56 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-be896400-2fd7-46d9-8faa-7d4ca3369b82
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
correlation: qa-e82ec0a0-32a4-41ad-b9e1-9bc6d5565ce9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e82ec0a0-32a4-41ad-b9e1-9bc6d5565ce9
Content-Type: application/json

--- request body ---
{"handle":"qa-7e762d964508","password":"****"}

--- response: 401 in 39 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e82ec0a0-32a4-41ad-b9e1-9bc6d5565ce9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e82ec0a0-32a4-41ad-b9e1-9bc6d5565ce9"}
```
