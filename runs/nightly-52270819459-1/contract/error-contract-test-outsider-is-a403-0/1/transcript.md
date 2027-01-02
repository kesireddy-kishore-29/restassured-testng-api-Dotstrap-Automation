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
| 1 | `POST /v1/accounts` | 201 | 467 | `qa-306bad29-cd70-4388-90d4-2e02f150dd77` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-43986bdb-5aad-4406-8a16-19d567f2ab31` |
| 3 | `POST /v1/accounts` | 201 | 38 | `qa-624923e8-4d25-4573-aebe-f3c577ff8a0c` |
| 4 | `POST /v1/auth/token` | 200 | 31 | `qa-43a22cfb-c942-4b67-8132-60f35262191d` |
| 5 | `POST /v1/conversations` | 201 | 34 | `qa-078afe4e-f4a3-4b9f-9468-45689ba70e65` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-a8cfce38-3398-4bb2-9d0a-3e8565006f63` |
| 7 | `GET /v1/conversations/{id}` | 403 | 14 | `qa-ea35d4ab-958a-47ff-8f91-2c33e2dc319e` |
| 8 | `DELETE /v1/accounts/me` | 204 | 49 | `qa-07f802fc-6960-4d4c-ad61-5c370d981796` |
| 9 | `POST /v1/auth/token` | 401 | 34 | `qa-16adca87-94bf-4cae-91f9-439c0356121e` |
| 10 | `POST /v1/auth/token` | 200 | 69 | `qa-e4a0247c-a91b-44ff-b2be-3f77f1d483fa` |
| 11 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-77f1e016-c27e-4fa5-b3e2-4014924832b4` |
| 12 | `POST /v1/auth/token` | 401 | 15 | `qa-8ec30140-f55a-41cd-b636-8d65dcaddfba` |
| 13 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-11cd1afe-44af-46ea-992c-430d20125495` |
| 14 | `POST /v1/auth/token` | 401 | 17 | `qa-265d20ee-7524-4797-bf0f-052e7a183934` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-306bad29-cd70-4388-90d4-2e02f150dd77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-306bad29-cd70-4388-90d4-2e02f150dd77
Content-Type: application/json

--- request body ---
{"handle":"qa-2baaeb21034b","displayName":"QA 2baaeb21034b","password":"****","region":"eu"}

--- response: 201 in 467 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-306bad29-cd70-4388-90d4-2e02f150dd77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-2baaeb21034b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1943653e-9c4d-4093-a9d7-1ad305403f4c","handle":"qa-2baaeb21034b","displayName":"QA 2baaeb21034b","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.975260985Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-43986bdb-5aad-4406-8a16-19d567f2ab31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43986bdb-5aad-4406-8a16-19d567f2ab31
Content-Type: application/json

--- request body ---
{"handle":"qa-8a82517b2e4d","displayName":"QA 8a82517b2e4d","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-43986bdb-5aad-4406-8a16-19d567f2ab31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-8a82517b2e4d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_27fa5684-0535-4091-9305-324d1d700043","handle":"qa-8a82517b2e4d","displayName":"QA 8a82517b2e4d","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.370648029Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-624923e8-4d25-4573-aebe-f3c577ff8a0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-624923e8-4d25-4573-aebe-f3c577ff8a0c
Content-Type: application/json

--- request body ---
{"handle":"qa-8f9682df736d","displayName":"QA 8f9682df736d","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-624923e8-4d25-4573-aebe-f3c577ff8a0c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Location: /v1/accounts/qa-8f9682df736d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_db366613-57fb-43a4-9e53-8a5c2381a53e","handle":"qa-8f9682df736d","displayName":"QA 8f9682df736d","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.460625767Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-43a22cfb-c942-4b67-8132-60f35262191d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43a22cfb-c942-4b67-8132-60f35262191d
Content-Type: application/json

--- request body ---
{"handle":"qa-2baaeb21034b","password":"****"}

--- response: 200 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-43a22cfb-c942-4b67-8132-60f35262191d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1943653e-9c4d-4093-a9d7-1ad305403f4c"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-078afe4e-f4a3-4b9f-9468-45689ba70e65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-078afe4e-f4a3-4b9f-9468-45689ba70e65
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8a82517b2e4d","subject":"Error contract","message":"Hi"}

--- response: 201 in 34 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-078afe4e-f4a3-4b9f-9468-45689ba70e65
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
Location: /v1/conversations/cnv_02d033ac-c68d-4326-82f4-f6f830f04e17
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_02d033ac-c68d-4326-82f4-f6f830f04e17","subject":"Error contract","status":"open","region":"eu","participants":["qa-2baaeb21034b","qa-8a82517b2e4d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:23.613135220Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a8cfce38-3398-4bb2-9d0a-3e8565006f63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8cfce38-3398-4bb2-9d0a-3e8565006f63
Content-Type: application/json

--- request body ---
{"handle":"qa-8f9682df736d","password":"****"}

--- response: 200 in 34 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8cfce38-3398-4bb2-9d0a-3e8565006f63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_db366613-57fb-43a4-9e53-8a5c2381a53e"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_02d033ac-c68d-4326-82f4-f6f830f04e17
correlation: qa-ea35d4ab-958a-47ff-8f91-2c33e2dc319e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea35d4ab-958a-47ff-8f91-2c33e2dc319e
Content-Type: application/json

--- response: 403 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ea35d4ab-958a-47ff-8f91-2c33e2dc319e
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_02d033ac-c68d-4326-82f4-f6f830f04e17","correlationId":"qa-ea35d4ab-958a-47ff-8f91-2c33e2dc319e"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-07f802fc-6960-4d4c-ad61-5c370d981796

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07f802fc-6960-4d4c-ad61-5c370d981796
Content-Type: application/json

--- response: 204 in 49 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-07f802fc-6960-4d4c-ad61-5c370d981796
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
correlation: qa-16adca87-94bf-4cae-91f9-439c0356121e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16adca87-94bf-4cae-91f9-439c0356121e
Content-Type: application/json

--- request body ---
{"handle":"qa-8f9682df736d","password":"****"}

--- response: 401 in 34 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16adca87-94bf-4cae-91f9-439c0356121e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-16adca87-94bf-4cae-91f9-439c0356121e"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-e4a0247c-a91b-44ff-b2be-3f77f1d483fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4a0247c-a91b-44ff-b2be-3f77f1d483fa
Content-Type: application/json

--- request body ---
{"handle":"qa-8a82517b2e4d","password":"****"}

--- response: 200 in 69 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4a0247c-a91b-44ff-b2be-3f77f1d483fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_27fa5684-0535-4091-9305-324d1d700043"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-77f1e016-c27e-4fa5-b3e2-4014924832b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77f1e016-c27e-4fa5-b3e2-4014924832b4
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-77f1e016-c27e-4fa5-b3e2-4014924832b4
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
correlation: qa-8ec30140-f55a-41cd-b636-8d65dcaddfba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ec30140-f55a-41cd-b636-8d65dcaddfba
Content-Type: application/json

--- request body ---
{"handle":"qa-8a82517b2e4d","password":"****"}

--- response: 401 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ec30140-f55a-41cd-b636-8d65dcaddfba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8ec30140-f55a-41cd-b636-8d65dcaddfba"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-11cd1afe-44af-46ea-992c-430d20125495

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11cd1afe-44af-46ea-992c-430d20125495
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-11cd1afe-44af-46ea-992c-430d20125495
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
correlation: qa-265d20ee-7524-4797-bf0f-052e7a183934

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-265d20ee-7524-4797-bf0f-052e7a183934
Content-Type: application/json

--- request body ---
{"handle":"qa-2baaeb21034b","password":"****"}

--- response: 401 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-265d20ee-7524-4797-bf0f-052e7a183934
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-265d20ee-7524-4797-bf0f-052e7a183934"}
```
