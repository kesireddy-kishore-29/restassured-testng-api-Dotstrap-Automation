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
| 1 | `POST /v1/accounts` | 201 | 336 | `qa-d61e594a-f628-4507-af8d-2e3ea201afa8` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-a235f673-9f84-4ffa-a373-996c7c803568` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-4d93427c-ae51-471f-9ea6-f847984f750d` |
| 4 | `POST /v1/auth/token` | 200 | 20 | `qa-9337f4d9-f6eb-4273-bc19-91f0928356ca` |
| 5 | `GET /v1/accounts/me` | 200 | 22 | `qa-20726059-193c-46b0-b46c-5b06f94deaee` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 23 | `qa-9ae24070-ca4a-4b43-abf9-bc5ffa1cb754` |
| 7 | `POST /v1/auth/token` | 200 | 13 | `qa-382f91c1-fd7d-472e-910d-8f4ff844db20` |
| 8 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-7894856c-cb8f-4252-a770-68b5e3cf5e42` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-31c75246-5411-4cfc-971a-6fd79376f498` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-ea1ee833-17d8-4106-94aa-827b4e396a43` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-bc5d2728-b53b-4061-a815-205bd429fba5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d61e594a-f628-4507-af8d-2e3ea201afa8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d61e594a-f628-4507-af8d-2e3ea201afa8
Content-Type: application/json

--- request body ---
{"handle":"qa-717a7d6c1441","displayName":"QA 717a7d6c1441","password":"****","region":"eu"}

--- response: 201 in 336 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-d61e594a-f628-4507-af8d-2e3ea201afa8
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
Location: /v1/accounts/qa-717a7d6c1441
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fe2189d9-5332-487c-a330-f0ac3c0e1cd0","handle":"qa-717a7d6c1441","displayName":"QA 717a7d6c1441","region":"eu","role":"user","createdAt":"2026-12-04T03:19:51.898937392Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a235f673-9f84-4ffa-a373-996c7c803568

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a235f673-9f84-4ffa-a373-996c7c803568
Content-Type: application/json

--- request body ---
{"handle":"qa-2000580ade17","displayName":"QA 2000580ade17","password":"****","region":"us"}

--- response: 201 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a235f673-9f84-4ffa-a373-996c7c803568
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-2000580ade17
X-Served-Region: us
Content-Length: 181

{"id":"acc_d429747f-a271-4f80-ae12-3787cbe19598","handle":"qa-2000580ade17","displayName":"QA 2000580ade17","region":"us","role":"user","createdAt":"2026-12-04T03:19:52.154076189Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4d93427c-ae51-471f-9ea6-f847984f750d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d93427c-ae51-471f-9ea6-f847984f750d
Content-Type: application/json

--- request body ---
{"handle":"qa-717a7d6c1441","password":"****"}

--- response: 200 in 46 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d93427c-ae51-471f-9ea6-f847984f750d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe2189d9-5332-487c-a330-f0ac3c0e1cd0"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-9337f4d9-f6eb-4273-bc19-91f0928356ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9337f4d9-f6eb-4273-bc19-91f0928356ca
Content-Type: application/json

--- request body ---
{"handle":"qa-717a7d6c1441","password":"****"}

--- response: 200 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-9337f4d9-f6eb-4273-bc19-91f0928356ca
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe2189d9-5332-487c-a330-f0ac3c0e1cd0"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-20726059-193c-46b0-b46c-5b06f94deaee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20726059-193c-46b0-b46c-5b06f94deaee
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-20726059-193c-46b0-b46c-5b06f94deaee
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

{"id":"acc_fe2189d9-5332-487c-a330-f0ac3c0e1cd0","handle":"qa-717a7d6c1441","displayName":"QA 717a7d6c1441","region":"eu","role":"user","createdAt":"2026-12-04T03:19:51.898937392Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-2000580ade17
correlation: qa-9ae24070-ca4a-4b43-abf9-bc5ffa1cb754

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ae24070-ca4a-4b43-abf9-bc5ffa1cb754
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ae24070-ca4a-4b43-abf9-bc5ffa1cb754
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

{"handle":"qa-2000580ade17","displayName":"QA 2000580ade17","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-382f91c1-fd7d-472e-910d-8f4ff844db20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-382f91c1-fd7d-472e-910d-8f4ff844db20
Content-Type: application/json

--- request body ---
{"handle":"qa-2000580ade17","password":"****"}

--- response: 200 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-382f91c1-fd7d-472e-910d-8f4ff844db20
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d429747f-a271-4f80-ae12-3787cbe19598"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7894856c-cb8f-4252-a770-68b5e3cf5e42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7894856c-cb8f-4252-a770-68b5e3cf5e42
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7894856c-cb8f-4252-a770-68b5e3cf5e42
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
correlation: qa-31c75246-5411-4cfc-971a-6fd79376f498

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31c75246-5411-4cfc-971a-6fd79376f498
Content-Type: application/json

--- request body ---
{"handle":"qa-2000580ade17","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-31c75246-5411-4cfc-971a-6fd79376f498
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-31c75246-5411-4cfc-971a-6fd79376f498"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ea1ee833-17d8-4106-94aa-827b4e396a43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea1ee833-17d8-4106-94aa-827b4e396a43
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ea1ee833-17d8-4106-94aa-827b4e396a43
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
correlation: qa-bc5d2728-b53b-4061-a815-205bd429fba5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc5d2728-b53b-4061-a815-205bd429fba5
Content-Type: application/json

--- request body ---
{"handle":"qa-717a7d6c1441","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc5d2728-b53b-4061-a815-205bd429fba5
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bc5d2728-b53b-4061-a815-205bd429fba5"}
```
