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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-ae62128d-87be-42a4-87dd-e1a6e06738aa` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-8f4c1577-5af0-4b53-a6af-0b9a33e58109` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-de18dbc6-1ef7-49d0-a965-82e6484cb8f5` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-7accf2b3-b0f8-4301-a7e8-cfd7dc807895` |
| 5 | `POST /v1/conversations` | 415 | 11 | `qa-8e8f448c-adf7-4744-9a05-5f2a769fc2d5` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-243be886-d8ff-4110-823f-dd8df69f03a3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-c6dcf789-4b3b-4e97-93a2-b696d25845a9` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-032fb9a1-def2-438c-bcfb-143e76823772` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-f5d8d351-9fe8-4d52-8428-f94a2228cc8e` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-7cd88111-de3b-4dc3-bf7a-782221b95809` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ae62128d-87be-42a4-87dd-e1a6e06738aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae62128d-87be-42a4-87dd-e1a6e06738aa
Content-Type: application/json

--- request body ---
{"handle":"qa-00244a3a5365","displayName":"QA 00244a3a5365","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae62128d-87be-42a4-87dd-e1a6e06738aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 7
Location: /v1/accounts/qa-00244a3a5365
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5c5b1d0e-c013-4624-a6e3-72e642c664bb","handle":"qa-00244a3a5365","displayName":"QA 00244a3a5365","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.069229815Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8f4c1577-5af0-4b53-a6af-0b9a33e58109

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f4c1577-5af0-4b53-a6af-0b9a33e58109
Content-Type: application/json

--- request body ---
{"handle":"qa-115b2d408898","displayName":"QA 115b2d408898","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f4c1577-5af0-4b53-a6af-0b9a33e58109
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 7
Location: /v1/accounts/qa-115b2d408898
X-Served-Region: eu
Content-Length: 181

{"id":"acc_08f23a28-a3d1-468a-94df-2e9de48f265e","handle":"qa-115b2d408898","displayName":"QA 115b2d408898","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.117731315Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-de18dbc6-1ef7-49d0-a965-82e6484cb8f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de18dbc6-1ef7-49d0-a965-82e6484cb8f5
Content-Type: application/json

--- request body ---
{"handle":"qa-00244a3a5365","password":"****"}

--- response: 200 in 50 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-de18dbc6-1ef7-49d0-a965-82e6484cb8f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5c5b1d0e-c013-4624-a6e3-72e642c664bb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7accf2b3-b0f8-4301-a7e8-cfd7dc807895

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7accf2b3-b0f8-4301-a7e8-cfd7dc807895
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-115b2d408898","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-7accf2b3-b0f8-4301-a7e8-cfd7dc807895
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
Location: /v1/conversations/cnv_62be6193-64f0-4e6d-bba5-82720893b664
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_62be6193-64f0-4e6d-bba5-82720893b664","subject":"Error contract","status":"open","region":"eu","participants":["qa-00244a3a5365","qa-115b2d408898"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.228616781Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-8e8f448c-adf7-4744-9a05-5f2a769fc2d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e8f448c-adf7-4744-9a05-5f2a769fc2d5
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e8f448c-adf7-4744-9a05-5f2a769fc2d5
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-8e8f448c-adf7-4744-9a05-5f2a769fc2d5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-243be886-d8ff-4110-823f-dd8df69f03a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-243be886-d8ff-4110-823f-dd8df69f03a3
Content-Type: application/json

--- request body ---
{"handle":"qa-115b2d408898","password":"****"}

--- response: 200 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-243be886-d8ff-4110-823f-dd8df69f03a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_08f23a28-a3d1-468a-94df-2e9de48f265e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c6dcf789-4b3b-4e97-93a2-b696d25845a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6dcf789-4b3b-4e97-93a2-b696d25845a9
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c6dcf789-4b3b-4e97-93a2-b696d25845a9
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
correlation: qa-032fb9a1-def2-438c-bcfb-143e76823772

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-032fb9a1-def2-438c-bcfb-143e76823772
Content-Type: application/json

--- request body ---
{"handle":"qa-115b2d408898","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-032fb9a1-def2-438c-bcfb-143e76823772
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-032fb9a1-def2-438c-bcfb-143e76823772"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f5d8d351-9fe8-4d52-8428-f94a2228cc8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5d8d351-9fe8-4d52-8428-f94a2228cc8e
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f5d8d351-9fe8-4d52-8428-f94a2228cc8e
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
correlation: qa-7cd88111-de3b-4dc3-bf7a-782221b95809

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cd88111-de3b-4dc3-bf7a-782221b95809
Content-Type: application/json

--- request body ---
{"handle":"qa-00244a3a5365","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7cd88111-de3b-4dc3-bf7a-782221b95809
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7cd88111-de3b-4dc3-bf7a-782221b95809"}
```
