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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-53b19324-c34d-48e0-820d-2b68618d8432` |
| 2 | `POST /v1/auth/token` | 200 | 31 | `qa-95336f76-4ece-4cf3-8bd7-702591787d07` |
| 3 | `POST /v1/credits/purchases` | 422 | 19 | `qa-18cd4fb7-eda0-47da-93de-8ddf0da3af0b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-46bf8f15-4c88-4ce3-8f06-943e3d126341` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-868c5508-d8ad-498d-9f4c-fc4f91d713ca` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-53b19324-c34d-48e0-820d-2b68618d8432

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53b19324-c34d-48e0-820d-2b68618d8432
Content-Type: application/json

--- request body ---
{"handle":"qa-daf5917bdfd2","displayName":"QA daf5917bdfd2","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-53b19324-c34d-48e0-820d-2b68618d8432
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Location: /v1/accounts/qa-daf5917bdfd2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7f0da29d-6e0e-4374-8b6e-d7389268aea4","handle":"qa-daf5917bdfd2","displayName":"QA daf5917bdfd2","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.787881084Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-95336f76-4ece-4cf3-8bd7-702591787d07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95336f76-4ece-4cf3-8bd7-702591787d07
Content-Type: application/json

--- request body ---
{"handle":"qa-daf5917bdfd2","password":"****"}

--- response: 200 in 31 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-95336f76-4ece-4cf3-8bd7-702591787d07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7f0da29d-6e0e-4374-8b6e-d7389268aea4"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-18cd4fb7-eda0-47da-93de-8ddf0da3af0b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-613410e2e5344d869779b56c28c14d62
X-Correlation-Id: qa-18cd4fb7-eda0-47da-93de-8ddf0da3af0b
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18cd4fb7-eda0-47da-93de-8ddf0da3af0b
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-18cd4fb7-eda0-47da-93de-8ddf0da3af0b","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-46bf8f15-4c88-4ce3-8f06-943e3d126341

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46bf8f15-4c88-4ce3-8f06-943e3d126341
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-46bf8f15-4c88-4ce3-8f06-943e3d126341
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
correlation: qa-868c5508-d8ad-498d-9f4c-fc4f91d713ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-868c5508-d8ad-498d-9f4c-fc4f91d713ca
Content-Type: application/json

--- request body ---
{"handle":"qa-daf5917bdfd2","password":"****"}

--- response: 401 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-868c5508-d8ad-498d-9f4c-fc4f91d713ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-868c5508-d8ad-498d-9f4c-fc4f91d713ca"}
```
