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
| 1 | `POST /v1/accounts` | 201 | 400 | `qa-272e4a1e-9644-4af8-a500-d6b35847e635` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-3e03942c-ff19-4be8-ae51-bf44b9cf8638` |
| 2 | `POST /v1/auth/token` | 200 | 33 | `qa-36e996d8-fc53-479c-a86e-4d959e39950e` |
| 8 | `POST /v1/auth/token` | 200 | 31 | `qa-3baf7052-9935-4f2e-879d-7df312eccfa4` |
| 4 | `POST /v1/auth/token` | 200 | 55 | `qa-ba30d650-7f28-4dbc-bf83-1bd0658f16f1` |
| 7 | `POST /v1/auth/token` | 200 | 54 | `qa-a15b56d3-f677-4fa0-ad74-759843ad79fe` |
| 6 | `POST /v1/auth/token` | 200 | 60 | `qa-8975a6ee-da61-4985-aa4f-007891ab203c` |
| 5 | `POST /v1/auth/token` | 200 | 66 | `qa-68404930-5183-4ed4-8a80-afa97f2b91a0` |
| 10 | `POST /v1/auth/token` | 200 | 39 | `qa-a64bda84-e9a9-49b8-91ec-ba85d2556d61` |
| 9 | `POST /v1/auth/token` | 200 | 56 | `qa-44138e15-cbf3-4d51-a556-e5ea043d3d60` |
| 11 | `POST /v1/auth/token` | 200 | 41 | `qa-c196e663-33e0-438d-b9a8-183a318cfb30` |
| 13 | `POST /v1/credits/purchases` | 201 | 55 | `qa-209a9a68-7cc3-4cad-8410-da4a5b9abec4` |
| 15 | `POST /v1/credits/purchases` | 201 | 55 | `qa-ae626905-c483-46b4-89ec-e698eead9a70` |
| 20 | `POST /v1/credits/purchases` | 201 | 46 | `qa-625ae666-69e5-4a77-995b-b4508d42b281` |
| 16 | `POST /v1/credits/purchases` | 201 | 54 | `qa-91b8ff94-b85a-4261-934c-aa5173924b7c` |
| 17 | `POST /v1/credits/purchases` | 201 | 56 | `qa-2aee438f-fd56-4639-a727-db9773af75a1` |
| 19 | `POST /v1/credits/purchases` | 201 | 50 | `qa-1ac45cab-633c-4a3d-b1a8-e6a8a6ea7707` |
| 12 | `POST /v1/credits/purchases` | 201 | 62 | `qa-a00d64a5-32dc-4670-ba7c-d641144809d9` |
| 14 | `POST /v1/credits/purchases` | 201 | 61 | `qa-0a4f00da-c3fb-467a-8265-063936b1801b` |
| 21 | `POST /v1/credits/purchases` | 201 | 51 | `qa-539cba58-a084-4226-a560-df9709035d0c` |
| 18 | `POST /v1/credits/purchases` | 201 | 60 | `qa-2d0d5f97-1a19-4e50-b68e-8e46bd9cfc19` |
| 22 | `POST /v1/auth/token` | 200 | 20 | `qa-f3231663-1bcc-4720-8ff3-e9febe6fe57f` |
| 23 | `GET /v1/credits/ledger` | 200 | 33 | `qa-a29f3bde-9b20-4d76-b133-9ae3b3fb1faa` |
| 24 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-20ed5d79-ecd4-4791-b055-183c98fa8db5` |
| 25 | `POST /v1/auth/token` | 401 | 12 | `qa-45825ab5-d8db-45b6-8eb0-14671fe204ce` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-272e4a1e-9644-4af8-a500-d6b35847e635

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-272e4a1e-9644-4af8-a500-d6b35847e635
Content-Type: application/json

--- request body ---
{"handle":"qa-457e721d081e","displayName":"QA 457e721d081e","password":"****","region":"us"}

--- response: 201 in 400 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-272e4a1e-9644-4af8-a500-d6b35847e635
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-457e721d081e
X-Served-Region: us
Content-Length: 181

{"id":"acc_cce55a9a-5777-4518-91c5-16f57c601131","handle":"qa-457e721d081e","displayName":"QA 457e721d081e","region":"us","role":"user","createdAt":"2026-12-15T21:50:30.507241962Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3e03942c-ff19-4be8-ae51-bf44b9cf8638

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e03942c-ff19-4be8-ae51-bf44b9cf8638
Content-Type: application/json

--- request body ---
{"handle":"qa-457e721d081e","password":"****"}

--- response: 200 in 30 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e03942c-ff19-4be8-ae51-bf44b9cf8638
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cce55a9a-5777-4518-91c5-16f57c601131"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-36e996d8-fc53-479c-a86e-4d959e39950e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36e996d8-fc53-479c-a86e-4d959e39950e
Content-Type: application/json

--- request body ---
{"handle":"qa-457e721d081e","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-36e996d8-fc53-479c-a86e-4d959e39950e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cce55a9a-5777-4518-91c5-16f57c601131"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-3baf7052-9935-4f2e-879d-7df312eccfa4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3baf7052-9935-4f2e-879d-7df312eccfa4
Content-Type: application/json

--- request body ---
{"handle":"qa-457e721d081e","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-3baf7052-9935-4f2e-879d-7df312eccfa4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cce55a9a-5777-4518-91c5-16f57c601131"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-ba30d650-7f28-4dbc-bf83-1bd0658f16f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba30d650-7f28-4dbc-bf83-1bd0658f16f1
Content-Type: application/json

--- request body ---
{"handle":"qa-457e721d081e","password":"****"}

--- response: 200 in 55 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba30d650-7f28-4dbc-bf83-1bd0658f16f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cce55a9a-5777-4518-91c5-16f57c601131"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-a15b56d3-f677-4fa0-ad74-759843ad79fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a15b56d3-f677-4fa0-ad74-759843ad79fe
Content-Type: application/json

--- request body ---
{"handle":"qa-457e721d081e","password":"****"}

--- response: 200 in 54 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-a15b56d3-f677-4fa0-ad74-759843ad79fe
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cce55a9a-5777-4518-91c5-16f57c601131"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8975a6ee-da61-4985-aa4f-007891ab203c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8975a6ee-da61-4985-aa4f-007891ab203c
Content-Type: application/json

--- request body ---
{"handle":"qa-457e721d081e","password":"****"}

--- response: 200 in 60 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-8975a6ee-da61-4985-aa4f-007891ab203c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cce55a9a-5777-4518-91c5-16f57c601131"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-68404930-5183-4ed4-8a80-afa97f2b91a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68404930-5183-4ed4-8a80-afa97f2b91a0
Content-Type: application/json

--- request body ---
{"handle":"qa-457e721d081e","password":"****"}

--- response: 200 in 66 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-68404930-5183-4ed4-8a80-afa97f2b91a0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cce55a9a-5777-4518-91c5-16f57c601131"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-a64bda84-e9a9-49b8-91ec-ba85d2556d61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a64bda84-e9a9-49b8-91ec-ba85d2556d61
Content-Type: application/json

--- request body ---
{"handle":"qa-457e721d081e","password":"****"}

--- response: 200 in 39 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-a64bda84-e9a9-49b8-91ec-ba85d2556d61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cce55a9a-5777-4518-91c5-16f57c601131"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-44138e15-cbf3-4d51-a556-e5ea043d3d60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44138e15-cbf3-4d51-a556-e5ea043d3d60
Content-Type: application/json

--- request body ---
{"handle":"qa-457e721d081e","password":"****"}

--- response: 200 in 56 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-44138e15-cbf3-4d51-a556-e5ea043d3d60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cce55a9a-5777-4518-91c5-16f57c601131"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-c196e663-33e0-438d-b9a8-183a318cfb30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c196e663-33e0-438d-b9a8-183a318cfb30
Content-Type: application/json

--- request body ---
{"handle":"qa-457e721d081e","password":"****"}

--- response: 200 in 41 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-c196e663-33e0-438d-b9a8-183a318cfb30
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cce55a9a-5777-4518-91c5-16f57c601131"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-209a9a68-7cc3-4cad-8410-da4a5b9abec4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1c948f1d56354134a1a3749407b62fc6
X-Correlation-Id: qa-209a9a68-7cc3-4cad-8410-da4a5b9abec4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 55 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-209a9a68-7cc3-4cad-8410-da4a5b9abec4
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
Location: /v1/credits/purchases/pur_78ca8185-f281-40c4-8a7b-062602515eed
Content-Length: 144

{"id":"pur_78ca8185-f281-40c4-8a7b-062602515eed","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-15T21:50:30.949356021Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ae626905-c483-46b4-89ec-e698eead9a70

--- request headers ---
Accept: application/json
Idempotency-Key: qa-421afea33b214a18a049cd3b3465d9b6
X-Correlation-Id: qa-ae626905-c483-46b4-89ec-e698eead9a70
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 55 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae626905-c483-46b4-89ec-e698eead9a70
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
Location: /v1/credits/purchases/pur_591b18a4-78ae-4824-a14d-c9fbc96caf1f
Content-Length: 144

{"id":"pur_591b18a4-78ae-4824-a14d-c9fbc96caf1f","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-15T21:50:30.951280095Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-625ae666-69e5-4a77-995b-b4508d42b281

--- request headers ---
Accept: application/json
Idempotency-Key: qa-907f5c3e20eb482c8ad6e52a15a9daa6
X-Correlation-Id: qa-625ae666-69e5-4a77-995b-b4508d42b281
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 46 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-625ae666-69e5-4a77-995b-b4508d42b281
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
Location: /v1/credits/purchases/pur_2db5b4a7-484b-4c03-aded-dfadd391d308
Content-Length: 144

{"id":"pur_2db5b4a7-484b-4c03-aded-dfadd391d308","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-15T21:50:30.953060907Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-91b8ff94-b85a-4261-934c-aa5173924b7c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2434f8cb3c6a4411915aa6533d00dd0e
X-Correlation-Id: qa-91b8ff94-b85a-4261-934c-aa5173924b7c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 54 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-91b8ff94-b85a-4261-934c-aa5173924b7c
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
Location: /v1/credits/purchases/pur_752a108e-b4c1-4fa8-bac8-ba75bc501fb1
Content-Length: 144

{"id":"pur_752a108e-b4c1-4fa8-bac8-ba75bc501fb1","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-15T21:50:30.952947652Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2aee438f-fd56-4639-a727-db9773af75a1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-27e98449ef3e4aabbd8c0a75b6e13445
X-Correlation-Id: qa-2aee438f-fd56-4639-a727-db9773af75a1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 56 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-2aee438f-fd56-4639-a727-db9773af75a1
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
Location: /v1/credits/purchases/pur_336af503-21d3-49ce-97b2-a8f978fa9581
Content-Length: 144

{"id":"pur_336af503-21d3-49ce-97b2-a8f978fa9581","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-15T21:50:30.951906690Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1ac45cab-633c-4a3d-b1a8-e6a8a6ea7707

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b0d81ac68964414296bf6d624df603d4
X-Correlation-Id: qa-1ac45cab-633c-4a3d-b1a8-e6a8a6ea7707
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 50 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ac45cab-633c-4a3d-b1a8-e6a8a6ea7707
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
Location: /v1/credits/purchases/pur_87e1abd1-13c8-491e-8329-a777ac9a5fa6
Content-Length: 145

{"id":"pur_87e1abd1-13c8-491e-8329-a777ac9a5fa6","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-15T21:50:30.956137420Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a00d64a5-32dc-4670-ba7c-d641144809d9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6cb803222e234b0b8ea4c679ecab84c6
X-Correlation-Id: qa-a00d64a5-32dc-4670-ba7c-d641144809d9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 62 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-a00d64a5-32dc-4670-ba7c-d641144809d9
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
Location: /v1/credits/purchases/pur_90e3b33d-3db4-4cb2-827f-65b136c596e7
Content-Length: 144

{"id":"pur_90e3b33d-3db4-4cb2-827f-65b136c596e7","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-15T21:50:30.953591874Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0a4f00da-c3fb-467a-8265-063936b1801b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-320e856f8d7a4e43b8938f8dbefd6356
X-Correlation-Id: qa-0a4f00da-c3fb-467a-8265-063936b1801b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 61 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a4f00da-c3fb-467a-8265-063936b1801b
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
Location: /v1/credits/purchases/pur_ccbc5d53-42f9-4546-9542-17534ca9916b
Content-Length: 144

{"id":"pur_ccbc5d53-42f9-4546-9542-17534ca9916b","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-15T21:50:30.954711921Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-539cba58-a084-4226-a560-df9709035d0c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4afe2bdca3984140b6896bf9c511cad5
X-Correlation-Id: qa-539cba58-a084-4226-a560-df9709035d0c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 51 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-539cba58-a084-4226-a560-df9709035d0c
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
Location: /v1/credits/purchases/pur_3177a81b-7131-4b3a-a312-1b46e73c3438
Content-Length: 144

{"id":"pur_3177a81b-7131-4b3a-a312-1b46e73c3438","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-15T21:50:30.955655408Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2d0d5f97-1a19-4e50-b68e-8e46bd9cfc19

--- request headers ---
Accept: application/json
Idempotency-Key: qa-535ca6d3e2374c1a862d6a12d6949771
X-Correlation-Id: qa-2d0d5f97-1a19-4e50-b68e-8e46bd9cfc19
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 60 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d0d5f97-1a19-4e50-b68e-8e46bd9cfc19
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
Location: /v1/credits/purchases/pur_a5f15736-d4ef-49d5-838b-e8d8be887852
Content-Length: 144

{"id":"pur_a5f15736-d4ef-49d5-838b-e8d8be887852","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-15T21:50:30.948500666Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-f3231663-1bcc-4720-8ff3-e9febe6fe57f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3231663-1bcc-4720-8ff3-e9febe6fe57f
Content-Type: application/json

--- request body ---
{"handle":"qa-457e721d081e","password":"****"}

--- response: 200 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3231663-1bcc-4720-8ff3-e9febe6fe57f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cce55a9a-5777-4518-91c5-16f57c601131"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-a29f3bde-9b20-4d76-b133-9ae3b3fb1faa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a29f3bde-9b20-4d76-b133-9ae3b3fb1faa
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-a29f3bde-9b20-4d76-b133-9ae3b3fb1faa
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
Content-Length: 764

{"items":[{"id":"led_7aa9840c-ed85-45e3-96d1-5802918aaafc","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-15T21:50:30.507258564Z"},{"id":"led_2491b0af-192b-4f63-8521-1f062837d538","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_a5f15736-d4ef-49d5-838b-e8d8be887852","createdAt":"2026-12-15T21:50:30.948500666Z"},{"id":"led_bc89b14b-87e0-41ab-8a03-bd2350a61ad6","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_78ca8185-f281-40c4-8a7b-062602515eed","createdAt":"2026-12-15T21:50:30.949356021Z"},{"id":"led_766dafd8-8fab-4497-a281-6c6a01fa6afa","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_591b18a4-78ae-4824-a14d-c9fbc96caf1f","createdAt":"2026-12-15T21:50:30.951280095Z"},{"id":"led_4b9ed6f8-f3bf-4a43-b899-98fbdf0cc075","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_336af503-21d3-49ce-97b2-a8f978fa9581","createdAt":"2026-12-15T21:50:30.951906690Z"},{"id":"led_88c36913-4d30-407d-81c8-784bd1000098","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_752a108e-b4c1-4fa8-bac8-ba75bc501fb1","createdAt":"2026-12-15T21:50:30.952947652Z"},{"id":"led_7b6c2cc2-8325-4a55-bdd1-5c2c262ce002","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_2db5b4a7-484b-4c03-aded-dfadd391d308","createdAt":"2026-12-15T21:50:30.953060907Z"},{"id":"led_1c228312-e605-4314-a3fc-abd3505e51cc","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_90e3b33d-3db4-4cb2-827f-65b136c596e7","createdAt":"2026-12-15T21:50:30.953591874Z"},{"id":"led_98e0e118-6119-4128-ac78-5e83f3d95f94","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_ccbc5d53-42f9-4546-9542-17534ca9916b","createdAt":"2026-12-15T21:50:30.954711921Z"},{"id":"led_03bfffd5-a2bf-404e-b027-b272442e3e87","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_3177a81b-7131-4b3a-a312-1b46e73c3438","createdAt":"2026-12-15T21:50:30.955655408Z"},{"id":"led_f9184a7d-07ac-4d7b-a092-f293faccfdc2","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_87e1abd1-13c8-491e-8329-a777ac9a5fa6","createdAt":"2026-12-15T21:50:30.956137420Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-20ed5d79-ecd4-4791-b055-183c98fa8db5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20ed5d79-ecd4-4791-b055-183c98fa8db5
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-20ed5d79-ecd4-4791-b055-183c98fa8db5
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
correlation: qa-45825ab5-d8db-45b6-8eb0-14671fe204ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45825ab5-d8db-45b6-8eb0-14671fe204ce
Content-Type: application/json

--- request body ---
{"handle":"qa-457e721d081e","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-45825ab5-d8db-45b6-8eb0-14671fe204ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-45825ab5-d8db-45b6-8eb0-14671fe204ce"}
```
