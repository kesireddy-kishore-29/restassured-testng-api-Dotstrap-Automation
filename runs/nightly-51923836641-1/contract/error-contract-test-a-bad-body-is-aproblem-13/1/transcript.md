# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-87b19cbe-b15a-46f3-9993-8ee2c6a059d7` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-03bab415-1421-47d0-925f-e99c1b8a2d9d` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-c57ac2f3-91fc-444b-82be-b0ca101cc90a` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-802d9963-bf08-48df-8dc4-5284b1d8cb83` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 11 | `qa-588e66f7-27bb-4b60-93bf-a81d8d323daa` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-42837205-10ae-4af2-a1de-582795179bda` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-e5286762-bc62-4b4a-8c9a-0833a4393893` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-d7c304f9-a622-4954-a51a-c7faf8cfbdc6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-13e8bd2e-ab38-4f5f-825f-2c0982834101` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-c3364a12-00ec-4fe7-82d7-6130d9eec40d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-87b19cbe-b15a-46f3-9993-8ee2c6a059d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87b19cbe-b15a-46f3-9993-8ee2c6a059d7
Content-Type: application/json

--- request body ---
{"handle":"qa-78b8a27150e6","displayName":"QA 78b8a27150e6","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-87b19cbe-b15a-46f3-9993-8ee2c6a059d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 7
Location: /v1/accounts/qa-78b8a27150e6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7003319f-1930-4e20-9ff1-3fb54a22b8d2","handle":"qa-78b8a27150e6","displayName":"QA 78b8a27150e6","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.951566473Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-03bab415-1421-47d0-925f-e99c1b8a2d9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03bab415-1421-47d0-925f-e99c1b8a2d9d
Content-Type: application/json

--- request body ---
{"handle":"qa-a1a718d84bfd","displayName":"QA a1a718d84bfd","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-03bab415-1421-47d0-925f-e99c1b8a2d9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 7
Location: /v1/accounts/qa-a1a718d84bfd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3c0a5c2c-5d71-45f1-b378-00ad4903c664","handle":"qa-a1a718d84bfd","displayName":"QA a1a718d84bfd","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.984791465Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c57ac2f3-91fc-444b-82be-b0ca101cc90a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c57ac2f3-91fc-444b-82be-b0ca101cc90a
Content-Type: application/json

--- request body ---
{"handle":"qa-78b8a27150e6","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-c57ac2f3-91fc-444b-82be-b0ca101cc90a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7003319f-1930-4e20-9ff1-3fb54a22b8d2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-802d9963-bf08-48df-8dc4-5284b1d8cb83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-802d9963-bf08-48df-8dc4-5284b1d8cb83
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a1a718d84bfd","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-802d9963-bf08-48df-8dc4-5284b1d8cb83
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
Location: /v1/conversations/cnv_a5e6d100-ff9f-4287-bbc3-d2ab2b959304
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a5e6d100-ff9f-4287-bbc3-d2ab2b959304","subject":"Error contract","status":"open","region":"eu","participants":["qa-78b8a27150e6","qa-a1a718d84bfd"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:56.056829529Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_a5e6d100-ff9f-4287-bbc3-d2ab2b959304/messages
correlation: qa-588e66f7-27bb-4b60-93bf-a81d8d323daa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-588e66f7-27bb-4b60-93bf-a81d8d323daa
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-588e66f7-27bb-4b60-93bf-a81d8d323daa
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_a5e6d100-ff9f-4287-bbc3-d2ab2b959304/messages","correlationId":"qa-588e66f7-27bb-4b60-93bf-a81d8d323daa"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-42837205-10ae-4af2-a1de-582795179bda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42837205-10ae-4af2-a1de-582795179bda
Content-Type: application/json

--- request body ---
{"handle":"qa-a1a718d84bfd","password":"****"}

--- response: 200 in 35 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-42837205-10ae-4af2-a1de-582795179bda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3c0a5c2c-5d71-45f1-b378-00ad4903c664"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e5286762-bc62-4b4a-8c9a-0833a4393893

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5286762-bc62-4b4a-8c9a-0833a4393893
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e5286762-bc62-4b4a-8c9a-0833a4393893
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-d7c304f9-a622-4954-a51a-c7faf8cfbdc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7c304f9-a622-4954-a51a-c7faf8cfbdc6
Content-Type: application/json

--- request body ---
{"handle":"qa-a1a718d84bfd","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7c304f9-a622-4954-a51a-c7faf8cfbdc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d7c304f9-a622-4954-a51a-c7faf8cfbdc6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-13e8bd2e-ab38-4f5f-825f-2c0982834101

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13e8bd2e-ab38-4f5f-825f-2c0982834101
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-13e8bd2e-ab38-4f5f-825f-2c0982834101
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-c3364a12-00ec-4fe7-82d7-6130d9eec40d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3364a12-00ec-4fe7-82d7-6130d9eec40d
Content-Type: application/json

--- request body ---
{"handle":"qa-78b8a27150e6","password":"****"}

--- response: 401 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c3364a12-00ec-4fe7-82d7-6130d9eec40d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c3364a12-00ec-4fe7-82d7-6130d9eec40d"}
```
