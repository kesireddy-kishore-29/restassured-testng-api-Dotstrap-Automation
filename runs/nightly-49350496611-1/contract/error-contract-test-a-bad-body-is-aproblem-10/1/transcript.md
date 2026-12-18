# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[10]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-4345504f-3a47-460c-b71c-10b5fa45d849` |
| 2 | `POST /v1/accounts` | 201 | 8 | `qa-e56d0032-4f29-4a6d-8c6d-d5fe3736aff0` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-2e65c015-abd1-452f-bc1c-66ab5c08ec1a` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-29194aa6-d0dc-4a98-9765-5d2e2bc2960b` |
| 5 | `POST /v1/conversations` | 415 | 13 | `qa-a4dedcd4-3324-4420-959b-d7a4ee58091d` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-eaf97239-fa6b-4224-884c-8d1c32e9560c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-2f03baf5-8f27-42d6-81c2-55b301227404` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-e09354b1-ec04-4ddf-90db-cea356c1f697` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-97f62ce1-c971-4df2-b836-8ca0afc81029` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-28b3abcb-2295-4eb1-b83f-f62e7e9bcb35` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4345504f-3a47-460c-b71c-10b5fa45d849

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4345504f-3a47-460c-b71c-10b5fa45d849
Content-Type: application/json

--- request body ---
{"handle":"qa-88a34b7895e3","displayName":"QA 88a34b7895e3","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4345504f-3a47-460c-b71c-10b5fa45d849
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 8
Location: /v1/accounts/qa-88a34b7895e3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e2e7c0cc-b314-417e-b9e7-c8219e438098","handle":"qa-88a34b7895e3","displayName":"QA 88a34b7895e3","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.410551904Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e56d0032-4f29-4a6d-8c6d-d5fe3736aff0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e56d0032-4f29-4a6d-8c6d-d5fe3736aff0
Content-Type: application/json

--- request body ---
{"handle":"qa-58ad162d3e82","displayName":"QA 58ad162d3e82","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e56d0032-4f29-4a6d-8c6d-d5fe3736aff0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 8
Location: /v1/accounts/qa-58ad162d3e82
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f2d1ef19-2359-4d77-8907-857554771d65","handle":"qa-58ad162d3e82","displayName":"QA 58ad162d3e82","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.449493225Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2e65c015-abd1-452f-bc1c-66ab5c08ec1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e65c015-abd1-452f-bc1c-66ab5c08ec1a
Content-Type: application/json

--- request body ---
{"handle":"qa-88a34b7895e3","password":"****"}

--- response: 200 in 33 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e65c015-abd1-452f-bc1c-66ab5c08ec1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e2e7c0cc-b314-417e-b9e7-c8219e438098"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-29194aa6-d0dc-4a98-9765-5d2e2bc2960b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29194aa6-d0dc-4a98-9765-5d2e2bc2960b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-58ad162d3e82","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-29194aa6-d0dc-4a98-9765-5d2e2bc2960b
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
Location: /v1/conversations/cnv_d17d158b-ff39-4855-8485-607f38e2d856
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d17d158b-ff39-4855-8485-607f38e2d856","subject":"Error contract","status":"open","region":"eu","participants":["qa-88a34b7895e3","qa-58ad162d3e82"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.508128054Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-a4dedcd4-3324-4420-959b-d7a4ee58091d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4dedcd4-3324-4420-959b-d7a4ee58091d
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a4dedcd4-3324-4420-959b-d7a4ee58091d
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
Content-Length: 257

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-a4dedcd4-3324-4420-959b-d7a4ee58091d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-eaf97239-fa6b-4224-884c-8d1c32e9560c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eaf97239-fa6b-4224-884c-8d1c32e9560c
Content-Type: application/json

--- request body ---
{"handle":"qa-58ad162d3e82","password":"****"}

--- response: 200 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-eaf97239-fa6b-4224-884c-8d1c32e9560c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f2d1ef19-2359-4d77-8907-857554771d65"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2f03baf5-8f27-42d6-81c2-55b301227404

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f03baf5-8f27-42d6-81c2-55b301227404
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2f03baf5-8f27-42d6-81c2-55b301227404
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-e09354b1-ec04-4ddf-90db-cea356c1f697

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e09354b1-ec04-4ddf-90db-cea356c1f697
Content-Type: application/json

--- request body ---
{"handle":"qa-58ad162d3e82","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e09354b1-ec04-4ddf-90db-cea356c1f697
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e09354b1-ec04-4ddf-90db-cea356c1f697"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-97f62ce1-c971-4df2-b836-8ca0afc81029

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97f62ce1-c971-4df2-b836-8ca0afc81029
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-97f62ce1-c971-4df2-b836-8ca0afc81029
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-28b3abcb-2295-4eb1-b83f-f62e7e9bcb35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28b3abcb-2295-4eb1-b83f-f62e7e9bcb35
Content-Type: application/json

--- request body ---
{"handle":"qa-88a34b7895e3","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28b3abcb-2295-4eb1-b83f-f62e7e9bcb35
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-28b3abcb-2295-4eb1-b83f-f62e7e9bcb35"}
```
