# Transcript: Account, token and public profile match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#accountResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01, FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 401 | `qa-d7fff9ba-36e1-4669-aa32-a7714d4015ee` |
| 2 | `POST /v1/accounts` | 201 | 58 | `qa-15cac07e-5118-466e-bdc8-3962bc1313c6` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-8d53d60a-bec0-4f23-9a28-3b7293bc706a` |
| 4 | `POST /v1/auth/token` | 200 | 28 | `qa-20962361-0aaf-442b-818f-e1d2d920ad03` |
| 5 | `GET /v1/accounts/me` | 200 | 22 | `qa-fdacb797-44ca-440d-8b48-d98ad58364d0` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 56 | `qa-26f4a761-28ec-44fb-8ce0-712fe030159d` |
| 7 | `POST /v1/auth/token` | 200 | 16 | `qa-cbd71de8-18c1-4d24-8e57-c8ec7650f937` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-cc239ef4-dbef-40f4-84e8-00803e906a41` |
| 9 | `POST /v1/auth/token` | 401 | 8 | `qa-b45a0dda-2b04-4d74-9356-8aec6329513d` |
| 10 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-a4fc6d2d-cc73-4e38-8239-784a178aaf2c` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-8a2b4932-ca5a-4773-9085-63e752621145` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d7fff9ba-36e1-4669-aa32-a7714d4015ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7fff9ba-36e1-4669-aa32-a7714d4015ee
Content-Type: application/json

--- request body ---
{"handle":"qa-f631ed9144b1","displayName":"QA f631ed9144b1","password":"****","region":"eu"}

--- response: 201 in 401 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7fff9ba-36e1-4669-aa32-a7714d4015ee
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
Location: /v1/accounts/qa-f631ed9144b1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f1776ef6-f04c-4e11-bd1a-be470aefe643","handle":"qa-f631ed9144b1","displayName":"QA f631ed9144b1","region":"eu","role":"user","createdAt":"2026-12-25T09:11:12.945382564Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-15cac07e-5118-466e-bdc8-3962bc1313c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15cac07e-5118-466e-bdc8-3962bc1313c6
Content-Type: application/json

--- request body ---
{"handle":"qa-7566a4848638","displayName":"QA 7566a4848638","password":"****","region":"us"}

--- response: 201 in 58 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-15cac07e-5118-466e-bdc8-3962bc1313c6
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
Location: /v1/accounts/qa-7566a4848638
X-Served-Region: us
Content-Length: 181

{"id":"acc_b362a5dc-2f55-45fb-98ef-557e76a4b277","handle":"qa-7566a4848638","displayName":"QA 7566a4848638","region":"us","role":"user","createdAt":"2026-12-25T09:11:13.421770285Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8d53d60a-bec0-4f23-9a28-3b7293bc706a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d53d60a-bec0-4f23-9a28-3b7293bc706a
Content-Type: application/json

--- request body ---
{"handle":"qa-f631ed9144b1","password":"****"}

--- response: 200 in 34 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d53d60a-bec0-4f23-9a28-3b7293bc706a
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1776ef6-f04c-4e11-bd1a-be470aefe643"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-20962361-0aaf-442b-818f-e1d2d920ad03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20962361-0aaf-442b-818f-e1d2d920ad03
Content-Type: application/json

--- request body ---
{"handle":"qa-f631ed9144b1","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-20962361-0aaf-442b-818f-e1d2d920ad03
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1776ef6-f04c-4e11-bd1a-be470aefe643"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-fdacb797-44ca-440d-8b48-d98ad58364d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdacb797-44ca-440d-8b48-d98ad58364d0
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdacb797-44ca-440d-8b48-d98ad58364d0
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
Content-Length: 181

{"id":"acc_f1776ef6-f04c-4e11-bd1a-be470aefe643","handle":"qa-f631ed9144b1","displayName":"QA f631ed9144b1","region":"eu","role":"user","createdAt":"2026-12-25T09:11:12.945382564Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-7566a4848638
correlation: qa-26f4a761-28ec-44fb-8ce0-712fe030159d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26f4a761-28ec-44fb-8ce0-712fe030159d
Content-Type: application/json

--- response: 200 in 56 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-26f4a761-28ec-44fb-8ce0-712fe030159d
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
Content-Length: 74

{"handle":"qa-7566a4848638","displayName":"QA 7566a4848638","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-cbd71de8-18c1-4d24-8e57-c8ec7650f937

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbd71de8-18c1-4d24-8e57-c8ec7650f937
Content-Type: application/json

--- request body ---
{"handle":"qa-7566a4848638","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbd71de8-18c1-4d24-8e57-c8ec7650f937
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b362a5dc-2f55-45fb-98ef-557e76a4b277"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cc239ef4-dbef-40f4-84e8-00803e906a41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc239ef4-dbef-40f4-84e8-00803e906a41
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cc239ef4-dbef-40f4-84e8-00803e906a41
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
X-Served-Region: us
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-b45a0dda-2b04-4d74-9356-8aec6329513d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b45a0dda-2b04-4d74-9356-8aec6329513d
Content-Type: application/json

--- request body ---
{"handle":"qa-7566a4848638","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b45a0dda-2b04-4d74-9356-8aec6329513d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b45a0dda-2b04-4d74-9356-8aec6329513d"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a4fc6d2d-cc73-4e38-8239-784a178aaf2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4fc6d2d-cc73-4e38-8239-784a178aaf2c
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a4fc6d2d-cc73-4e38-8239-784a178aaf2c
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-8a2b4932-ca5a-4773-9085-63e752621145

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a2b4932-ca5a-4773-9085-63e752621145
Content-Type: application/json

--- request body ---
{"handle":"qa-f631ed9144b1","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a2b4932-ca5a-4773-9085-63e752621145
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a2b4932-ca5a-4773-9085-63e752621145"}
```
