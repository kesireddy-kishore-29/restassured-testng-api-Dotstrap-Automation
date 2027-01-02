# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-a9ed8f82-f78a-4730-9b70-c20597a06c1a` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-f04194e4-adb4-4962-944e-188736558b31` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-cfb3ab08-0880-4866-8e6d-a3f75ec8b7e9` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-d197a2cd-f772-404e-85fe-1b16fef8a20f` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 34 | `qa-d29e244b-d141-4fa5-8e33-a96ae6a705ef` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-6d1a458b-4224-4cea-9ec8-23adbfa2f7b3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-3eb6cc6a-88b1-45df-ada4-46d8cf1b1b3e` |
| 8 | `POST /v1/auth/token` | 401 | 27 | `qa-b502fb45-9018-477d-8cf2-8e90ef5ad69b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-9b318f96-37f8-4bda-9595-e346b779b6c0` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-605836ad-e46b-471a-a67e-a2d7ad4ef6a0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a9ed8f82-f78a-4730-9b70-c20597a06c1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9ed8f82-f78a-4730-9b70-c20597a06c1a
Content-Type: application/json

--- request body ---
{"handle":"qa-e263dd61df18","displayName":"QA e263dd61df18","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9ed8f82-f78a-4730-9b70-c20597a06c1a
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
Location: /v1/accounts/qa-e263dd61df18
X-Served-Region: eu
Content-Length: 181

{"id":"acc_91fb589e-b7c3-4731-b880-8edad63755c5","handle":"qa-e263dd61df18","displayName":"QA e263dd61df18","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.973584118Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f04194e4-adb4-4962-944e-188736558b31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f04194e4-adb4-4962-944e-188736558b31
Content-Type: application/json

--- request body ---
{"handle":"qa-46de3b515e24","displayName":"QA 46de3b515e24","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-f04194e4-adb4-4962-944e-188736558b31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 7
Location: /v1/accounts/qa-46de3b515e24
X-Served-Region: eu
Content-Length: 181

{"id":"acc_35187474-4b83-4d5a-b088-9740af7d07ce","handle":"qa-46de3b515e24","displayName":"QA 46de3b515e24","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.039237951Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cfb3ab08-0880-4866-8e6d-a3f75ec8b7e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfb3ab08-0880-4866-8e6d-a3f75ec8b7e9
Content-Type: application/json

--- request body ---
{"handle":"qa-e263dd61df18","password":"****"}

--- response: 200 in 36 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfb3ab08-0880-4866-8e6d-a3f75ec8b7e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_91fb589e-b7c3-4731-b880-8edad63755c5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d197a2cd-f772-404e-85fe-1b16fef8a20f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d197a2cd-f772-404e-85fe-1b16fef8a20f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-46de3b515e24","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-d197a2cd-f772-404e-85fe-1b16fef8a20f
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
Location: /v1/conversations/cnv_86275495-ab6a-4af6-84e3-a0ff9d24ef31
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_86275495-ab6a-4af6-84e3-a0ff9d24ef31","subject":"Error contract","status":"open","region":"eu","participants":["qa-e263dd61df18","qa-46de3b515e24"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:12.136780473Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_86275495-ab6a-4af6-84e3-a0ff9d24ef31/messages
correlation: qa-d29e244b-d141-4fa5-8e33-a96ae6a705ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d29e244b-d141-4fa5-8e33-a96ae6a705ef
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 34 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d29e244b-d141-4fa5-8e33-a96ae6a705ef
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_86275495-ab6a-4af6-84e3-a0ff9d24ef31/messages","correlationId":"qa-d29e244b-d141-4fa5-8e33-a96ae6a705ef"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6d1a458b-4224-4cea-9ec8-23adbfa2f7b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d1a458b-4224-4cea-9ec8-23adbfa2f7b3
Content-Type: application/json

--- request body ---
{"handle":"qa-46de3b515e24","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d1a458b-4224-4cea-9ec8-23adbfa2f7b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_35187474-4b83-4d5a-b088-9740af7d07ce"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3eb6cc6a-88b1-45df-ada4-46d8cf1b1b3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3eb6cc6a-88b1-45df-ada4-46d8cf1b1b3e
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3eb6cc6a-88b1-45df-ada4-46d8cf1b1b3e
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
correlation: qa-b502fb45-9018-477d-8cf2-8e90ef5ad69b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b502fb45-9018-477d-8cf2-8e90ef5ad69b
Content-Type: application/json

--- request body ---
{"handle":"qa-46de3b515e24","password":"****"}

--- response: 401 in 27 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b502fb45-9018-477d-8cf2-8e90ef5ad69b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b502fb45-9018-477d-8cf2-8e90ef5ad69b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b318f96-37f8-4bda-9595-e346b779b6c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b318f96-37f8-4bda-9595-e346b779b6c0
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b318f96-37f8-4bda-9595-e346b779b6c0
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
correlation: qa-605836ad-e46b-471a-a67e-a2d7ad4ef6a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-605836ad-e46b-471a-a67e-a2d7ad4ef6a0
Content-Type: application/json

--- request body ---
{"handle":"qa-e263dd61df18","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-605836ad-e46b-471a-a67e-a2d7ad4ef6a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-605836ad-e46b-471a-a67e-a2d7ad4ef6a0"}
```
