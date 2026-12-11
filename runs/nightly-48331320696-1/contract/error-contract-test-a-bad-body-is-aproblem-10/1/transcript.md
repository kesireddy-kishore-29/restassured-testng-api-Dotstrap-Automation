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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-e0ca26dd-16d9-4d21-b9de-15078cff60bd` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-36470dc2-6c21-404e-92d0-100da7083734` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-f070023b-51ef-4488-8d89-ba2936b501d3` |
| 4 | `POST /v1/conversations` | 201 | 51 | `qa-fec0110d-4f2e-4bde-9955-dbd4ecc49058` |
| 5 | `POST /v1/conversations` | 415 | 12 | `qa-bc3ac3a7-9902-4ad1-9740-ec12c662e5bb` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-5a48118a-7cf8-4980-a7cf-1faf6b26b982` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-532367d2-f3f8-45a5-acfe-65c3e38672fb` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-72bac550-a3a2-4656-ae12-d2a33beb0599` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-f87ed5bc-1622-4c47-ae37-3dfc95d35c51` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-e05c5b9d-5079-4a69-8355-c86bc6ca8c71` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e0ca26dd-16d9-4d21-b9de-15078cff60bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0ca26dd-16d9-4d21-b9de-15078cff60bd
Content-Type: application/json

--- request body ---
{"handle":"qa-9b8636a6839b","displayName":"QA 9b8636a6839b","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0ca26dd-16d9-4d21-b9de-15078cff60bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 8
Location: /v1/accounts/qa-9b8636a6839b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_da77eeec-5b9b-4ef9-976b-8402a55989d2","handle":"qa-9b8636a6839b","displayName":"QA 9b8636a6839b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.748218341Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-36470dc2-6c21-404e-92d0-100da7083734

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36470dc2-6c21-404e-92d0-100da7083734
Content-Type: application/json

--- request body ---
{"handle":"qa-2b097ff18427","displayName":"QA 2b097ff18427","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-36470dc2-6c21-404e-92d0-100da7083734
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
Location: /v1/accounts/qa-2b097ff18427
X-Served-Region: eu
Content-Length: 181

{"id":"acc_84708f15-830b-4b9d-a094-aa69c424436a","handle":"qa-2b097ff18427","displayName":"QA 2b097ff18427","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.801854497Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f070023b-51ef-4488-8d89-ba2936b501d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f070023b-51ef-4488-8d89-ba2936b501d3
Content-Type: application/json

--- request body ---
{"handle":"qa-9b8636a6839b","password":"****"}

--- response: 200 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f070023b-51ef-4488-8d89-ba2936b501d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_da77eeec-5b9b-4ef9-976b-8402a55989d2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fec0110d-4f2e-4bde-9955-dbd4ecc49058

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fec0110d-4f2e-4bde-9955-dbd4ecc49058
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2b097ff18427","subject":"Error contract","message":"Hi"}

--- response: 201 in 51 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-fec0110d-4f2e-4bde-9955-dbd4ecc49058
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
Location: /v1/conversations/cnv_0dc5598f-5784-43a2-b902-fedff56d3c93
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0dc5598f-5784-43a2-b902-fedff56d3c93","subject":"Error contract","status":"open","region":"eu","participants":["qa-9b8636a6839b","qa-2b097ff18427"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.903028126Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-bc3ac3a7-9902-4ad1-9740-ec12c662e5bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc3ac3a7-9902-4ad1-9740-ec12c662e5bb
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc3ac3a7-9902-4ad1-9740-ec12c662e5bb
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-bc3ac3a7-9902-4ad1-9740-ec12c662e5bb"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5a48118a-7cf8-4980-a7cf-1faf6b26b982

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a48118a-7cf8-4980-a7cf-1faf6b26b982
Content-Type: application/json

--- request body ---
{"handle":"qa-2b097ff18427","password":"****"}

--- response: 200 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a48118a-7cf8-4980-a7cf-1faf6b26b982
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_84708f15-830b-4b9d-a094-aa69c424436a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-532367d2-f3f8-45a5-acfe-65c3e38672fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-532367d2-f3f8-45a5-acfe-65c3e38672fb
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-532367d2-f3f8-45a5-acfe-65c3e38672fb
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
correlation: qa-72bac550-a3a2-4656-ae12-d2a33beb0599

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72bac550-a3a2-4656-ae12-d2a33beb0599
Content-Type: application/json

--- request body ---
{"handle":"qa-2b097ff18427","password":"****"}

--- response: 401 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72bac550-a3a2-4656-ae12-d2a33beb0599
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-72bac550-a3a2-4656-ae12-d2a33beb0599"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f87ed5bc-1622-4c47-ae37-3dfc95d35c51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f87ed5bc-1622-4c47-ae37-3dfc95d35c51
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f87ed5bc-1622-4c47-ae37-3dfc95d35c51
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
correlation: qa-e05c5b9d-5079-4a69-8355-c86bc6ca8c71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e05c5b9d-5079-4a69-8355-c86bc6ca8c71
Content-Type: application/json

--- request body ---
{"handle":"qa-9b8636a6839b","password":"****"}

--- response: 401 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e05c5b9d-5079-4a69-8355-c86bc6ca8c71
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e05c5b9d-5079-4a69-8355-c86bc6ca8c71"}
```
