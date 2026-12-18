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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-43622449-5cd8-4185-a9df-b75b5fe28b04` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-1ea7adb3-5817-425c-834a-eda49dd78c36` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-12662fdb-47a2-4013-b49c-145431bdd5b8` |
| 4 | `POST /v1/auth/token` | 200 | 16 | `qa-17ca18ae-4abc-4d4d-b6db-89058aafdbf9` |
| 5 | `GET /v1/accounts/me` | 200 | 6 | `qa-d44aaf0d-e318-4aa2-b57a-854be967f06f` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 12 | `qa-474bb0e8-58c3-4eee-8a4e-fe33701d1933` |
| 7 | `POST /v1/auth/token` | 200 | 14 | `qa-443d4be0-fa4c-4095-8525-a5e682a91a36` |
| 8 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-14fd2f8a-777f-4bc9-b8ad-d450a1b64570` |
| 9 | `POST /v1/auth/token` | 401 | 12 | `qa-14db82a0-ae66-45c5-80d9-d7dcd480d37b` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-0c1032d9-b2f4-49c5-a546-4e8c4a80cdd0` |
| 11 | `POST /v1/auth/token` | 401 | 11 | `qa-798055c5-6297-4998-a107-b6354bb2528f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-43622449-5cd8-4185-a9df-b75b5fe28b04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43622449-5cd8-4185-a9df-b75b5fe28b04
Content-Type: application/json

--- request body ---
{"handle":"qa-029b740a3133","displayName":"QA 029b740a3133","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-43622449-5cd8-4185-a9df-b75b5fe28b04
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-029b740a3133
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fc27d91e-171f-4bda-89ae-cc0c0ab8fef9","handle":"qa-029b740a3133","displayName":"QA 029b740a3133","region":"eu","role":"user","createdAt":"2026-12-18T08:27:54.891193305Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1ea7adb3-5817-425c-834a-eda49dd78c36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ea7adb3-5817-425c-834a-eda49dd78c36
Content-Type: application/json

--- request body ---
{"handle":"qa-43f08e483eaa","displayName":"QA 43f08e483eaa","password":"****","region":"us"}

--- response: 201 in 19 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ea7adb3-5817-425c-834a-eda49dd78c36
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
Location: /v1/accounts/qa-43f08e483eaa
X-Served-Region: us
Content-Length: 181

{"id":"acc_7fcd9fa4-0408-4d42-b335-a1168bb1b540","handle":"qa-43f08e483eaa","displayName":"QA 43f08e483eaa","region":"us","role":"user","createdAt":"2026-12-18T08:27:54.916856744Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-12662fdb-47a2-4013-b49c-145431bdd5b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12662fdb-47a2-4013-b49c-145431bdd5b8
Content-Type: application/json

--- request body ---
{"handle":"qa-029b740a3133","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-12662fdb-47a2-4013-b49c-145431bdd5b8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fc27d91e-171f-4bda-89ae-cc0c0ab8fef9"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-17ca18ae-4abc-4d4d-b6db-89058aafdbf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17ca18ae-4abc-4d4d-b6db-89058aafdbf9
Content-Type: application/json

--- request body ---
{"handle":"qa-029b740a3133","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-17ca18ae-4abc-4d4d-b6db-89058aafdbf9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fc27d91e-171f-4bda-89ae-cc0c0ab8fef9"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-d44aaf0d-e318-4aa2-b57a-854be967f06f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d44aaf0d-e318-4aa2-b57a-854be967f06f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-d44aaf0d-e318-4aa2-b57a-854be967f06f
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

{"id":"acc_fc27d91e-171f-4bda-89ae-cc0c0ab8fef9","handle":"qa-029b740a3133","displayName":"QA 029b740a3133","region":"eu","role":"user","createdAt":"2026-12-18T08:27:54.891193305Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-43f08e483eaa
correlation: qa-474bb0e8-58c3-4eee-8a4e-fe33701d1933

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-474bb0e8-58c3-4eee-8a4e-fe33701d1933
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 18 Dec 2026 08:27:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-474bb0e8-58c3-4eee-8a4e-fe33701d1933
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

{"handle":"qa-43f08e483eaa","displayName":"QA 43f08e483eaa","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-443d4be0-fa4c-4095-8525-a5e682a91a36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-443d4be0-fa4c-4095-8525-a5e682a91a36
Content-Type: application/json

--- request body ---
{"handle":"qa-43f08e483eaa","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 18 Dec 2026 08:27:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-443d4be0-fa4c-4095-8525-a5e682a91a36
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7fcd9fa4-0408-4d42-b335-a1168bb1b540"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-14fd2f8a-777f-4bc9-b8ad-d450a1b64570

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14fd2f8a-777f-4bc9-b8ad-d450a1b64570
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 18 Dec 2026 08:27:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-14fd2f8a-777f-4bc9-b8ad-d450a1b64570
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
correlation: qa-14db82a0-ae66-45c5-80d9-d7dcd480d37b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14db82a0-ae66-45c5-80d9-d7dcd480d37b
Content-Type: application/json

--- request body ---
{"handle":"qa-43f08e483eaa","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 18 Dec 2026 08:27:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14db82a0-ae66-45c5-80d9-d7dcd480d37b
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-14db82a0-ae66-45c5-80d9-d7dcd480d37b"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0c1032d9-b2f4-49c5-a546-4e8c4a80cdd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c1032d9-b2f4-49c5-a546-4e8c4a80cdd0
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 18 Dec 2026 08:27:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0c1032d9-b2f4-49c5-a546-4e8c4a80cdd0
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
correlation: qa-798055c5-6297-4998-a107-b6354bb2528f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-798055c5-6297-4998-a107-b6354bb2528f
Content-Type: application/json

--- request body ---
{"handle":"qa-029b740a3133","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 18 Dec 2026 08:27:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-798055c5-6297-4998-a107-b6354bb2528f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-798055c5-6297-4998-a107-b6354bb2528f"}
```
