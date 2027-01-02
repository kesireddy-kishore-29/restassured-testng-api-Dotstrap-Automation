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
| 1 | `POST /v1/accounts` | 201 | 449 | `qa-336492b7-e721-4022-af3b-9dc2ae527d1e` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-37fe5b16-e55e-4954-8eec-3c77a4d2e16b` |
| 3 | `POST /v1/accounts` | 201 | 36 | `qa-547dbe38-f6f3-47c8-96b6-6664ea9fbf53` |
| 4 | `POST /v1/auth/token` | 200 | 32 | `qa-0c02dece-36d8-4dde-a6ab-ec0aec89ef19` |
| 5 | `POST /v1/conversations` | 201 | 43 | `qa-355452de-1b12-45c3-b6da-9c96785a2984` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-f6fba099-4db0-49a6-a5d1-7fddc4c46690` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 18 | `qa-33c3d71f-07e6-47d5-8bfb-c1b2bf6ee8a1` |
| 8 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-ac3dbc09-f446-402a-ab30-ca5dc74c39ed` |
| 9 | `POST /v1/auth/token` | 401 | 32 | `qa-a7113c5d-fdf0-4470-a58b-f0d7deb52866` |
| 10 | `POST /v1/auth/token` | 200 | 36 | `qa-d019c916-8c28-4df1-ae61-efe873d4ebb3` |
| 11 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-827232b1-573b-49da-b3ec-26e3200f780f` |
| 12 | `POST /v1/auth/token` | 401 | 21 | `qa-747ea87f-0bfc-4dc1-b977-fc94ed053288` |
| 13 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-b793b2d6-51a5-4835-aa93-9147d3043439` |
| 14 | `POST /v1/auth/token` | 401 | 10 | `qa-75a164c6-dbf7-4e34-9151-b584ab88fa38` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-336492b7-e721-4022-af3b-9dc2ae527d1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-336492b7-e721-4022-af3b-9dc2ae527d1e
Content-Type: application/json

--- request body ---
{"handle":"qa-8affc9986a59","displayName":"QA 8affc9986a59","password":"****","region":"eu"}

--- response: 201 in 449 ms ---
Date: Sat, 02 Jan 2027 09:19:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-336492b7-e721-4022-af3b-9dc2ae527d1e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-8affc9986a59
X-Served-Region: eu
Content-Length: 181

{"id":"acc_df5c492c-01ea-4a91-acb0-f0193db976f2","handle":"qa-8affc9986a59","displayName":"QA 8affc9986a59","region":"eu","role":"user","createdAt":"2027-01-02T09:19:58.822078357Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-37fe5b16-e55e-4954-8eec-3c77a4d2e16b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37fe5b16-e55e-4954-8eec-3c77a4d2e16b
Content-Type: application/json

--- request body ---
{"handle":"qa-787cec555bab","displayName":"QA 787cec555bab","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-37fe5b16-e55e-4954-8eec-3c77a4d2e16b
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
Location: /v1/accounts/qa-787cec555bab
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2bc2a0e4-bdd2-4c0e-bc9f-f3c82adcb3a5","handle":"qa-787cec555bab","displayName":"QA 787cec555bab","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.138753523Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-547dbe38-f6f3-47c8-96b6-6664ea9fbf53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-547dbe38-f6f3-47c8-96b6-6664ea9fbf53
Content-Type: application/json

--- request body ---
{"handle":"qa-18f4b54cac20","displayName":"QA 18f4b54cac20","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-547dbe38-f6f3-47c8-96b6-6664ea9fbf53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Location: /v1/accounts/qa-18f4b54cac20
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0af0819-3808-4480-be58-fbf47b602aef","handle":"qa-18f4b54cac20","displayName":"QA 18f4b54cac20","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.216856612Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-0c02dece-36d8-4dde-a6ab-ec0aec89ef19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c02dece-36d8-4dde-a6ab-ec0aec89ef19
Content-Type: application/json

--- request body ---
{"handle":"qa-8affc9986a59","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c02dece-36d8-4dde-a6ab-ec0aec89ef19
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_df5c492c-01ea-4a91-acb0-f0193db976f2"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-355452de-1b12-45c3-b6da-9c96785a2984

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-355452de-1b12-45c3-b6da-9c96785a2984
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-787cec555bab","subject":"Error contract","message":"Hi"}

--- response: 201 in 43 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-355452de-1b12-45c3-b6da-9c96785a2984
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
Location: /v1/conversations/cnv_b0c432ac-dc08-4c20-9539-b5d9cd6b6afd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b0c432ac-dc08-4c20-9539-b5d9cd6b6afd","subject":"Error contract","status":"open","region":"eu","participants":["qa-8affc9986a59","qa-787cec555bab"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:59.330787242Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f6fba099-4db0-49a6-a5d1-7fddc4c46690

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6fba099-4db0-49a6-a5d1-7fddc4c46690
Content-Type: application/json

--- request body ---
{"handle":"qa-18f4b54cac20","password":"****"}

--- response: 200 in 11 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6fba099-4db0-49a6-a5d1-7fddc4c46690
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0af0819-3808-4480-be58-fbf47b602aef"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_b0c432ac-dc08-4c20-9539-b5d9cd6b6afd/messages
correlation: qa-33c3d71f-07e6-47d5-8bfb-c1b2bf6ee8a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33c3d71f-07e6-47d5-8bfb-c1b2bf6ee8a1
Content-Type: application/json

--- response: 403 in 18 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-33c3d71f-07e6-47d5-8bfb-c1b2bf6ee8a1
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_b0c432ac-dc08-4c20-9539-b5d9cd6b6afd/messages","correlationId":"qa-33c3d71f-07e6-47d5-8bfb-c1b2bf6ee8a1"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ac3dbc09-f446-402a-ab30-ca5dc74c39ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac3dbc09-f446-402a-ab30-ca5dc74c39ed
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ac3dbc09-f446-402a-ab30-ca5dc74c39ed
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
correlation: qa-a7113c5d-fdf0-4470-a58b-f0d7deb52866

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7113c5d-fdf0-4470-a58b-f0d7deb52866
Content-Type: application/json

--- request body ---
{"handle":"qa-18f4b54cac20","password":"****"}

--- response: 401 in 32 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a7113c5d-fdf0-4470-a58b-f0d7deb52866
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a7113c5d-fdf0-4470-a58b-f0d7deb52866"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-d019c916-8c28-4df1-ae61-efe873d4ebb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d019c916-8c28-4df1-ae61-efe873d4ebb3
Content-Type: application/json

--- request body ---
{"handle":"qa-787cec555bab","password":"****"}

--- response: 200 in 36 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d019c916-8c28-4df1-ae61-efe873d4ebb3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2bc2a0e4-bdd2-4c0e-bc9f-f3c82adcb3a5"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-827232b1-573b-49da-b3ec-26e3200f780f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-827232b1-573b-49da-b3ec-26e3200f780f
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-827232b1-573b-49da-b3ec-26e3200f780f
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
correlation: qa-747ea87f-0bfc-4dc1-b977-fc94ed053288

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-747ea87f-0bfc-4dc1-b977-fc94ed053288
Content-Type: application/json

--- request body ---
{"handle":"qa-787cec555bab","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-747ea87f-0bfc-4dc1-b977-fc94ed053288
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-747ea87f-0bfc-4dc1-b977-fc94ed053288"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b793b2d6-51a5-4835-aa93-9147d3043439

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b793b2d6-51a5-4835-aa93-9147d3043439
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b793b2d6-51a5-4835-aa93-9147d3043439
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
correlation: qa-75a164c6-dbf7-4e34-9151-b584ab88fa38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75a164c6-dbf7-4e34-9151-b584ab88fa38
Content-Type: application/json

--- request body ---
{"handle":"qa-8affc9986a59","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75a164c6-dbf7-4e34-9151-b584ab88fa38
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-75a164c6-dbf7-4e34-9151-b584ab88fa38"}
```
