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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-6615d72d-5b76-45d3-91e5-9c7404c9c7b8` |
| 2 | `POST /v1/auth/token` | 200 | 14 | `qa-21bf1cd1-fddc-4c61-9039-471249230236` |
| 3 | `GET /v1/credits/balance` | 200 | 6 | `qa-92439cbc-4df2-45eb-bf61-dde27c87a07b` |
| 4 | `POST /v1/credits/purchases` | 201 | 12 | `qa-5f4d0686-eed4-4b07-9026-d697bc9ac2e5` |
| 5 | `GET /v1/credits/ledger` | 200 | 8 | `qa-bf233754-ec6d-4b18-841b-17a4d4ad5262` |
| 6 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-9eb76c3e-9a21-42ee-86b8-bcd1c22cbfcc` |
| 7 | `POST /v1/auth/token` | 401 | 15 | `qa-be011dc6-ac1d-4199-a782-22927563dea0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6615d72d-5b76-45d3-91e5-9c7404c9c7b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6615d72d-5b76-45d3-91e5-9c7404c9c7b8
Content-Type: application/json

--- request body ---
{"handle":"qa-544fd60545ea","displayName":"QA 544fd60545ea","password":"****","region":"in"}

--- response: 201 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-6615d72d-5b76-45d3-91e5-9c7404c9c7b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 7
Location: /v1/accounts/qa-544fd60545ea
X-Served-Region: in
Content-Length: 181

{"id":"acc_b06dbdc5-cfe0-4b07-a324-30ed6dac901a","handle":"qa-544fd60545ea","displayName":"QA 544fd60545ea","region":"in","role":"user","createdAt":"2027-01-02T09:20:02.227613113Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-21bf1cd1-fddc-4c61-9039-471249230236

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21bf1cd1-fddc-4c61-9039-471249230236
Content-Type: application/json

--- request body ---
{"handle":"qa-544fd60545ea","password":"****"}

--- response: 200 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-21bf1cd1-fddc-4c61-9039-471249230236
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b06dbdc5-cfe0-4b07-a324-30ed6dac901a"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-92439cbc-4df2-45eb-bf61-dde27c87a07b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92439cbc-4df2-45eb-bf61-dde27c87a07b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-92439cbc-4df2-45eb-bf61-dde27c87a07b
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

{"balance":5,"currency":"credits","accountId":"acc_b06dbdc5-cfe0-4b07-a324-30ed6dac901a"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5f4d0686-eed4-4b07-9026-d697bc9ac2e5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-272c7669024e49fdbd09b2ddeeaca547
X-Correlation-Id: qa-5f4d0686-eed4-4b07-9026-d697bc9ac2e5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f4d0686-eed4-4b07-9026-d697bc9ac2e5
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
Location: /v1/credits/purchases/pur_c803c1bf-c459-42d1-81ae-753e5e87b652
Content-Length: 144

{"id":"pur_c803c1bf-c459-42d1-81ae-753e5e87b652","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-02T09:20:02.286089342Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-bf233754-ec6d-4b18-841b-17a4d4ad5262

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf233754-ec6d-4b18-841b-17a4d4ad5262
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf233754-ec6d-4b18-841b-17a4d4ad5262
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

{"items":[{"id":"led_e43c36f9-f44d-4af4-bf63-6d59a7e4537e","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2027-01-02T09:20:02.227620510Z"},{"id":"led_ed8659bd-4de3-43a3-9b26-6fe74f4b982f","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_c803c1bf-c459-42d1-81ae-753e5e87b652","createdAt":"2027-01-02T09:20:02.286089342Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9eb76c3e-9a21-42ee-86b8-bcd1c22cbfcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9eb76c3e-9a21-42ee-86b8-bcd1c22cbfcc
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9eb76c3e-9a21-42ee-86b8-bcd1c22cbfcc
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
correlation: qa-be011dc6-ac1d-4199-a782-22927563dea0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be011dc6-ac1d-4199-a782-22927563dea0
Content-Type: application/json

--- request body ---
{"handle":"qa-544fd60545ea","password":"****"}

--- response: 401 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be011dc6-ac1d-4199-a782-22927563dea0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-be011dc6-ac1d-4199-a782-22927563dea0"}
```
