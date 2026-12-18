# Transcript: Ten concurrent purchases are all counted, exactly once

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.LedgerConsistencyTest#concurrentPurchasesSumCorrectly` |
| Features | FEAT-LEDGER-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 25 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-f5417601-20aa-45a4-9875-8a7fdd52870e` |
| 5 | `POST /v1/auth/token` | 200 | 19 | `qa-26fce6c6-7a20-4c50-a8b8-b94186bed00c` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-c1c11ce4-f970-4567-9903-799189e0c524` |
| 7 | `POST /v1/auth/token` | 200 | 18 | `qa-d54e13c4-87bc-434c-9b58-2639c8859662` |
| 2 | `POST /v1/auth/token` | 200 | 44 | `qa-bac92f5e-06a5-4ddd-a64a-df08589a356a` |
| 6 | `POST /v1/auth/token` | 200 | 52 | `qa-50dc97fb-74df-4982-990c-2faff8cc19c6` |
| 4 | `POST /v1/auth/token` | 200 | 47 | `qa-ad5011d0-21e0-4d43-b686-9fc6bc8a8b03` |
| 15 | `POST /v1/credits/purchases` | 201 | 29 | `qa-5447b12f-1662-4bb6-b10f-8c6351484275` |
| 9 | `POST /v1/auth/token` | 200 | 77 | `qa-95f7b129-0abd-4606-a28e-96007e98f17a` |
| 11 | `POST /v1/auth/token` | 200 | 41 | `qa-b51cea4b-5b16-4b20-a141-5ec9827fe466` |
| 8 | `POST /v1/auth/token` | 200 | 91 | `qa-665033b4-f240-43c3-b79d-640d7aab1026` |
| 10 | `POST /v1/auth/token` | 200 | 52 | `qa-1d6a536b-f45a-4cc2-991b-06606040b807` |
| 14 | `POST /v1/credits/purchases` | 201 | 46 | `qa-1255d2f6-34c0-4d50-a383-8f49e40dec29` |
| 16 | `POST /v1/credits/purchases` | 201 | 34 | `qa-5a2a7677-92ea-483f-82ba-a484e9236d9d` |
| 17 | `POST /v1/credits/purchases` | 201 | 36 | `qa-0b27cf65-5bbb-4183-a9dc-c6797658ab56` |
| 13 | `POST /v1/credits/purchases` | 201 | 36 | `qa-fc2195c6-c105-4f8b-af26-bb4fabe7a9b4` |
| 12 | `POST /v1/credits/purchases` | 201 | 64 | `qa-33cd4855-07d7-4119-9980-a258f10a08b8` |
| 20 | `POST /v1/credits/purchases` | 201 | 20 | `qa-b0d61124-129b-4834-8b20-fcffc30a4993` |
| 19 | `POST /v1/credits/purchases` | 201 | 29 | `qa-fe568a2d-af5b-4ab7-898e-b8d3baa03bb5` |
| 18 | `POST /v1/credits/purchases` | 201 | 29 | `qa-d4758c86-9898-486f-9553-5179c67d5c33` |
| 21 | `POST /v1/credits/purchases` | 201 | 28 | `qa-07ec32ff-e2ec-4cce-884d-41eabb160276` |
| 22 | `POST /v1/auth/token` | 200 | 36 | `qa-9de5088c-878c-458a-b795-b7462ae2d92e` |
| 23 | `GET /v1/credits/ledger` | 200 | 40 | `qa-ee7315e4-2a65-40ae-a758-ee7f8e756ba5` |
| 24 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-027320bd-810d-4bf2-94d8-31a77c5e836b` |
| 25 | `POST /v1/auth/token` | 401 | 11 | `qa-320c1181-40ce-483a-bf59-e2a7c6b52040` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f5417601-20aa-45a4-9875-8a7fdd52870e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5417601-20aa-45a4-9875-8a7fdd52870e
Content-Type: application/json

--- request body ---
{"handle":"qa-211c29d06337","displayName":"QA 211c29d06337","password":"****","region":"us"}

--- response: 201 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5417601-20aa-45a4-9875-8a7fdd52870e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-211c29d06337
X-Served-Region: us
Content-Length: 181

{"id":"acc_ceea04ed-08de-400f-8cee-f62d8ff56124","handle":"qa-211c29d06337","displayName":"QA 211c29d06337","region":"us","role":"user","createdAt":"2026-12-12T17:00:12.959919796Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-26fce6c6-7a20-4c50-a8b8-b94186bed00c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26fce6c6-7a20-4c50-a8b8-b94186bed00c
Content-Type: application/json

--- request body ---
{"handle":"qa-211c29d06337","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-26fce6c6-7a20-4c50-a8b8-b94186bed00c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ceea04ed-08de-400f-8cee-f62d8ff56124"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c1c11ce4-f970-4567-9903-799189e0c524

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1c11ce4-f970-4567-9903-799189e0c524
Content-Type: application/json

--- request body ---
{"handle":"qa-211c29d06337","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1c11ce4-f970-4567-9903-799189e0c524
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ceea04ed-08de-400f-8cee-f62d8ff56124"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-d54e13c4-87bc-434c-9b58-2639c8859662

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d54e13c4-87bc-434c-9b58-2639c8859662
Content-Type: application/json

--- request body ---
{"handle":"qa-211c29d06337","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-d54e13c4-87bc-434c-9b58-2639c8859662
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ceea04ed-08de-400f-8cee-f62d8ff56124"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-bac92f5e-06a5-4ddd-a64a-df08589a356a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bac92f5e-06a5-4ddd-a64a-df08589a356a
Content-Type: application/json

--- request body ---
{"handle":"qa-211c29d06337","password":"****"}

--- response: 200 in 44 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-bac92f5e-06a5-4ddd-a64a-df08589a356a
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ceea04ed-08de-400f-8cee-f62d8ff56124"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-50dc97fb-74df-4982-990c-2faff8cc19c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50dc97fb-74df-4982-990c-2faff8cc19c6
Content-Type: application/json

--- request body ---
{"handle":"qa-211c29d06337","password":"****"}

--- response: 200 in 52 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-50dc97fb-74df-4982-990c-2faff8cc19c6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ceea04ed-08de-400f-8cee-f62d8ff56124"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-ad5011d0-21e0-4d43-b686-9fc6bc8a8b03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad5011d0-21e0-4d43-b686-9fc6bc8a8b03
Content-Type: application/json

--- request body ---
{"handle":"qa-211c29d06337","password":"****"}

--- response: 200 in 47 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad5011d0-21e0-4d43-b686-9fc6bc8a8b03
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ceea04ed-08de-400f-8cee-f62d8ff56124"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5447b12f-1662-4bb6-b10f-8c6351484275

--- request headers ---
Accept: application/json
Idempotency-Key: qa-86edec261669442183c08d8b4a2e9c6a
X-Correlation-Id: qa-5447b12f-1662-4bb6-b10f-8c6351484275
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-5447b12f-1662-4bb6-b10f-8c6351484275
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
Location: /v1/credits/purchases/pur_d6c8fb9b-a7ed-418b-909e-a62f2949bc69
Content-Length: 144

{"id":"pur_d6c8fb9b-a7ed-418b-909e-a62f2949bc69","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-12T17:00:13.106981715Z"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-95f7b129-0abd-4606-a28e-96007e98f17a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95f7b129-0abd-4606-a28e-96007e98f17a
Content-Type: application/json

--- request body ---
{"handle":"qa-211c29d06337","password":"****"}

--- response: 200 in 77 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-95f7b129-0abd-4606-a28e-96007e98f17a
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ceea04ed-08de-400f-8cee-f62d8ff56124"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-b51cea4b-5b16-4b20-a141-5ec9827fe466

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b51cea4b-5b16-4b20-a141-5ec9827fe466
Content-Type: application/json

--- request body ---
{"handle":"qa-211c29d06337","password":"****"}

--- response: 200 in 41 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-b51cea4b-5b16-4b20-a141-5ec9827fe466
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ceea04ed-08de-400f-8cee-f62d8ff56124"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-665033b4-f240-43c3-b79d-640d7aab1026

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-665033b4-f240-43c3-b79d-640d7aab1026
Content-Type: application/json

--- request body ---
{"handle":"qa-211c29d06337","password":"****"}

--- response: 200 in 91 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-665033b4-f240-43c3-b79d-640d7aab1026
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ceea04ed-08de-400f-8cee-f62d8ff56124"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-1d6a536b-f45a-4cc2-991b-06606040b807

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d6a536b-f45a-4cc2-991b-06606040b807
Content-Type: application/json

--- request body ---
{"handle":"qa-211c29d06337","password":"****"}

--- response: 200 in 52 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d6a536b-f45a-4cc2-991b-06606040b807
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ceea04ed-08de-400f-8cee-f62d8ff56124"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1255d2f6-34c0-4d50-a383-8f49e40dec29

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1509f67a94374c90aefa7b58135f09b6
X-Correlation-Id: qa-1255d2f6-34c0-4d50-a383-8f49e40dec29
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 46 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-1255d2f6-34c0-4d50-a383-8f49e40dec29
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
Location: /v1/credits/purchases/pur_c09e603f-0873-4631-9e8f-f8f166f8a528
Content-Length: 144

{"id":"pur_c09e603f-0873-4631-9e8f-f8f166f8a528","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-12T17:00:13.105750343Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5a2a7677-92ea-483f-82ba-a484e9236d9d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c13a3a04709f487b97c0edcf04c4cdbb
X-Correlation-Id: qa-5a2a7677-92ea-483f-82ba-a484e9236d9d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 34 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a2a7677-92ea-483f-82ba-a484e9236d9d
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
Location: /v1/credits/purchases/pur_367b2dea-c172-4ab6-9274-b99eb0cf1f4c
Content-Length: 144

{"id":"pur_367b2dea-c172-4ab6-9274-b99eb0cf1f4c","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-12T17:00:13.123171082Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0b27cf65-5bbb-4183-a9dc-c6797658ab56

--- request headers ---
Accept: application/json
Idempotency-Key: qa-df1488655c6c407aad577bd761748dd8
X-Correlation-Id: qa-0b27cf65-5bbb-4183-a9dc-c6797658ab56
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 36 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b27cf65-5bbb-4183-a9dc-c6797658ab56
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
Location: /v1/credits/purchases/pur_56adff73-9c18-4c9f-83ca-0e61ff5a23fc
Content-Length: 144

{"id":"pur_56adff73-9c18-4c9f-83ca-0e61ff5a23fc","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-12T17:00:13.130388324Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-fc2195c6-c105-4f8b-af26-bb4fabe7a9b4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-5004fa5682034c92aa433d968fb555a8
X-Correlation-Id: qa-fc2195c6-c105-4f8b-af26-bb4fabe7a9b4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 36 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc2195c6-c105-4f8b-af26-bb4fabe7a9b4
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
Location: /v1/credits/purchases/pur_0f353f2b-b1ee-41ae-949a-dc6a5547fc6f
Content-Length: 144

{"id":"pur_0f353f2b-b1ee-41ae-949a-dc6a5547fc6f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-12T17:00:13.102481206Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-33cd4855-07d7-4119-9980-a258f10a08b8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-096c8202d8db4873a60bb0ba7f1409c5
X-Correlation-Id: qa-33cd4855-07d7-4119-9980-a258f10a08b8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 64 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-33cd4855-07d7-4119-9980-a258f10a08b8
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
Location: /v1/credits/purchases/pur_7490633f-c532-4a42-bb48-9ef4a6c3eeff
Content-Length: 144

{"id":"pur_7490633f-c532-4a42-bb48-9ef4a6c3eeff","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-12T17:00:13.102897952Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b0d61124-129b-4834-8b20-fcffc30a4993

--- request headers ---
Accept: application/json
Idempotency-Key: qa-5e1b0098bb674665b41e30b0e5897e8b
X-Correlation-Id: qa-b0d61124-129b-4834-8b20-fcffc30a4993
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0d61124-129b-4834-8b20-fcffc30a4993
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
Location: /v1/credits/purchases/pur_9c10c02a-7abd-4909-8208-5673308d1731
Content-Length: 144

{"id":"pur_9c10c02a-7abd-4909-8208-5673308d1731","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-12T17:00:13.149134188Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-fe568a2d-af5b-4ab7-898e-b8d3baa03bb5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-53dfab52c26c413eb156db66af9acd9b
X-Correlation-Id: qa-fe568a2d-af5b-4ab7-898e-b8d3baa03bb5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe568a2d-af5b-4ab7-898e-b8d3baa03bb5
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
Location: /v1/credits/purchases/pur_aafc6b4d-e45f-451c-822e-e9faffa2cc2d
Content-Length: 144

{"id":"pur_aafc6b4d-e45f-451c-822e-e9faffa2cc2d","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-12T17:00:13.160120793Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d4758c86-9898-486f-9553-5179c67d5c33

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e699e8bacbba4741b0caa429c9e473e6
X-Correlation-Id: qa-d4758c86-9898-486f-9553-5179c67d5c33
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4758c86-9898-486f-9553-5179c67d5c33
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
Location: /v1/credits/purchases/pur_89aac4ab-156e-4993-896b-e4d9a35f7773
Content-Length: 144

{"id":"pur_89aac4ab-156e-4993-896b-e4d9a35f7773","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-12T17:00:13.152751245Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-07ec32ff-e2ec-4cce-884d-41eabb160276

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cfd296f3ead443849faa0e6b808b2a66
X-Correlation-Id: qa-07ec32ff-e2ec-4cce-884d-41eabb160276
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-07ec32ff-e2ec-4cce-884d-41eabb160276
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
Location: /v1/credits/purchases/pur_c7cab8c4-c55d-4b9b-86c4-0483aaa66a81
Content-Length: 145

{"id":"pur_c7cab8c4-c55d-4b9b-86c4-0483aaa66a81","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-12T17:00:13.167947880Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-9de5088c-878c-458a-b795-b7462ae2d92e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9de5088c-878c-458a-b795-b7462ae2d92e
Content-Type: application/json

--- request body ---
{"handle":"qa-211c29d06337","password":"****"}

--- response: 200 in 36 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-9de5088c-878c-458a-b795-b7462ae2d92e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ceea04ed-08de-400f-8cee-f62d8ff56124"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-ee7315e4-2a65-40ae-a758-ee7f8e756ba5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee7315e4-2a65-40ae-a758-ee7f8e756ba5
Content-Type: application/json

--- response: 200 in 40 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee7315e4-2a65-40ae-a758-ee7f8e756ba5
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
Content-Encoding: gzip
Content-Length: 767

{"items":[{"id":"led_84572a7d-1637-42e6-9977-f07c15e0d7e3","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-12T17:00:12.959929664Z"},{"id":"led_0b28d411-c2e2-49d2-9a99-c007dc196f57","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_0f353f2b-b1ee-41ae-949a-dc6a5547fc6f","createdAt":"2026-12-12T17:00:13.102481206Z"},{"id":"led_365130e6-d516-44e0-bc6f-7208b8a63965","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_7490633f-c532-4a42-bb48-9ef4a6c3eeff","createdAt":"2026-12-12T17:00:13.102897952Z"},{"id":"led_974fe0ea-df6b-45e7-8fc4-acf4b1cb8741","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_c09e603f-0873-4631-9e8f-f8f166f8a528","createdAt":"2026-12-12T17:00:13.105750343Z"},{"id":"led_96d778b5-2bef-4975-9eb3-cf13a67f78cd","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_d6c8fb9b-a7ed-418b-909e-a62f2949bc69","createdAt":"2026-12-12T17:00:13.106981715Z"},{"id":"led_cdc25201-9589-4198-a30b-2df19db76ee2","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_367b2dea-c172-4ab6-9274-b99eb0cf1f4c","createdAt":"2026-12-12T17:00:13.123171082Z"},{"id":"led_0dda1ada-1139-41e8-b693-273f6cb10bff","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_56adff73-9c18-4c9f-83ca-0e61ff5a23fc","createdAt":"2026-12-12T17:00:13.130388324Z"},{"id":"led_203ce55f-3125-471b-89c0-fd69e2793057","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_9c10c02a-7abd-4909-8208-5673308d1731","createdAt":"2026-12-12T17:00:13.149134188Z"},{"id":"led_bd5dbe2b-f46a-4e42-aabe-d1c1de67e331","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_89aac4ab-156e-4993-896b-e4d9a35f7773","createdAt":"2026-12-12T17:00:13.152751245Z"},{"id":"led_da8e5a89-a06a-44a2-8c4b-8100a888ea51","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_aafc6b4d-e45f-451c-822e-e9faffa2cc2d","createdAt":"2026-12-12T17:00:13.160120793Z"},{"id":"led_538a0586-7383-4ca3-95b1-0464904148dc","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_c7cab8c4-c55d-4b9b-86c4-0483aaa66a81","createdAt":"2026-12-12T17:00:13.167947880Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-027320bd-810d-4bf2-94d8-31a77c5e836b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-027320bd-810d-4bf2-94d8-31a77c5e836b
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-027320bd-810d-4bf2-94d8-31a77c5e836b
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

## 25. POST /v1/auth/token

```text
#25 POST http://localhost:7070/v1/auth/token
correlation: qa-320c1181-40ce-483a-bf59-e2a7c6b52040

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-320c1181-40ce-483a-bf59-e2a7c6b52040
Content-Type: application/json

--- request body ---
{"handle":"qa-211c29d06337","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-320c1181-40ce-483a-bf59-e2a7c6b52040
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-320c1181-40ce-483a-bf59-e2a7c6b52040"}
```
