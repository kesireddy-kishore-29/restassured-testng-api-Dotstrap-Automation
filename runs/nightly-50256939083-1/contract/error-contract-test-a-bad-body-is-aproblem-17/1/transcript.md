# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-b61a3992-3079-4666-8614-338f90758b52` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-7698e71f-960b-4c76-ab66-b03505a414fe` |
| 3 | `POST /v1/auth/token` | 200 | 9 | `qa-8d7e1a21-6e1a-415c-ab52-4f789bc57256` |
| 4 | `POST /v1/conversations` | 201 | 3 | `qa-da84fc06-4de4-4f4e-bbf1-a09815101555` |
| 5 | `POST /v1/credits/purchases` | 422 | 7 | `qa-2721e0c2-e39b-4f8f-9a69-21a6c1be4a1f` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-9505c082-31a8-4a70-aeff-24af5df85fd9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-79b9c570-3810-4ea8-9074-2efc5c810eee` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-767a4fb6-bbc4-471d-85be-dc07c27b9739` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-3deb43c8-8481-4879-b8f6-444655992568` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-8c0679f0-9bef-42c1-b29a-9dcedaa7e2a9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b61a3992-3079-4666-8614-338f90758b52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b61a3992-3079-4666-8614-338f90758b52
Content-Type: application/json

--- request body ---
{"handle":"qa-e150b7dc63ca","displayName":"QA e150b7dc63ca","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b61a3992-3079-4666-8614-338f90758b52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 7
Location: /v1/accounts/qa-e150b7dc63ca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_085bec2f-dd0b-45d7-a85e-4fba528b656d","handle":"qa-e150b7dc63ca","displayName":"QA e150b7dc63ca","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.950829670Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7698e71f-960b-4c76-ab66-b03505a414fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7698e71f-960b-4c76-ab66-b03505a414fe
Content-Type: application/json

--- request body ---
{"handle":"qa-d0bec7c164f0","displayName":"QA d0bec7c164f0","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7698e71f-960b-4c76-ab66-b03505a414fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 7
Location: /v1/accounts/qa-d0bec7c164f0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f66b3dc6-8ab0-4ade-947a-a35324d5f822","handle":"qa-d0bec7c164f0","displayName":"QA d0bec7c164f0","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.967535628Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8d7e1a21-6e1a-415c-ab52-4f789bc57256

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d7e1a21-6e1a-415c-ab52-4f789bc57256
Content-Type: application/json

--- request body ---
{"handle":"qa-e150b7dc63ca","password":"****"}

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d7e1a21-6e1a-415c-ab52-4f789bc57256
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_085bec2f-dd0b-45d7-a85e-4fba528b656d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-da84fc06-4de4-4f4e-bbf1-a09815101555

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da84fc06-4de4-4f4e-bbf1-a09815101555
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d0bec7c164f0","subject":"Error contract","message":"Hi"}

--- response: 201 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-da84fc06-4de4-4f4e-bbf1-a09815101555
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
Location: /v1/conversations/cnv_1dd4fc9c-0bf3-4939-b08f-fc8aa1c00278
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1dd4fc9c-0bf3-4939-b08f-fc8aa1c00278","subject":"Error contract","status":"open","region":"eu","participants":["qa-e150b7dc63ca","qa-d0bec7c164f0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.992102678Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2721e0c2-e39b-4f8f-9a69-21a6c1be4a1f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cab5fa6c4b984123834350b3d90c53a3
X-Correlation-Id: qa-2721e0c2-e39b-4f8f-9a69-21a6c1be4a1f
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2721e0c2-e39b-4f8f-9a69-21a6c1be4a1f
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-2721e0c2-e39b-4f8f-9a69-21a6c1be4a1f","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9505c082-31a8-4a70-aeff-24af5df85fd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9505c082-31a8-4a70-aeff-24af5df85fd9
Content-Type: application/json

--- request body ---
{"handle":"qa-d0bec7c164f0","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9505c082-31a8-4a70-aeff-24af5df85fd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f66b3dc6-8ab0-4ade-947a-a35324d5f822"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-79b9c570-3810-4ea8-9074-2efc5c810eee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79b9c570-3810-4ea8-9074-2efc5c810eee
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-79b9c570-3810-4ea8-9074-2efc5c810eee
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
correlation: qa-767a4fb6-bbc4-471d-85be-dc07c27b9739

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-767a4fb6-bbc4-471d-85be-dc07c27b9739
Content-Type: application/json

--- request body ---
{"handle":"qa-d0bec7c164f0","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-767a4fb6-bbc4-471d-85be-dc07c27b9739
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-767a4fb6-bbc4-471d-85be-dc07c27b9739"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3deb43c8-8481-4879-b8f6-444655992568

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3deb43c8-8481-4879-b8f6-444655992568
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3deb43c8-8481-4879-b8f6-444655992568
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
correlation: qa-8c0679f0-9bef-42c1-b29a-9dcedaa7e2a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c0679f0-9bef-42c1-b29a-9dcedaa7e2a9
Content-Type: application/json

--- request body ---
{"handle":"qa-e150b7dc63ca","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c0679f0-9bef-42c1-b29a-9dcedaa7e2a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8c0679f0-9bef-42c1-b29a-9dcedaa7e2a9"}
```
