# Transcript: Balance, ledger and purchase match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#creditResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-8ee2b4d1-c08b-4591-8596-62da2a8e07c2` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-51ff0c5a-b5bc-4833-ace3-8cfda03472a5` |
| 3 | `GET /v1/credits/balance` | 200 | 6 | `qa-63451aee-296f-4865-bf41-22ba440819ce` |
| 4 | `POST /v1/credits/purchases` | 201 | 14 | `qa-e18ff18d-795a-462d-923d-271ad9bf9f34` |
| 5 | `GET /v1/credits/ledger` | 200 | 12 | `qa-063029cd-2e98-4b7e-8e13-d6328895a088` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-372625f8-5a8b-45d4-9a4e-35cc99d6ae47` |
| 7 | `POST /v1/auth/token` | 401 | 9 | `qa-51100bd9-ca3e-4e8d-9d9d-562f28fd3e3d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8ee2b4d1-c08b-4591-8596-62da2a8e07c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ee2b4d1-c08b-4591-8596-62da2a8e07c2
Content-Type: application/json

--- request body ---
{"handle":"qa-f171cd9bd7a9","displayName":"QA f171cd9bd7a9","password":"****","region":"in"}

--- response: 201 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ee2b4d1-c08b-4591-8596-62da2a8e07c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 7
Location: /v1/accounts/qa-f171cd9bd7a9
X-Served-Region: in
Content-Length: 181

{"id":"acc_c21f599a-982c-4dfa-9772-5493d0cd02da","handle":"qa-f171cd9bd7a9","displayName":"QA f171cd9bd7a9","region":"in","role":"user","createdAt":"2026-12-18T08:28:20.424554842Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-51ff0c5a-b5bc-4833-ace3-8cfda03472a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51ff0c5a-b5bc-4833-ace3-8cfda03472a5
Content-Type: application/json

--- request body ---
{"handle":"qa-f171cd9bd7a9","password":"****"}

--- response: 200 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-51ff0c5a-b5bc-4833-ace3-8cfda03472a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c21f599a-982c-4dfa-9772-5493d0cd02da"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-63451aee-296f-4865-bf41-22ba440819ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63451aee-296f-4865-bf41-22ba440819ce
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-63451aee-296f-4865-bf41-22ba440819ce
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
X-Served-Region: in
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_c21f599a-982c-4dfa-9772-5493d0cd02da"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e18ff18d-795a-462d-923d-271ad9bf9f34

--- request headers ---
Accept: application/json
Idempotency-Key: qa-04dacd28ddeb4dc0b63dcf6d720996e9
X-Correlation-Id: qa-e18ff18d-795a-462d-923d-271ad9bf9f34
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e18ff18d-795a-462d-923d-271ad9bf9f34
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
X-Served-Region: in
Location: /v1/credits/purchases/pur_5e764859-b9aa-4603-a4bf-04271ee5ad98
Content-Length: 144

{"id":"pur_5e764859-b9aa-4603-a4bf-04271ee5ad98","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-18T08:28:20.477300911Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-063029cd-2e98-4b7e-8e13-d6328895a088

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-063029cd-2e98-4b7e-8e13-d6328895a088
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-063029cd-2e98-4b7e-8e13-d6328895a088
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
X-Served-Region: in
Content-Length: 398

{"items":[{"id":"led_6c8536d9-b95d-4059-9924-7f9c4055806b","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-18T08:28:20.424563773Z"},{"id":"led_c1bbf2ae-8763-4269-841b-01f172c53173","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_5e764859-b9aa-4603-a4bf-04271ee5ad98","createdAt":"2026-12-18T08:28:20.477300911Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-372625f8-5a8b-45d4-9a4e-35cc99d6ae47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-372625f8-5a8b-45d4-9a4e-35cc99d6ae47
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-372625f8-5a8b-45d4-9a4e-35cc99d6ae47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: in
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-51100bd9-ca3e-4e8d-9d9d-562f28fd3e3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51100bd9-ca3e-4e8d-9d9d-562f28fd3e3d
Content-Type: application/json

--- request body ---
{"handle":"qa-f171cd9bd7a9","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51100bd9-ca3e-4e8d-9d9d-562f28fd3e3d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-51100bd9-ca3e-4e8d-9d9d-562f28fd3e3d"}
```
