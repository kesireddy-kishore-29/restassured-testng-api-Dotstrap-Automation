# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 576 | `qa-c932d009-79fc-4d4a-9ce5-32333e713f2e` |
| 2 | `POST /v1/accounts` | 201 | 59 | `qa-ea9d9826-3b61-4f73-9074-22e03aafcbca` |
| 3 | `POST /v1/accounts` | 201 | 46 | `qa-77ea5c95-7ee4-480d-89c8-a2adb8bcb2ca` |
| 4 | `POST /v1/auth/token` | 200 | 61 | `qa-b16c5816-15fb-4088-bee0-edab7f617377` |
| 5 | `POST /v1/conversations` | 201 | 26 | `qa-467213fe-e1e6-4b98-a094-020fe1eb7183` |
| 6 | `POST /v1/auth/token` | 200 | 50 | `qa-a7de92f0-839f-4e15-a906-41282a740776` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 23 | `qa-4ddfecbb-a0d7-434f-bb47-5391a2539f37` |
| 8 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-7ab0411f-4368-4437-a686-85a15c2a4a30` |
| 9 | `POST /v1/auth/token` | 401 | 21 | `qa-3e7c6529-808b-40c8-8669-7bb2d1b2cb6b` |
| 10 | `POST /v1/auth/token` | 200 | 35 | `qa-0691cc9a-920b-4316-81c6-f5a58bccb456` |
| 11 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-f853b4aa-2aa5-4b7d-9961-b9d7d1a006a5` |
| 12 | `POST /v1/auth/token` | 401 | 15 | `qa-d500d3c8-30f6-4c28-ae1e-1ebe2019b3c5` |
| 13 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-46718de3-7a43-4264-b6b8-6028349d8ab2` |
| 14 | `POST /v1/auth/token` | 401 | 25 | `qa-35abbd1b-ce89-4b60-9afa-f3cccb8c0720` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c932d009-79fc-4d4a-9ce5-32333e713f2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c932d009-79fc-4d4a-9ce5-32333e713f2e
Content-Type: application/json

--- request body ---
{"handle":"qa-5d4bb44abf9f","displayName":"QA 5d4bb44abf9f","password":"****","region":"eu"}

--- response: 201 in 576 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c932d009-79fc-4d4a-9ce5-32333e713f2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 11
Location: /v1/accounts/qa-5d4bb44abf9f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a9ed99fa-bda7-4616-b446-f4de193f2e22","handle":"qa-5d4bb44abf9f","displayName":"QA 5d4bb44abf9f","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.109959943Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ea9d9826-3b61-4f73-9074-22e03aafcbca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea9d9826-3b61-4f73-9074-22e03aafcbca
Content-Type: application/json

--- request body ---
{"handle":"qa-a649dcec285f","displayName":"QA a649dcec285f","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea9d9826-3b61-4f73-9074-22e03aafcbca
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
Location: /v1/accounts/qa-a649dcec285f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bff1e4ea-e82a-4032-a105-96575e27eb7f","handle":"qa-a649dcec285f","displayName":"QA a649dcec285f","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.636154573Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-77ea5c95-7ee4-480d-89c8-a2adb8bcb2ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77ea5c95-7ee4-480d-89c8-a2adb8bcb2ca
Content-Type: application/json

--- request body ---
{"handle":"qa-2db476979277","displayName":"QA 2db476979277","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-77ea5c95-7ee4-480d-89c8-a2adb8bcb2ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Location: /v1/accounts/qa-2db476979277
X-Served-Region: eu
Content-Length: 181

{"id":"acc_67ffbc4b-6b05-4dcf-bb19-25a70ce6f9c4","handle":"qa-2db476979277","displayName":"QA 2db476979277","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.736113398Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-b16c5816-15fb-4088-bee0-edab7f617377

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b16c5816-15fb-4088-bee0-edab7f617377
Content-Type: application/json

--- request body ---
{"handle":"qa-5d4bb44abf9f","password":"****"}

--- response: 200 in 61 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b16c5816-15fb-4088-bee0-edab7f617377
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a9ed99fa-bda7-4616-b446-f4de193f2e22"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-467213fe-e1e6-4b98-a094-020fe1eb7183

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-467213fe-e1e6-4b98-a094-020fe1eb7183
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a649dcec285f","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-467213fe-e1e6-4b98-a094-020fe1eb7183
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
Location: /v1/conversations/cnv_8342a91b-0d07-4c8f-9454-528b7cb1d9ab
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8342a91b-0d07-4c8f-9454-528b7cb1d9ab","subject":"Error contract","status":"open","region":"eu","participants":["qa-5d4bb44abf9f","qa-a649dcec285f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:20.884147509Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a7de92f0-839f-4e15-a906-41282a740776

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7de92f0-839f-4e15-a906-41282a740776
Content-Type: application/json

--- request body ---
{"handle":"qa-2db476979277","password":"****"}

--- response: 200 in 50 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7de92f0-839f-4e15-a906-41282a740776
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_67ffbc4b-6b05-4dcf-bb19-25a70ce6f9c4"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_8342a91b-0d07-4c8f-9454-528b7cb1d9ab/read
correlation: qa-4ddfecbb-a0d7-434f-bb47-5391a2539f37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ddfecbb-a0d7-434f-bb47-5391a2539f37
Content-Type: application/json

--- response: 403 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4ddfecbb-a0d7-434f-bb47-5391a2539f37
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
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_8342a91b-0d07-4c8f-9454-528b7cb1d9ab/read","correlationId":"qa-4ddfecbb-a0d7-434f-bb47-5391a2539f37"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7ab0411f-4368-4437-a686-85a15c2a4a30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ab0411f-4368-4437-a686-85a15c2a4a30
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7ab0411f-4368-4437-a686-85a15c2a4a30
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
correlation: qa-3e7c6529-808b-40c8-8669-7bb2d1b2cb6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e7c6529-808b-40c8-8669-7bb2d1b2cb6b
Content-Type: application/json

--- request body ---
{"handle":"qa-2db476979277","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3e7c6529-808b-40c8-8669-7bb2d1b2cb6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3e7c6529-808b-40c8-8669-7bb2d1b2cb6b"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-0691cc9a-920b-4316-81c6-f5a58bccb456

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0691cc9a-920b-4316-81c6-f5a58bccb456
Content-Type: application/json

--- request body ---
{"handle":"qa-a649dcec285f","password":"****"}

--- response: 200 in 35 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-0691cc9a-920b-4316-81c6-f5a58bccb456
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bff1e4ea-e82a-4032-a105-96575e27eb7f"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f853b4aa-2aa5-4b7d-9961-b9d7d1a006a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f853b4aa-2aa5-4b7d-9961-b9d7d1a006a5
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f853b4aa-2aa5-4b7d-9961-b9d7d1a006a5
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
correlation: qa-d500d3c8-30f6-4c28-ae1e-1ebe2019b3c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d500d3c8-30f6-4c28-ae1e-1ebe2019b3c5
Content-Type: application/json

--- request body ---
{"handle":"qa-a649dcec285f","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d500d3c8-30f6-4c28-ae1e-1ebe2019b3c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d500d3c8-30f6-4c28-ae1e-1ebe2019b3c5"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-46718de3-7a43-4264-b6b8-6028349d8ab2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46718de3-7a43-4264-b6b8-6028349d8ab2
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-46718de3-7a43-4264-b6b8-6028349d8ab2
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
correlation: qa-35abbd1b-ce89-4b60-9afa-f3cccb8c0720

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35abbd1b-ce89-4b60-9afa-f3cccb8c0720
Content-Type: application/json

--- request body ---
{"handle":"qa-5d4bb44abf9f","password":"****"}

--- response: 401 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-35abbd1b-ce89-4b60-9afa-f3cccb8c0720
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-35abbd1b-ce89-4b60-9afa-f3cccb8c0720"}
```
