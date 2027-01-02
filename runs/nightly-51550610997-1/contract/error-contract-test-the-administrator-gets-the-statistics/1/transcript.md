# Transcript: The administrator gets the service statistics

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#theAdministratorGetsTheStatistics` |
| Features | FEAT-AUTHZ-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-57f17da7-3599-4d63-bc71-e327e4d25616` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-6778c619-594c-4fc5-888b-3e2a6329ac23` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-74cb9245-b388-4837-acdb-b68e153adbf0` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-16f43fa3-613d-407d-907c-bca35ea3ab0d` |
| 5 | `POST /v1/auth/token` | 200 | 21 | `qa-d2bb6052-9a10-4a8f-ba11-d24c7d3c212a` |
| 6 | `GET /v1/admin/stats` | 200 | 31 | `qa-995693d9-cab1-412e-b757-34907eb90c9e` |
| 7 | `POST /v1/auth/token` | 200 | 21 | `qa-6bd1434a-3206-41ad-b53d-d3bbab51e415` |
| 8 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-8edb8bb0-dd8d-448c-8cd3-6fd8ecc845f1` |
| 9 | `POST /v1/auth/token` | 401 | 11 | `qa-f68259ed-6b0c-40cd-a538-e60141afc0d9` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-2975251d-a6d6-4747-80ec-4b3cddc1312c` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-3bee62d4-c71a-47d2-8d7e-d5e4077af475` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-57f17da7-3599-4d63-bc71-e327e4d25616

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57f17da7-3599-4d63-bc71-e327e4d25616
Content-Type: application/json

--- request body ---
{"handle":"qa-5d1c2a0ee065","displayName":"QA 5d1c2a0ee065","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-57f17da7-3599-4d63-bc71-e327e4d25616
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 6
Location: /v1/accounts/qa-5d1c2a0ee065
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bae402c8-c2eb-4f65-a7e4-0a869b4620e8","handle":"qa-5d1c2a0ee065","displayName":"QA 5d1c2a0ee065","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.502027710Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6778c619-594c-4fc5-888b-3e2a6329ac23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6778c619-594c-4fc5-888b-3e2a6329ac23
Content-Type: application/json

--- request body ---
{"handle":"qa-c99d925a664b","displayName":"QA c99d925a664b","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-6778c619-594c-4fc5-888b-3e2a6329ac23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 6
Location: /v1/accounts/qa-c99d925a664b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7a930bfe-4ab7-438c-a851-a0a9d6817504","handle":"qa-c99d925a664b","displayName":"QA c99d925a664b","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.535498885Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-74cb9245-b388-4837-acdb-b68e153adbf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74cb9245-b388-4837-acdb-b68e153adbf0
Content-Type: application/json

--- request body ---
{"handle":"qa-5d1c2a0ee065","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-74cb9245-b388-4837-acdb-b68e153adbf0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bae402c8-c2eb-4f65-a7e4-0a869b4620e8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-16f43fa3-613d-407d-907c-bca35ea3ab0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16f43fa3-613d-407d-907c-bca35ea3ab0d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c99d925a664b","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-16f43fa3-613d-407d-907c-bca35ea3ab0d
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
Location: /v1/conversations/cnv_21716054-b5fc-4cb3-a980-436b8efc7c9a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_21716054-b5fc-4cb3-a980-436b8efc7c9a","subject":"Error contract","status":"open","region":"eu","participants":["qa-5d1c2a0ee065","qa-c99d925a664b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:21.613599302Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-d2bb6052-9a10-4a8f-ba11-d24c7d3c212a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2bb6052-9a10-4a8f-ba11-d24c7d3c212a
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2bb6052-9a10-4a8f-ba11-d24c7d3c212a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d13e5fe3-f972-4bd1-acdf-c6d103d40faa"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-995693d9-cab1-412e-b757-34907eb90c9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-995693d9-cab1-412e-b757-34907eb90c9e
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-995693d9-cab1-412e-b757-34907eb90c9e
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
Content-Length: 47

{"accounts":10,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-6bd1434a-3206-41ad-b53d-d3bbab51e415

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bd1434a-3206-41ad-b53d-d3bbab51e415
Content-Type: application/json

--- request body ---
{"handle":"qa-c99d925a664b","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-6bd1434a-3206-41ad-b53d-d3bbab51e415
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7a930bfe-4ab7-438c-a851-a0a9d6817504"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8edb8bb0-dd8d-448c-8cd3-6fd8ecc845f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8edb8bb0-dd8d-448c-8cd3-6fd8ecc845f1
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8edb8bb0-dd8d-448c-8cd3-6fd8ecc845f1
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-f68259ed-6b0c-40cd-a538-e60141afc0d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f68259ed-6b0c-40cd-a538-e60141afc0d9
Content-Type: application/json

--- request body ---
{"handle":"qa-c99d925a664b","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f68259ed-6b0c-40cd-a538-e60141afc0d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f68259ed-6b0c-40cd-a538-e60141afc0d9"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2975251d-a6d6-4747-80ec-4b3cddc1312c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2975251d-a6d6-4747-80ec-4b3cddc1312c
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2975251d-a6d6-4747-80ec-4b3cddc1312c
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-3bee62d4-c71a-47d2-8d7e-d5e4077af475

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bee62d4-c71a-47d2-8d7e-d5e4077af475
Content-Type: application/json

--- request body ---
{"handle":"qa-5d1c2a0ee065","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3bee62d4-c71a-47d2-8d7e-d5e4077af475
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3bee62d4-c71a-47d2-8d7e-d5e4077af475"}
```
