# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-db0d6d07-38d2-43d8-91c1-2ead6ac1f958` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-a2693229-db81-4f25-81d9-bb1c94c617c3` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-34fa3a72-155e-4878-9ddf-ea3f42ea26e9` |
| 4 | `POST /v1/conversations` | 201 | 36 | `qa-09ec4193-ba00-46c4-9354-3a94952479c1` |
| 5 | `PATCH /v1/accounts/me` | 422 | 11 | `qa-f9e65143-a5f3-4992-ac0b-117607646204` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-548c811c-ab8a-4da2-af98-07f10944df89` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-e1f9abe0-b4aa-43a8-af38-3c2b8a1f6396` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-b84640f5-72e0-490d-bcbd-051eb40438d8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-62132917-8d7f-44cf-903c-a96e2c7cb7be` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-e85deb51-d4be-4068-b800-865f47cfd5e2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-db0d6d07-38d2-43d8-91c1-2ead6ac1f958

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db0d6d07-38d2-43d8-91c1-2ead6ac1f958
Content-Type: application/json

--- request body ---
{"handle":"qa-8be52cb5d022","displayName":"QA 8be52cb5d022","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-db0d6d07-38d2-43d8-91c1-2ead6ac1f958
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 8
Location: /v1/accounts/qa-8be52cb5d022
X-Served-Region: eu
Content-Length: 181

{"id":"acc_08dd1c94-76c4-4598-afee-9c852437e364","handle":"qa-8be52cb5d022","displayName":"QA 8be52cb5d022","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.080232002Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a2693229-db81-4f25-81d9-bb1c94c617c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2693229-db81-4f25-81d9-bb1c94c617c3
Content-Type: application/json

--- request body ---
{"handle":"qa-fc5260e29a5f","displayName":"QA fc5260e29a5f","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2693229-db81-4f25-81d9-bb1c94c617c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 8
Location: /v1/accounts/qa-fc5260e29a5f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0ae0ef8-ca99-4e0d-bbd5-3c9743031fe9","handle":"qa-fc5260e29a5f","displayName":"QA fc5260e29a5f","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.129910608Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-34fa3a72-155e-4878-9ddf-ea3f42ea26e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34fa3a72-155e-4878-9ddf-ea3f42ea26e9
Content-Type: application/json

--- request body ---
{"handle":"qa-8be52cb5d022","password":"****"}

--- response: 200 in 49 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-34fa3a72-155e-4878-9ddf-ea3f42ea26e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_08dd1c94-76c4-4598-afee-9c852437e364"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-09ec4193-ba00-46c4-9354-3a94952479c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09ec4193-ba00-46c4-9354-3a94952479c1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fc5260e29a5f","subject":"Error contract","message":"Hi"}

--- response: 201 in 36 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-09ec4193-ba00-46c4-9354-3a94952479c1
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
Location: /v1/conversations/cnv_cd41df95-a7c9-4a92-b6e6-63b872621aea
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_cd41df95-a7c9-4a92-b6e6-63b872621aea","subject":"Error contract","status":"open","region":"eu","participants":["qa-8be52cb5d022","qa-fc5260e29a5f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.237016620Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-f9e65143-a5f3-4992-ac0b-117607646204

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9e65143-a5f3-4992-ac0b-117607646204
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f9e65143-a5f3-4992-ac0b-117607646204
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-f9e65143-a5f3-4992-ac0b-117607646204","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-548c811c-ab8a-4da2-af98-07f10944df89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-548c811c-ab8a-4da2-af98-07f10944df89
Content-Type: application/json

--- request body ---
{"handle":"qa-fc5260e29a5f","password":"****"}

--- response: 200 in 33 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-548c811c-ab8a-4da2-af98-07f10944df89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0ae0ef8-ca99-4e0d-bbd5-3c9743031fe9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e1f9abe0-b4aa-43a8-af38-3c2b8a1f6396

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1f9abe0-b4aa-43a8-af38-3c2b8a1f6396
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e1f9abe0-b4aa-43a8-af38-3c2b8a1f6396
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
correlation: qa-b84640f5-72e0-490d-bcbd-051eb40438d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b84640f5-72e0-490d-bcbd-051eb40438d8
Content-Type: application/json

--- request body ---
{"handle":"qa-fc5260e29a5f","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b84640f5-72e0-490d-bcbd-051eb40438d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b84640f5-72e0-490d-bcbd-051eb40438d8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-62132917-8d7f-44cf-903c-a96e2c7cb7be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62132917-8d7f-44cf-903c-a96e2c7cb7be
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-62132917-8d7f-44cf-903c-a96e2c7cb7be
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
correlation: qa-e85deb51-d4be-4068-b800-865f47cfd5e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e85deb51-d4be-4068-b800-865f47cfd5e2
Content-Type: application/json

--- request body ---
{"handle":"qa-8be52cb5d022","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e85deb51-d4be-4068-b800-865f47cfd5e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e85deb51-d4be-4068-b800-865f47cfd5e2"}
```
