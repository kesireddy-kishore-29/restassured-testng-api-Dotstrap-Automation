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
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-bfc28c4f-3c2d-47a0-bb18-ada2dcd87358` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-c9e6cdd5-45e6-4780-bdf9-00b9a0a0bbe9` |
| 3 | `GET /v1/credits/balance` | 200 | 6 | `qa-3d6541a0-8dfb-42ed-bfcc-95d10ca6c704` |
| 4 | `POST /v1/credits/purchases` | 201 | 18 | `qa-e4d6e5e9-968b-4b27-9288-0cad620f25e1` |
| 5 | `GET /v1/credits/ledger` | 200 | 19 | `qa-a7da7cd1-0b79-4027-bc04-f943443ddbbc` |
| 6 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-43f18f08-aeee-47ce-9728-8ac8fb14f4e7` |
| 7 | `POST /v1/auth/token` | 401 | 15 | `qa-dcf7e599-b1de-491c-a355-fd928c38527d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bfc28c4f-3c2d-47a0-bb18-ada2dcd87358

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfc28c4f-3c2d-47a0-bb18-ada2dcd87358
Content-Type: application/json

--- request body ---
{"handle":"qa-1eb1042ecf17","displayName":"QA 1eb1042ecf17","password":"****","region":"in"}

--- response: 201 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-bfc28c4f-3c2d-47a0-bb18-ada2dcd87358
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 6
Location: /v1/accounts/qa-1eb1042ecf17
X-Served-Region: in
Content-Length: 181

{"id":"acc_e4ba9e0e-efeb-497c-91fe-8c303f280cb9","handle":"qa-1eb1042ecf17","displayName":"QA 1eb1042ecf17","region":"in","role":"user","createdAt":"2026-12-29T09:44:24.479891513Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c9e6cdd5-45e6-4780-bdf9-00b9a0a0bbe9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9e6cdd5-45e6-4780-bdf9-00b9a0a0bbe9
Content-Type: application/json

--- request body ---
{"handle":"qa-1eb1042ecf17","password":"****"}

--- response: 200 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9e6cdd5-45e6-4780-bdf9-00b9a0a0bbe9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e4ba9e0e-efeb-497c-91fe-8c303f280cb9"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-3d6541a0-8dfb-42ed-bfcc-95d10ca6c704

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d6541a0-8dfb-42ed-bfcc-95d10ca6c704
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d6541a0-8dfb-42ed-bfcc-95d10ca6c704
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

{"balance":5,"currency":"credits","accountId":"acc_e4ba9e0e-efeb-497c-91fe-8c303f280cb9"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e4d6e5e9-968b-4b27-9288-0cad620f25e1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8780900a8cbd47538d20e8909978f267
X-Correlation-Id: qa-e4d6e5e9-968b-4b27-9288-0cad620f25e1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4d6e5e9-968b-4b27-9288-0cad620f25e1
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
Location: /v1/credits/purchases/pur_2eed1bb6-7bdf-4553-b704-4ca1eec9cbf5
Content-Length: 144

{"id":"pur_2eed1bb6-7bdf-4553-b704-4ca1eec9cbf5","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-29T09:44:24.544819749Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-a7da7cd1-0b79-4027-bc04-f943443ddbbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7da7cd1-0b79-4027-bc04-f943443ddbbc
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7da7cd1-0b79-4027-bc04-f943443ddbbc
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

{"items":[{"id":"led_7b1ee559-d24f-41aa-a250-b169f04e3c2c","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-29T09:44:24.479903814Z"},{"id":"led_7f03eb3d-4645-4a75-a149-c494bed98034","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_2eed1bb6-7bdf-4553-b704-4ca1eec9cbf5","createdAt":"2026-12-29T09:44:24.544819749Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-43f18f08-aeee-47ce-9728-8ac8fb14f4e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43f18f08-aeee-47ce-9728-8ac8fb14f4e7
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-43f18f08-aeee-47ce-9728-8ac8fb14f4e7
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
correlation: qa-dcf7e599-b1de-491c-a355-fd928c38527d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcf7e599-b1de-491c-a355-fd928c38527d
Content-Type: application/json

--- request body ---
{"handle":"qa-1eb1042ecf17","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dcf7e599-b1de-491c-a355-fd928c38527d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dcf7e599-b1de-491c-a355-fd928c38527d"}
```
