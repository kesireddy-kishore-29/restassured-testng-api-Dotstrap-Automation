# Transcript: An unknown credit pack is a 422 on packId

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#unknownPackIsA422` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-38673afc-46eb-458b-be4b-21a550035313` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-123114f9-e6e2-4871-ade8-22227578ab22` |
| 3 | `POST /v1/credits/purchases` | 422 | 12 | `qa-d483fc36-eddc-4b57-a236-1a69834543ec` |
| 4 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-0d1a0894-f46b-4d83-8f4b-1360cbfb2936` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-6efea7fb-c039-4f38-81d6-1debd43ac2a1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-38673afc-46eb-458b-be4b-21a550035313

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38673afc-46eb-458b-be4b-21a550035313
Content-Type: application/json

--- request body ---
{"handle":"qa-ea6bbabbfcb3","displayName":"QA ea6bbabbfcb3","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-38673afc-46eb-458b-be4b-21a550035313
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Location: /v1/accounts/qa-ea6bbabbfcb3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_353dd81a-bd10-405f-ae21-3eda662de5e3","handle":"qa-ea6bbabbfcb3","displayName":"QA ea6bbabbfcb3","region":"eu","role":"user","createdAt":"2026-12-14T17:40:20.786593308Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-123114f9-e6e2-4871-ade8-22227578ab22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-123114f9-e6e2-4871-ade8-22227578ab22
Content-Type: application/json

--- request body ---
{"handle":"qa-ea6bbabbfcb3","password":"****"}

--- response: 200 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-123114f9-e6e2-4871-ade8-22227578ab22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_353dd81a-bd10-405f-ae21-3eda662de5e3"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d483fc36-eddc-4b57-a236-1a69834543ec

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4e437a359d4546d49086bbaef8f3eeee
X-Correlation-Id: qa-d483fc36-eddc-4b57-a236-1a69834543ec
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d483fc36-eddc-4b57-a236-1a69834543ec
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-d483fc36-eddc-4b57-a236-1a69834543ec","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0d1a0894-f46b-4d83-8f4b-1360cbfb2936

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d1a0894-f46b-4d83-8f4b-1360cbfb2936
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0d1a0894-f46b-4d83-8f4b-1360cbfb2936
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-6efea7fb-c039-4f38-81d6-1debd43ac2a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6efea7fb-c039-4f38-81d6-1debd43ac2a1
Content-Type: application/json

--- request body ---
{"handle":"qa-ea6bbabbfcb3","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6efea7fb-c039-4f38-81d6-1debd43ac2a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6efea7fb-c039-4f38-81d6-1debd43ac2a1"}
```
