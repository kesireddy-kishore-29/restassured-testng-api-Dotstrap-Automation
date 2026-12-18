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
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-136fe814-03b8-4838-ac11-43479390ac91` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-320c2f49-0608-4b9e-a272-ad55d116f58b` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-a83f5065-1aa4-4236-9de9-ad927012518b` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-22367cda-e298-4976-a3a3-96708572067a` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 41 | `qa-d49986db-e133-491f-940d-fb29edb5ca59` |
| 6 | `POST /v1/auth/token` | 200 | 57 | `qa-06ed2a8d-65f5-4ddb-a17f-8f731509d74a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-3ede22d4-f29b-4d24-a0b7-297b713c2d5e` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-d4e83f61-fb36-48d7-a50c-20b5b20f9de2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-5ae15f69-ef5e-4942-a495-1bacfbab1820` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-972bb9ed-2e49-41ae-a40f-1f7c2f8cb30c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-136fe814-03b8-4838-ac11-43479390ac91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-136fe814-03b8-4838-ac11-43479390ac91
Content-Type: application/json

--- request body ---
{"handle":"qa-d5c5fccdf62c","displayName":"QA d5c5fccdf62c","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-136fe814-03b8-4838-ac11-43479390ac91
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 7
Location: /v1/accounts/qa-d5c5fccdf62c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d2c365eb-95ea-439d-82f6-e3c01db9ec20","handle":"qa-d5c5fccdf62c","displayName":"QA d5c5fccdf62c","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.783814138Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-320c2f49-0608-4b9e-a272-ad55d116f58b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-320c2f49-0608-4b9e-a272-ad55d116f58b
Content-Type: application/json

--- request body ---
{"handle":"qa-1191bda4b671","displayName":"QA 1191bda4b671","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-320c2f49-0608-4b9e-a272-ad55d116f58b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 7
Location: /v1/accounts/qa-1191bda4b671
X-Served-Region: eu
Content-Length: 181

{"id":"acc_183287b5-0685-44a8-8d90-c7587e61b775","handle":"qa-1191bda4b671","displayName":"QA 1191bda4b671","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.817482244Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a83f5065-1aa4-4236-9de9-ad927012518b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a83f5065-1aa4-4236-9de9-ad927012518b
Content-Type: application/json

--- request body ---
{"handle":"qa-d5c5fccdf62c","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-a83f5065-1aa4-4236-9de9-ad927012518b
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d2c365eb-95ea-439d-82f6-e3c01db9ec20"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-22367cda-e298-4976-a3a3-96708572067a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22367cda-e298-4976-a3a3-96708572067a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1191bda4b671","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-22367cda-e298-4976-a3a3-96708572067a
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
Location: /v1/conversations/cnv_31081b30-0018-4afb-8e4f-1b4157ed117f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_31081b30-0018-4afb-8e4f-1b4157ed117f","subject":"Error contract","status":"open","region":"eu","participants":["qa-d5c5fccdf62c","qa-1191bda4b671"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.878528602Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_31081b30-0018-4afb-8e4f-1b4157ed117f/messages
correlation: qa-d49986db-e133-491f-940d-fb29edb5ca59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d49986db-e133-491f-940d-fb29edb5ca59
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 41 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d49986db-e133-491f-940d-fb29edb5ca59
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_31081b30-0018-4afb-8e4f-1b4157ed117f/messages","correlationId":"qa-d49986db-e133-491f-940d-fb29edb5ca59"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-06ed2a8d-65f5-4ddb-a17f-8f731509d74a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06ed2a8d-65f5-4ddb-a17f-8f731509d74a
Content-Type: application/json

--- request body ---
{"handle":"qa-1191bda4b671","password":"****"}

--- response: 200 in 57 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-06ed2a8d-65f5-4ddb-a17f-8f731509d74a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_183287b5-0685-44a8-8d90-c7587e61b775"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3ede22d4-f29b-4d24-a0b7-297b713c2d5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ede22d4-f29b-4d24-a0b7-297b713c2d5e
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3ede22d4-f29b-4d24-a0b7-297b713c2d5e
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
correlation: qa-d4e83f61-fb36-48d7-a50c-20b5b20f9de2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4e83f61-fb36-48d7-a50c-20b5b20f9de2
Content-Type: application/json

--- request body ---
{"handle":"qa-1191bda4b671","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d4e83f61-fb36-48d7-a50c-20b5b20f9de2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d4e83f61-fb36-48d7-a50c-20b5b20f9de2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5ae15f69-ef5e-4942-a495-1bacfbab1820

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ae15f69-ef5e-4942-a495-1bacfbab1820
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5ae15f69-ef5e-4942-a495-1bacfbab1820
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
correlation: qa-972bb9ed-2e49-41ae-a40f-1f7c2f8cb30c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-972bb9ed-2e49-41ae-a40f-1f7c2f8cb30c
Content-Type: application/json

--- request body ---
{"handle":"qa-d5c5fccdf62c","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-972bb9ed-2e49-41ae-a40f-1f7c2f8cb30c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-972bb9ed-2e49-41ae-a40f-1f7c2f8cb30c"}
```
