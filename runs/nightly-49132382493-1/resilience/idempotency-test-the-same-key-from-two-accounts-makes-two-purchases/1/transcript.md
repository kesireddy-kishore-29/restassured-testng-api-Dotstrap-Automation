# Transcript: Keys are scoped per account

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#theSameKeyFromTwoAccountsMakesTwoPurchases` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 342 | `qa-cae95c5e-5a2a-4d00-95ca-70b16b3cda02` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-55f43360-27af-4650-8496-eeec2d795c4a` |
| 3 | `POST /v1/auth/token` | 200 | 52 | `qa-19e9b139-2be3-4a67-a8b5-3b011262c07c` |
| 4 | `POST /v1/credits/purchases` | 201 | 45 | `qa-51d80b54-95a8-475b-9d0a-a0b3c4f7fcec` |
| 5 | `POST /v1/auth/token` | 200 | 15 | `qa-66ab0a8a-3165-4253-ba18-c0d1b17f8fc4` |
| 6 | `POST /v1/credits/purchases` | 201 | 6 | `qa-d9c91a17-1b24-49f1-8505-d8fc4998f3ad` |
| 7 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-00be3227-965e-4c4b-a98e-7ae6fae206fa` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-fa4f5928-521b-4a59-923f-8d65d169d88d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-722eb57e-297e-48b5-8d4e-c3ea0f544134` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-b6602d90-12c2-4aaf-9dde-003da17ef3f9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cae95c5e-5a2a-4d00-95ca-70b16b3cda02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cae95c5e-5a2a-4d00-95ca-70b16b3cda02
Content-Type: application/json

--- request body ---
{"handle":"qa-f50faf6cde96","displayName":"QA f50faf6cde96","password":"****","region":"eu"}

--- response: 201 in 342 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-cae95c5e-5a2a-4d00-95ca-70b16b3cda02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-f50faf6cde96
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e6621b01-6ec1-4e11-ba14-bb0e68a15952","handle":"qa-f50faf6cde96","displayName":"QA f50faf6cde96","region":"eu","role":"user","createdAt":"2026-12-13T16:11:28.128129150Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-55f43360-27af-4650-8496-eeec2d795c4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55f43360-27af-4650-8496-eeec2d795c4a
Content-Type: application/json

--- request body ---
{"handle":"qa-efd87d57c7fa","displayName":"QA efd87d57c7fa","password":"****","region":"us"}

--- response: 201 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-55f43360-27af-4650-8496-eeec2d795c4a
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
Location: /v1/accounts/qa-efd87d57c7fa
X-Served-Region: us
Content-Length: 178

{"id":"acc_423d6d22-a45a-448c-84b1-3e3d358e01e8","handle":"qa-efd87d57c7fa","displayName":"QA efd87d57c7fa","region":"us","role":"user","createdAt":"2026-12-13T16:11:28.353156Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-19e9b139-2be3-4a67-a8b5-3b011262c07c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19e9b139-2be3-4a67-a8b5-3b011262c07c
Content-Type: application/json

--- request body ---
{"handle":"qa-f50faf6cde96","password":"****"}

--- response: 200 in 52 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-19e9b139-2be3-4a67-a8b5-3b011262c07c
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e6621b01-6ec1-4e11-ba14-bb0e68a15952"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-51d80b54-95a8-475b-9d0a-a0b3c4f7fcec

--- request headers ---
Accept: application/json
Idempotency-Key: qa-efe82555bcf343569dba72e51be8c1b4
X-Correlation-Id: qa-51d80b54-95a8-475b-9d0a-a0b3c4f7fcec
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 45 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-51d80b54-95a8-475b-9d0a-a0b3c4f7fcec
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
Location: /v1/credits/purchases/pur_f953ea4c-efca-42a3-8764-80656210188a
Content-Length: 144

{"id":"pur_f953ea4c-efca-42a3-8764-80656210188a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-13T16:11:28.502057644Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-66ab0a8a-3165-4253-ba18-c0d1b17f8fc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66ab0a8a-3165-4253-ba18-c0d1b17f8fc4
Content-Type: application/json

--- request body ---
{"handle":"qa-efd87d57c7fa","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-66ab0a8a-3165-4253-ba18-c0d1b17f8fc4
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_423d6d22-a45a-448c-84b1-3e3d358e01e8"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d9c91a17-1b24-49f1-8505-d8fc4998f3ad

--- request headers ---
Accept: application/json
Idempotency-Key: qa-efe82555bcf343569dba72e51be8c1b4
X-Correlation-Id: qa-d9c91a17-1b24-49f1-8505-d8fc4998f3ad
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9c91a17-1b24-49f1-8505-d8fc4998f3ad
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
Location: /v1/credits/purchases/pur_e024aa60-c9de-4dd6-8ab7-bfb5bbea738f
Content-Length: 144

{"id":"pur_e024aa60-c9de-4dd6-8ab7-bfb5bbea738f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-13T16:11:28.561656454Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-00be3227-965e-4c4b-a98e-7ae6fae206fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00be3227-965e-4c4b-a98e-7ae6fae206fa
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-00be3227-965e-4c4b-a98e-7ae6fae206fa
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
X-Served-Region: us
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-fa4f5928-521b-4a59-923f-8d65d169d88d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa4f5928-521b-4a59-923f-8d65d169d88d
Content-Type: application/json

--- request body ---
{"handle":"qa-efd87d57c7fa","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa4f5928-521b-4a59-923f-8d65d169d88d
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fa4f5928-521b-4a59-923f-8d65d169d88d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-722eb57e-297e-48b5-8d4e-c3ea0f544134

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-722eb57e-297e-48b5-8d4e-c3ea0f544134
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-722eb57e-297e-48b5-8d4e-c3ea0f544134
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b6602d90-12c2-4aaf-9dde-003da17ef3f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6602d90-12c2-4aaf-9dde-003da17ef3f9
Content-Type: application/json

--- request body ---
{"handle":"qa-f50faf6cde96","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b6602d90-12c2-4aaf-9dde-003da17ef3f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b6602d90-12c2-4aaf-9dde-003da17ef3f9"}
```
