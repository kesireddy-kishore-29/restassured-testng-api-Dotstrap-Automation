# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-6f2f66cf-a833-4d84-ba7f-24e253e3abca` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-ed4ea3ba-0345-438b-a0f3-1f976aceca3f` |
| 3 | `POST /v1/accounts` | 201 | 47 | `qa-82956a26-e58c-4c51-9d19-34d2564e9801` |
| 4 | `POST /v1/auth/token` | 200 | 35 | `qa-dee5c9ae-937e-4b20-bac8-f567d7726395` |
| 5 | `POST /v1/conversations` | 201 | 16 | `qa-a0ce3903-c7ed-4250-91ac-43737e225ade` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-0033c291-4f48-4732-af94-4cb10049fc16` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 23 | `qa-ddd66c8f-e10f-45fd-ad43-8e448ea2cd29` |
| 8 | `DELETE /v1/accounts/me` | 204 | 41 | `qa-00a414f6-0d9f-45cf-ab4f-cdf6212ebb4e` |
| 9 | `POST /v1/auth/token` | 401 | 8 | `qa-7873bf6f-5ecd-4b08-b632-18fbf59fb676` |
| 10 | `POST /v1/auth/token` | 200 | 54 | `qa-a5b1ddd4-03be-42bd-b167-756250025b18` |
| 11 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-48529531-11dc-49fd-99ce-5217baca6148` |
| 12 | `POST /v1/auth/token` | 401 | 24 | `qa-17958309-6647-419b-a0fc-15860fdbd746` |
| 13 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-013997d7-f155-4a2e-957e-30c37db8f64a` |
| 14 | `POST /v1/auth/token` | 401 | 60 | `qa-bd1f78a1-c527-4b94-aa4b-a3c37c1c4bc6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6f2f66cf-a833-4d84-ba7f-24e253e3abca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f2f66cf-a833-4d84-ba7f-24e253e3abca
Content-Type: application/json

--- request body ---
{"handle":"qa-269111242af5","displayName":"QA 269111242af5","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f2f66cf-a833-4d84-ba7f-24e253e3abca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Location: /v1/accounts/qa-269111242af5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_48704831-810a-4de7-9fd7-bfb905db1a08","handle":"qa-269111242af5","displayName":"QA 269111242af5","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.571314664Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ed4ea3ba-0345-438b-a0f3-1f976aceca3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed4ea3ba-0345-438b-a0f3-1f976aceca3f
Content-Type: application/json

--- request body ---
{"handle":"qa-eec33eec3231","displayName":"QA eec33eec3231","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed4ea3ba-0345-438b-a0f3-1f976aceca3f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Location: /v1/accounts/qa-eec33eec3231
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b430c59c-3a4b-4cee-a56e-380aa564e047","handle":"qa-eec33eec3231","displayName":"QA eec33eec3231","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.605465315Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-82956a26-e58c-4c51-9d19-34d2564e9801

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82956a26-e58c-4c51-9d19-34d2564e9801
Content-Type: application/json

--- request body ---
{"handle":"qa-ef89f00a7b33","displayName":"QA ef89f00a7b33","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-82956a26-e58c-4c51-9d19-34d2564e9801
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Location: /v1/accounts/qa-ef89f00a7b33
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5847950e-94dc-4a5c-a715-4db6c29b0aeb","handle":"qa-ef89f00a7b33","displayName":"QA ef89f00a7b33","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.661308194Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-dee5c9ae-937e-4b20-bac8-f567d7726395

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dee5c9ae-937e-4b20-bac8-f567d7726395
Content-Type: application/json

--- request body ---
{"handle":"qa-269111242af5","password":"****"}

--- response: 200 in 35 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-dee5c9ae-937e-4b20-bac8-f567d7726395
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_48704831-810a-4de7-9fd7-bfb905db1a08"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-a0ce3903-c7ed-4250-91ac-43737e225ade

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0ce3903-c7ed-4250-91ac-43737e225ade
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-eec33eec3231","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0ce3903-c7ed-4250-91ac-43737e225ade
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
Location: /v1/conversations/cnv_2ea7d3b3-5dc3-4f78-aabb-51a399c9d0e3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2ea7d3b3-5dc3-4f78-aabb-51a399c9d0e3","subject":"Error contract","status":"open","region":"eu","participants":["qa-269111242af5","qa-eec33eec3231"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:38.745391077Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0033c291-4f48-4732-af94-4cb10049fc16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0033c291-4f48-4732-af94-4cb10049fc16
Content-Type: application/json

--- request body ---
{"handle":"qa-ef89f00a7b33","password":"****"}

--- response: 200 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-0033c291-4f48-4732-af94-4cb10049fc16
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5847950e-94dc-4a5c-a715-4db6c29b0aeb"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_2ea7d3b3-5dc3-4f78-aabb-51a399c9d0e3/read
correlation: qa-ddd66c8f-e10f-45fd-ad43-8e448ea2cd29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddd66c8f-e10f-45fd-ad43-8e448ea2cd29
Content-Type: application/json

--- response: 403 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ddd66c8f-e10f-45fd-ad43-8e448ea2cd29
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
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_2ea7d3b3-5dc3-4f78-aabb-51a399c9d0e3/read","correlationId":"qa-ddd66c8f-e10f-45fd-ad43-8e448ea2cd29"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-00a414f6-0d9f-45cf-ab4f-cdf6212ebb4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00a414f6-0d9f-45cf-ab4f-cdf6212ebb4e
Content-Type: application/json

--- response: 204 in 41 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-00a414f6-0d9f-45cf-ab4f-cdf6212ebb4e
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-7873bf6f-5ecd-4b08-b632-18fbf59fb676

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7873bf6f-5ecd-4b08-b632-18fbf59fb676
Content-Type: application/json

--- request body ---
{"handle":"qa-ef89f00a7b33","password":"****"}

--- response: 401 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7873bf6f-5ecd-4b08-b632-18fbf59fb676
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7873bf6f-5ecd-4b08-b632-18fbf59fb676"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-a5b1ddd4-03be-42bd-b167-756250025b18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5b1ddd4-03be-42bd-b167-756250025b18
Content-Type: application/json

--- request body ---
{"handle":"qa-eec33eec3231","password":"****"}

--- response: 200 in 54 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5b1ddd4-03be-42bd-b167-756250025b18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b430c59c-3a4b-4cee-a56e-380aa564e047"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-48529531-11dc-49fd-99ce-5217baca6148

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48529531-11dc-49fd-99ce-5217baca6148
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-48529531-11dc-49fd-99ce-5217baca6148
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
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-17958309-6647-419b-a0fc-15860fdbd746

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17958309-6647-419b-a0fc-15860fdbd746
Content-Type: application/json

--- request body ---
{"handle":"qa-eec33eec3231","password":"****"}

--- response: 401 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17958309-6647-419b-a0fc-15860fdbd746
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-17958309-6647-419b-a0fc-15860fdbd746"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-013997d7-f155-4a2e-957e-30c37db8f64a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-013997d7-f155-4a2e-957e-30c37db8f64a
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-013997d7-f155-4a2e-957e-30c37db8f64a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-bd1f78a1-c527-4b94-aa4b-a3c37c1c4bc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd1f78a1-c527-4b94-aa4b-a3c37c1c4bc6
Content-Type: application/json

--- request body ---
{"handle":"qa-269111242af5","password":"****"}

--- response: 401 in 60 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd1f78a1-c527-4b94-aa4b-a3c37c1c4bc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bd1f78a1-c527-4b94-aa4b-a3c37c1c4bc6"}
```
