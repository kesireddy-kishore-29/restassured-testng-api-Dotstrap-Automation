# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-c21b752f-c04a-4321-862b-f590736018e1` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-0d885bd2-ed02-425e-921a-9c308436e8e3` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-e246469c-15fc-44d3-88eb-43d072ec1775` |
| 4 | `POST /v1/conversations` | 201 | 33 | `qa-c1fd094d-4698-454d-b956-02d8f0b14d6a` |
| 5 | `POST /v1/auth/token` | 415 | 38 | `qa-9b7b8183-a58e-4500-b103-0f9236e628c8` |
| 6 | `POST /v1/auth/token` | 200 | 54 | `qa-f15ee558-ff1c-4768-84ee-cbb1612ee568` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-2dafa638-4295-4cc1-91ee-e8b31547d05e` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-12edaf82-1389-403a-993d-621e27cdedad` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-3ed670af-4ec6-484f-80b6-5f66598d7329` |
| 10 | `POST /v1/auth/token` | 401 | 4 | `qa-bfac2b1c-6c1b-4215-9a2f-142afb577499` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c21b752f-c04a-4321-862b-f590736018e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c21b752f-c04a-4321-862b-f590736018e1
Content-Type: application/json

--- request body ---
{"handle":"qa-4ab282bc889a","displayName":"QA 4ab282bc889a","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c21b752f-c04a-4321-862b-f590736018e1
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
Location: /v1/accounts/qa-4ab282bc889a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4c2a51de-c1f0-410c-b81e-5fbc8d71d857","handle":"qa-4ab282bc889a","displayName":"QA 4ab282bc889a","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.872732512Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0d885bd2-ed02-425e-921a-9c308436e8e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d885bd2-ed02-425e-921a-9c308436e8e3
Content-Type: application/json

--- request body ---
{"handle":"qa-8baad1b6ab82","displayName":"QA 8baad1b6ab82","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d885bd2-ed02-425e-921a-9c308436e8e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Location: /v1/accounts/qa-8baad1b6ab82
X-Served-Region: eu
Content-Length: 181

{"id":"acc_55fc90b1-072b-4afe-b596-b057daf44015","handle":"qa-8baad1b6ab82","displayName":"QA 8baad1b6ab82","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.951968325Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e246469c-15fc-44d3-88eb-43d072ec1775

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e246469c-15fc-44d3-88eb-43d072ec1775
Content-Type: application/json

--- request body ---
{"handle":"qa-4ab282bc889a","password":"****"}

--- response: 200 in 29 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-e246469c-15fc-44d3-88eb-43d072ec1775
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4c2a51de-c1f0-410c-b81e-5fbc8d71d857"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c1fd094d-4698-454d-b956-02d8f0b14d6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1fd094d-4698-454d-b956-02d8f0b14d6a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8baad1b6ab82","subject":"Error contract","message":"Hi"}

--- response: 201 in 33 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1fd094d-4698-454d-b956-02d8f0b14d6a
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
Location: /v1/conversations/cnv_4c66b236-25cd-41c9-bfad-df7bc56a225d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4c66b236-25cd-41c9-bfad-df7bc56a225d","subject":"Error contract","status":"open","region":"eu","participants":["qa-4ab282bc889a","qa-8baad1b6ab82"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:19.054091800Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-9b7b8183-a58e-4500-b103-0f9236e628c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b7b8183-a58e-4500-b103-0f9236e628c8
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 38 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b7b8183-a58e-4500-b103-0f9236e628c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-9b7b8183-a58e-4500-b103-0f9236e628c8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f15ee558-ff1c-4768-84ee-cbb1612ee568

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f15ee558-ff1c-4768-84ee-cbb1612ee568
Content-Type: application/json

--- request body ---
{"handle":"qa-8baad1b6ab82","password":"****"}

--- response: 200 in 54 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f15ee558-ff1c-4768-84ee-cbb1612ee568
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_55fc90b1-072b-4afe-b596-b057daf44015"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2dafa638-4295-4cc1-91ee-e8b31547d05e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dafa638-4295-4cc1-91ee-e8b31547d05e
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2dafa638-4295-4cc1-91ee-e8b31547d05e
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
correlation: qa-12edaf82-1389-403a-993d-621e27cdedad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12edaf82-1389-403a-993d-621e27cdedad
Content-Type: application/json

--- request body ---
{"handle":"qa-8baad1b6ab82","password":"****"}

--- response: 401 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-12edaf82-1389-403a-993d-621e27cdedad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-12edaf82-1389-403a-993d-621e27cdedad"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3ed670af-4ec6-484f-80b6-5f66598d7329

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ed670af-4ec6-484f-80b6-5f66598d7329
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3ed670af-4ec6-484f-80b6-5f66598d7329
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-bfac2b1c-6c1b-4215-9a2f-142afb577499

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfac2b1c-6c1b-4215-9a2f-142afb577499
Content-Type: application/json

--- request body ---
{"handle":"qa-4ab282bc889a","password":"****"}

--- response: 401 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bfac2b1c-6c1b-4215-9a2f-142afb577499
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bfac2b1c-6c1b-4215-9a2f-142afb577499"}
```
