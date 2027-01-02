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
| 1 | `POST /v1/accounts` | 201 | 557 | `qa-a5064492-f57c-4abb-a42b-f2527099ca99` |
| 5 | `POST /v1/auth/token` | 200 | 64 | `qa-c10e33c4-93b2-43dd-b181-4c929f589805` |
| 11 | `POST /v1/auth/token` | 200 | 48 | `qa-19b88cd0-04b3-4c7b-b3b1-872e12b3e0d5` |
| 4 | `POST /v1/auth/token` | 200 | 85 | `qa-330cbcc1-a3d5-436f-9934-c034ab787e2a` |
| 7 | `POST /v1/auth/token` | 200 | 80 | `qa-8d74bbb7-e687-469c-a002-ed0f1cfe2149` |
| 9 | `POST /v1/auth/token` | 200 | 72 | `qa-dfa918ec-5f79-4d63-ac45-25723cfa6c3c` |
| 3 | `POST /v1/auth/token` | 200 | 97 | `qa-294dfbae-d21e-45fe-b506-2e66eb2e5d2e` |
| 10 | `POST /v1/auth/token` | 200 | 77 | `qa-e88aedd2-0f85-45f0-8e83-a1584ebd5d58` |
| 6 | `POST /v1/auth/token` | 200 | 90 | `qa-d5844f32-fea3-4267-b43c-faf9b6d0a06e` |
| 2 | `POST /v1/auth/token` | 200 | 111 | `qa-52b83c85-ca4b-43ae-ab26-4c8d82cdcbcf` |
| 8 | `POST /v1/auth/token` | 200 | 94 | `qa-7dd1480f-a654-4914-9e6d-a03ba60cf3c9` |
| 18 | `POST /v1/credits/purchases` | 201 | 47 | `qa-7e703539-c7ad-44e1-a0c4-a59cca1af4a7` |
| 16 | `POST /v1/credits/purchases` | 201 | 53 | `qa-acf0939c-83c7-4111-bfd7-804f93be81b4` |
| 13 | `POST /v1/credits/purchases` | 201 | 56 | `qa-f9a18f45-76d9-4a04-9c4b-c3a4228a6efc` |
| 19 | `POST /v1/credits/purchases` | 201 | 58 | `qa-06e6610e-4d65-4e76-958c-ff9a3bb95366` |
| 21 | `POST /v1/credits/purchases` | 201 | 52 | `qa-1893eb44-97eb-4f7e-a138-e40257f4b0ce` |
| 14 | `POST /v1/credits/purchases` | 201 | 68 | `qa-9659c9ca-a7fe-40bd-bfce-5de19496e434` |
| 20 | `POST /v1/credits/purchases` | 201 | 65 | `qa-82bae35d-2317-4f72-b51d-8695edb4d691` |
| 15 | `POST /v1/credits/purchases` | 201 | 79 | `qa-f6ab27e5-fc85-4ee2-afdc-da5b0e0f80d7` |
| 17 | `POST /v1/credits/purchases` | 201 | 78 | `qa-4bd03371-4ac7-4103-979c-3d59e25aebb0` |
| 12 | `POST /v1/credits/purchases` | 201 | 103 | `qa-1b9a3768-a635-45a0-8241-b0dd9e46a258` |
| 22 | `POST /v1/auth/token` | 200 | 23 | `qa-36a3f51a-434e-447b-b9ba-00b85b893345` |
| 23 | `GET /v1/credits/ledger` | 200 | 43 | `qa-80940935-9829-4045-ae07-e7a9772b6e67` |
| 24 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-f3825aa3-78fd-4e06-aa7d-8dcf64690baf` |
| 25 | `POST /v1/auth/token` | 401 | 14 | `qa-ea55851d-4ec1-497b-9b85-cb78f849d8aa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a5064492-f57c-4abb-a42b-f2527099ca99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5064492-f57c-4abb-a42b-f2527099ca99
Content-Type: application/json

--- request body ---
{"handle":"qa-aa9dd4414639","displayName":"QA aa9dd4414639","password":"****","region":"us"}

--- response: 201 in 557 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5064492-f57c-4abb-a42b-f2527099ca99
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
Location: /v1/accounts/qa-aa9dd4414639
X-Served-Region: us
Content-Length: 181

{"id":"acc_b60c9a3d-ad75-4ce6-8c08-9a3361d873d7","handle":"qa-aa9dd4414639","displayName":"QA aa9dd4414639","region":"us","role":"user","createdAt":"2026-12-29T09:44:18.714801725Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-c10e33c4-93b2-43dd-b181-4c929f589805

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c10e33c4-93b2-43dd-b181-4c929f589805
Content-Type: application/json

--- request body ---
{"handle":"qa-aa9dd4414639","password":"****"}

--- response: 200 in 64 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c10e33c4-93b2-43dd-b181-4c929f589805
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b60c9a3d-ad75-4ce6-8c08-9a3361d873d7"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-19b88cd0-04b3-4c7b-b3b1-872e12b3e0d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19b88cd0-04b3-4c7b-b3b1-872e12b3e0d5
Content-Type: application/json

--- request body ---
{"handle":"qa-aa9dd4414639","password":"****"}

--- response: 200 in 48 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-19b88cd0-04b3-4c7b-b3b1-872e12b3e0d5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b60c9a3d-ad75-4ce6-8c08-9a3361d873d7"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-330cbcc1-a3d5-436f-9934-c034ab787e2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-330cbcc1-a3d5-436f-9934-c034ab787e2a
Content-Type: application/json

--- request body ---
{"handle":"qa-aa9dd4414639","password":"****"}

--- response: 200 in 85 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-330cbcc1-a3d5-436f-9934-c034ab787e2a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b60c9a3d-ad75-4ce6-8c08-9a3361d873d7"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-8d74bbb7-e687-469c-a002-ed0f1cfe2149

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d74bbb7-e687-469c-a002-ed0f1cfe2149
Content-Type: application/json

--- request body ---
{"handle":"qa-aa9dd4414639","password":"****"}

--- response: 200 in 80 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d74bbb7-e687-469c-a002-ed0f1cfe2149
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b60c9a3d-ad75-4ce6-8c08-9a3361d873d7"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-dfa918ec-5f79-4d63-ac45-25723cfa6c3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfa918ec-5f79-4d63-ac45-25723cfa6c3c
Content-Type: application/json

--- request body ---
{"handle":"qa-aa9dd4414639","password":"****"}

--- response: 200 in 72 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-dfa918ec-5f79-4d63-ac45-25723cfa6c3c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b60c9a3d-ad75-4ce6-8c08-9a3361d873d7"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-294dfbae-d21e-45fe-b506-2e66eb2e5d2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-294dfbae-d21e-45fe-b506-2e66eb2e5d2e
Content-Type: application/json

--- request body ---
{"handle":"qa-aa9dd4414639","password":"****"}

--- response: 200 in 97 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-294dfbae-d21e-45fe-b506-2e66eb2e5d2e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b60c9a3d-ad75-4ce6-8c08-9a3361d873d7"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-e88aedd2-0f85-45f0-8e83-a1584ebd5d58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e88aedd2-0f85-45f0-8e83-a1584ebd5d58
Content-Type: application/json

--- request body ---
{"handle":"qa-aa9dd4414639","password":"****"}

--- response: 200 in 77 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e88aedd2-0f85-45f0-8e83-a1584ebd5d58
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b60c9a3d-ad75-4ce6-8c08-9a3361d873d7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d5844f32-fea3-4267-b43c-faf9b6d0a06e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5844f32-fea3-4267-b43c-faf9b6d0a06e
Content-Type: application/json

--- request body ---
{"handle":"qa-aa9dd4414639","password":"****"}

--- response: 200 in 90 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5844f32-fea3-4267-b43c-faf9b6d0a06e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b60c9a3d-ad75-4ce6-8c08-9a3361d873d7"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-52b83c85-ca4b-43ae-ab26-4c8d82cdcbcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52b83c85-ca4b-43ae-ab26-4c8d82cdcbcf
Content-Type: application/json

--- request body ---
{"handle":"qa-aa9dd4414639","password":"****"}

--- response: 200 in 111 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-52b83c85-ca4b-43ae-ab26-4c8d82cdcbcf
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b60c9a3d-ad75-4ce6-8c08-9a3361d873d7"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-7dd1480f-a654-4914-9e6d-a03ba60cf3c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7dd1480f-a654-4914-9e6d-a03ba60cf3c9
Content-Type: application/json

--- request body ---
{"handle":"qa-aa9dd4414639","password":"****"}

--- response: 200 in 94 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7dd1480f-a654-4914-9e6d-a03ba60cf3c9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b60c9a3d-ad75-4ce6-8c08-9a3361d873d7"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7e703539-c7ad-44e1-a0c4-a59cca1af4a7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6d4fa6c1786d4935a7a4dad5f861ba4b
X-Correlation-Id: qa-7e703539-c7ad-44e1-a0c4-a59cca1af4a7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 47 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e703539-c7ad-44e1-a0c4-a59cca1af4a7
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
Location: /v1/credits/purchases/pur_a2b43d8e-78e9-4e53-b460-98e0acfa70b5
Content-Length: 144

{"id":"pur_a2b43d8e-78e9-4e53-b460-98e0acfa70b5","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-29T09:44:19.295614170Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-acf0939c-83c7-4111-bfd7-804f93be81b4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-73a694ccd8d64d24a216093733b95fa3
X-Correlation-Id: qa-acf0939c-83c7-4111-bfd7-804f93be81b4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 53 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-acf0939c-83c7-4111-bfd7-804f93be81b4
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
Location: /v1/credits/purchases/pur_e0d5b976-e040-458d-aa9d-620dde06cdbd
Content-Length: 144

{"id":"pur_e0d5b976-e040-458d-aa9d-620dde06cdbd","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-29T09:44:19.297819590Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f9a18f45-76d9-4a04-9c4b-c3a4228a6efc

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e4b97a5229f14ab48c83e3c117de25cf
X-Correlation-Id: qa-f9a18f45-76d9-4a04-9c4b-c3a4228a6efc
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 56 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9a18f45-76d9-4a04-9c4b-c3a4228a6efc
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
Location: /v1/credits/purchases/pur_86546e62-12e8-41b1-9ce5-e100560561c3
Content-Length: 144

{"id":"pur_86546e62-12e8-41b1-9ce5-e100560561c3","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-29T09:44:19.298706480Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-06e6610e-4d65-4e76-958c-ff9a3bb95366

--- request headers ---
Accept: application/json
Idempotency-Key: qa-33459d20f84c463fb1cdda1f282299ec
X-Correlation-Id: qa-06e6610e-4d65-4e76-958c-ff9a3bb95366
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 58 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-06e6610e-4d65-4e76-958c-ff9a3bb95366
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
Location: /v1/credits/purchases/pur_f9c6e7a0-1842-4c95-ac4d-62f5d6340344
Content-Length: 144

{"id":"pur_f9c6e7a0-1842-4c95-ac4d-62f5d6340344","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-29T09:44:19.293791290Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1893eb44-97eb-4f7e-a138-e40257f4b0ce

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c2145a9d76df4b3c9b4ae141634c57be
X-Correlation-Id: qa-1893eb44-97eb-4f7e-a138-e40257f4b0ce
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 52 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1893eb44-97eb-4f7e-a138-e40257f4b0ce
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
Location: /v1/credits/purchases/pur_25f5ccc0-ac15-4aa0-b53c-8377ff42d1a2
Content-Length: 144

{"id":"pur_25f5ccc0-ac15-4aa0-b53c-8377ff42d1a2","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-29T09:44:19.310014996Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9659c9ca-a7fe-40bd-bfce-5de19496e434

--- request headers ---
Accept: application/json
Idempotency-Key: qa-28397703078a4ff6b8a6d940ce60b9ae
X-Correlation-Id: qa-9659c9ca-a7fe-40bd-bfce-5de19496e434
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 68 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9659c9ca-a7fe-40bd-bfce-5de19496e434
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
Location: /v1/credits/purchases/pur_8f055c81-ed49-430c-ab8a-7a00946ef243
Content-Length: 144

{"id":"pur_8f055c81-ed49-430c-ab8a-7a00946ef243","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-29T09:44:19.293670790Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-82bae35d-2317-4f72-b51d-8695edb4d691

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3d054a72cd554bffae4e3c206ed625fc
X-Correlation-Id: qa-82bae35d-2317-4f72-b51d-8695edb4d691
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 65 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-82bae35d-2317-4f72-b51d-8695edb4d691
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
Location: /v1/credits/purchases/pur_e777c308-4c94-4e42-9f0a-1d892943b2c0
Content-Length: 144

{"id":"pur_e777c308-4c94-4e42-9f0a-1d892943b2c0","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-29T09:44:19.317566216Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f6ab27e5-fc85-4ee2-afdc-da5b0e0f80d7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3e2f970041964a149323d01dd373c14c
X-Correlation-Id: qa-f6ab27e5-fc85-4ee2-afdc-da5b0e0f80d7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 79 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6ab27e5-fc85-4ee2-afdc-da5b0e0f80d7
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
Location: /v1/credits/purchases/pur_6a3f1dfe-0caa-4b19-8282-1999486cfb84
Content-Length: 144

{"id":"pur_6a3f1dfe-0caa-4b19-8282-1999486cfb84","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-29T09:44:19.299583469Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4bd03371-4ac7-4103-979c-3d59e25aebb0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-26df337c124740058e17a79fe5e3480b
X-Correlation-Id: qa-4bd03371-4ac7-4103-979c-3d59e25aebb0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 78 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bd03371-4ac7-4103-979c-3d59e25aebb0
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
Location: /v1/credits/purchases/pur_75ca9154-6099-45a7-a46e-ff1b60c9cb6f
Content-Length: 145

{"id":"pur_75ca9154-6099-45a7-a46e-ff1b60c9cb6f","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-29T09:44:19.323477279Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1b9a3768-a635-45a0-8241-b0dd9e46a258

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f69fc4077ae34651948e5c0f09866479
X-Correlation-Id: qa-1b9a3768-a635-45a0-8241-b0dd9e46a258
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 103 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b9a3768-a635-45a0-8241-b0dd9e46a258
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
Location: /v1/credits/purchases/pur_0c1e012f-2d00-4af2-b2df-91647f21d23c
Content-Length: 144

{"id":"pur_0c1e012f-2d00-4af2-b2df-91647f21d23c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-29T09:44:19.292668934Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-36a3f51a-434e-447b-b9ba-00b85b893345

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36a3f51a-434e-447b-b9ba-00b85b893345
Content-Type: application/json

--- request body ---
{"handle":"qa-aa9dd4414639","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-36a3f51a-434e-447b-b9ba-00b85b893345
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b60c9a3d-ad75-4ce6-8c08-9a3361d873d7"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-80940935-9829-4045-ae07-e7a9772b6e67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80940935-9829-4045-ae07-e7a9772b6e67
Content-Type: application/json

--- response: 200 in 43 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-80940935-9829-4045-ae07-e7a9772b6e67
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
Content-Length: 763

{"items":[{"id":"led_aa4b2f86-4a7c-4768-b9b9-e8ff91d6c748","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-29T09:44:18.714817117Z"},{"id":"led_605b18f6-b724-4c1c-ad65-ed2bf5f75a58","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_0c1e012f-2d00-4af2-b2df-91647f21d23c","createdAt":"2026-12-29T09:44:19.292668934Z"},{"id":"led_24c79c7f-d83e-4d42-b4fe-05eca0bac874","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_8f055c81-ed49-430c-ab8a-7a00946ef243","createdAt":"2026-12-29T09:44:19.293670790Z"},{"id":"led_2aa448bb-7e98-4d01-bae8-83875bc15fc6","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_f9c6e7a0-1842-4c95-ac4d-62f5d6340344","createdAt":"2026-12-29T09:44:19.293791290Z"},{"id":"led_95a7d3ea-094b-4a9f-bf11-e438f4715592","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_a2b43d8e-78e9-4e53-b460-98e0acfa70b5","createdAt":"2026-12-29T09:44:19.295614170Z"},{"id":"led_63dc418f-aaa6-4286-b6ea-a2588d253f0f","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_e0d5b976-e040-458d-aa9d-620dde06cdbd","createdAt":"2026-12-29T09:44:19.297819590Z"},{"id":"led_38a694b4-018c-42a9-8101-aa2e0a300a56","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_86546e62-12e8-41b1-9ce5-e100560561c3","createdAt":"2026-12-29T09:44:19.298706480Z"},{"id":"led_1680417d-9d78-4e32-a765-06ed90f742d5","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_6a3f1dfe-0caa-4b19-8282-1999486cfb84","createdAt":"2026-12-29T09:44:19.299583469Z"},{"id":"led_a50f07e9-edf9-431c-b022-9c644e180350","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_25f5ccc0-ac15-4aa0-b53c-8377ff42d1a2","createdAt":"2026-12-29T09:44:19.310014996Z"},{"id":"led_07ffa8c6-5e91-4f1e-a166-16e52e105df6","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_e777c308-4c94-4e42-9f0a-1d892943b2c0","createdAt":"2026-12-29T09:44:19.317566216Z"},{"id":"led_d6bf5910-ba55-4a44-bf2c-e9a1de681b74","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_75ca9154-6099-45a7-a46e-ff1b60c9cb6f","createdAt":"2026-12-29T09:44:19.323477279Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f3825aa3-78fd-4e06-aa7d-8dcf64690baf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3825aa3-78fd-4e06-aa7d-8dcf64690baf
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f3825aa3-78fd-4e06-aa7d-8dcf64690baf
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
correlation: qa-ea55851d-4ec1-497b-9b85-cb78f849d8aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea55851d-4ec1-497b-9b85-cb78f849d8aa
Content-Type: application/json

--- request body ---
{"handle":"qa-aa9dd4414639","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ea55851d-4ec1-497b-9b85-cb78f849d8aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ea55851d-4ec1-497b-9b85-cb78f849d8aa"}
```
