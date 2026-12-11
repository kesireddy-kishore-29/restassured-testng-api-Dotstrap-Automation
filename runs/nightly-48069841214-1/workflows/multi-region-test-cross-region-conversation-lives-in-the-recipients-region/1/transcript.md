# Transcript: A cross-region conversation is stored in the recipient's region, for both sides

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#crossRegionConversationLivesInTheRecipientsRegion` |
| Features | FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 488 | `qa-b5da1e9a-61a6-4a91-a8e6-318f98b1404d` |
| 2 | `POST /v1/accounts` | 201 | 59 | `qa-7f71465c-c3b6-4303-b5ff-ffd93c9bac52` |
| 3 | `POST /v1/auth/token` | 200 | 55 | `qa-83c81b91-0912-49b9-a05d-a0442cffa73a` |
| 4 | `POST /v1/conversations` | 201 | 99 | `qa-7bf5d550-8252-4284-b168-9c44aa72e52d` |
| 5 | `GET /v1/conversations/{id}` | 200 | 33 | `qa-071bc77e-08af-4e38-b88d-726333b882e0` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-79bb4b7e-483e-48b0-a3cb-aaa5a38db414` |
| 7 | `GET /v1/conversations/{id}` | 200 | 18 | `qa-3f33d075-39a0-4c9b-8ff5-98224ab9055e` |
| 8 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-cae84a9b-c2c6-4275-a400-0c4de58a97b2` |
| 9 | `POST /v1/auth/token` | 401 | 18 | `qa-1bbd1056-c18a-445f-96bf-656f393baac1` |
| 10 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-48384cac-c3ad-4bb0-83a9-ccbc0dd2a1cc` |
| 11 | `POST /v1/auth/token` | 401 | 37 | `qa-e7f9c9d9-62ff-4882-92ca-d2252d1af3a6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b5da1e9a-61a6-4a91-a8e6-318f98b1404d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5da1e9a-61a6-4a91-a8e6-318f98b1404d
Content-Type: application/json

--- request body ---
{"handle":"qa-8b2a40b555c2","displayName":"QA 8b2a40b555c2","password":"****","region":"in"}

--- response: 201 in 488 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5da1e9a-61a6-4a91-a8e6-318f98b1404d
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
Location: /v1/accounts/qa-8b2a40b555c2
X-Served-Region: in
Content-Length: 181

{"id":"acc_950997be-77b4-41c6-b394-63933285a55f","handle":"qa-8b2a40b555c2","displayName":"QA 8b2a40b555c2","region":"in","role":"user","createdAt":"2026-12-08T13:25:21.003363479Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7f71465c-c3b6-4303-b5ff-ffd93c9bac52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f71465c-c3b6-4303-b5ff-ffd93c9bac52
Content-Type: application/json

--- request body ---
{"handle":"qa-ac7fc9255a2a","displayName":"QA ac7fc9255a2a","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f71465c-c3b6-4303-b5ff-ffd93c9bac52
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
Location: /v1/accounts/qa-ac7fc9255a2a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cb9cefa1-d4cd-40ca-80cc-794890ad2f82","handle":"qa-ac7fc9255a2a","displayName":"QA ac7fc9255a2a","region":"eu","role":"user","createdAt":"2026-12-08T13:25:21.504069064Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-83c81b91-0912-49b9-a05d-a0442cffa73a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83c81b91-0912-49b9-a05d-a0442cffa73a
Content-Type: application/json

--- request body ---
{"handle":"qa-8b2a40b555c2","password":"****"}

--- response: 200 in 55 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-83c81b91-0912-49b9-a05d-a0442cffa73a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_950997be-77b4-41c6-b394-63933285a55f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7bf5d550-8252-4284-b168-9c44aa72e52d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bf5d550-8252-4284-b168-9c44aa72e52d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ac7fc9255a2a","subject":"Across regions","message":"Namaste"}

--- response: 201 in 99 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-7bf5d550-8252-4284-b168-9c44aa72e52d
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
X-Served-Region: in
Location: /v1/conversations/cnv_8a03530a-4488-4ebb-b9bc-0128355df0b2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8a03530a-4488-4ebb-b9bc-0128355df0b2","subject":"Across regions","status":"open","region":"eu","participants":["qa-8b2a40b555c2","qa-ac7fc9255a2a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:21.699596253Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_8a03530a-4488-4ebb-b9bc-0128355df0b2
correlation: qa-071bc77e-08af-4e38-b88d-726333b882e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-071bc77e-08af-4e38-b88d-726333b882e0
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-071bc77e-08af-4e38-b88d-726333b882e0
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
X-Served-Region: in
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8a03530a-4488-4ebb-b9bc-0128355df0b2","subject":"Across regions","status":"open","region":"eu","participants":["qa-8b2a40b555c2","qa-ac7fc9255a2a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:21.699596253Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-79bb4b7e-483e-48b0-a3cb-aaa5a38db414

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79bb4b7e-483e-48b0-a3cb-aaa5a38db414
Content-Type: application/json

--- request body ---
{"handle":"qa-ac7fc9255a2a","password":"****"}

--- response: 200 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-79bb4b7e-483e-48b0-a3cb-aaa5a38db414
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb9cefa1-d4cd-40ca-80cc-794890ad2f82"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_8a03530a-4488-4ebb-b9bc-0128355df0b2
correlation: qa-3f33d075-39a0-4c9b-8ff5-98224ab9055e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f33d075-39a0-4c9b-8ff5-98224ab9055e
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f33d075-39a0-4c9b-8ff5-98224ab9055e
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8a03530a-4488-4ebb-b9bc-0128355df0b2","subject":"Across regions","status":"open","region":"eu","participants":["qa-8b2a40b555c2","qa-ac7fc9255a2a"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-08T13:25:21.699596253Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cae84a9b-c2c6-4275-a400-0c4de58a97b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cae84a9b-c2c6-4275-a400-0c4de58a97b2
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cae84a9b-c2c6-4275-a400-0c4de58a97b2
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
correlation: qa-1bbd1056-c18a-445f-96bf-656f393baac1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bbd1056-c18a-445f-96bf-656f393baac1
Content-Type: application/json

--- request body ---
{"handle":"qa-ac7fc9255a2a","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1bbd1056-c18a-445f-96bf-656f393baac1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1bbd1056-c18a-445f-96bf-656f393baac1"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-48384cac-c3ad-4bb0-83a9-ccbc0dd2a1cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48384cac-c3ad-4bb0-83a9-ccbc0dd2a1cc
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-48384cac-c3ad-4bb0-83a9-ccbc0dd2a1cc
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
X-Served-Region: in
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-e7f9c9d9-62ff-4882-92ca-d2252d1af3a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7f9c9d9-62ff-4882-92ca-d2252d1af3a6
Content-Type: application/json

--- request body ---
{"handle":"qa-8b2a40b555c2","password":"****"}

--- response: 401 in 37 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7f9c9d9-62ff-4882-92ca-d2252d1af3a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e7f9c9d9-62ff-4882-92ca-d2252d1af3a6"}
```
