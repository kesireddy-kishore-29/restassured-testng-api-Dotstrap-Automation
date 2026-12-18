# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 45 | `qa-ddd0bc8e-dbe2-4745-8a97-2897f893880c` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-180b87eb-2cb3-42a9-aca9-649d5e0f1eb1` |
| 3 | `POST /v1/accounts` | 201 | 25 | `qa-b9279db2-d9a8-4821-9d32-4cc01d15285c` |
| 4 | `POST /v1/auth/token` | 200 | 94 | `qa-f428c449-479a-452e-a9b7-c310219a60f8` |
| 5 | `POST /v1/conversations` | 201 | 8 | `qa-fc619528-92fe-4c97-81a7-b22606a4b510` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-ea4b5b17-9a2b-4784-93be-d492ae7e18eb` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 12 | `qa-0801e029-ca3f-46b4-8be8-5af6a30580d7` |
| 8 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-c31d01e2-80bb-4c2d-96be-b352de0def6d` |
| 9 | `POST /v1/auth/token` | 401 | 37 | `qa-990bf0cd-18e7-43c4-ad9b-18c2d4c682c0` |
| 10 | `POST /v1/auth/token` | 200 | 29 | `qa-3c57318e-47fa-4fe7-bc4b-93444d5fc83c` |
| 11 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-9e936451-4b98-4f4d-84ae-fdeacbdcd8a8` |
| 12 | `POST /v1/auth/token` | 401 | 54 | `qa-fa653130-2a7a-488c-9d96-cbab05ddf95e` |
| 13 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-16894e24-8dcf-4218-a350-c37d48ee913c` |
| 14 | `POST /v1/auth/token` | 401 | 25 | `qa-cfad5ead-ed1a-4dbe-b994-0001b2ede8a4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ddd0bc8e-dbe2-4745-8a97-2897f893880c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddd0bc8e-dbe2-4745-8a97-2897f893880c
Content-Type: application/json

--- request body ---
{"handle":"qa-87cae0697726","displayName":"QA 87cae0697726","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddd0bc8e-dbe2-4745-8a97-2897f893880c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 10
Location: /v1/accounts/qa-87cae0697726
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2065ced1-31ed-4950-a6ce-a30933288bff","handle":"qa-87cae0697726","displayName":"QA 87cae0697726","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.995923899Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-180b87eb-2cb3-42a9-aca9-649d5e0f1eb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-180b87eb-2cb3-42a9-aca9-649d5e0f1eb1
Content-Type: application/json

--- request body ---
{"handle":"qa-cca6a46ae8e8","displayName":"QA cca6a46ae8e8","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-180b87eb-2cb3-42a9-aca9-649d5e0f1eb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 10
Location: /v1/accounts/qa-cca6a46ae8e8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9bee5950-7c91-4d95-8d99-b04485f017b9","handle":"qa-cca6a46ae8e8","displayName":"QA cca6a46ae8e8","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.018459290Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-b9279db2-d9a8-4821-9d32-4cc01d15285c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9279db2-d9a8-4821-9d32-4cc01d15285c
Content-Type: application/json

--- request body ---
{"handle":"qa-fcbcad177f41","displayName":"QA fcbcad177f41","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9279db2-d9a8-4821-9d32-4cc01d15285c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 10
Location: /v1/accounts/qa-fcbcad177f41
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ca81faa5-d414-47c5-bdef-23d761842ae3","handle":"qa-fcbcad177f41","displayName":"QA fcbcad177f41","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.045617835Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-f428c449-479a-452e-a9b7-c310219a60f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f428c449-479a-452e-a9b7-c310219a60f8
Content-Type: application/json

--- request body ---
{"handle":"qa-87cae0697726","password":"****"}

--- response: 200 in 94 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f428c449-479a-452e-a9b7-c310219a60f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2065ced1-31ed-4950-a6ce-a30933288bff"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-fc619528-92fe-4c97-81a7-b22606a4b510

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc619528-92fe-4c97-81a7-b22606a4b510
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cca6a46ae8e8","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc619528-92fe-4c97-81a7-b22606a4b510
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
Location: /v1/conversations/cnv_588352cf-e845-43b5-99e5-b45d485834b0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_588352cf-e845-43b5-99e5-b45d485834b0","subject":"Error contract","status":"open","region":"eu","participants":["qa-87cae0697726","qa-cca6a46ae8e8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:23.191024247Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ea4b5b17-9a2b-4784-93be-d492ae7e18eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea4b5b17-9a2b-4784-93be-d492ae7e18eb
Content-Type: application/json

--- request body ---
{"handle":"qa-fcbcad177f41","password":"****"}

--- response: 200 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea4b5b17-9a2b-4784-93be-d492ae7e18eb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ca81faa5-d414-47c5-bdef-23d761842ae3"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_588352cf-e845-43b5-99e5-b45d485834b0/messages
correlation: qa-0801e029-ca3f-46b4-8be8-5af6a30580d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0801e029-ca3f-46b4-8be8-5af6a30580d7
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0801e029-ca3f-46b4-8be8-5af6a30580d7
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_588352cf-e845-43b5-99e5-b45d485834b0/messages","correlationId":"qa-0801e029-ca3f-46b4-8be8-5af6a30580d7"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c31d01e2-80bb-4c2d-96be-b352de0def6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c31d01e2-80bb-4c2d-96be-b352de0def6d
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c31d01e2-80bb-4c2d-96be-b352de0def6d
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
correlation: qa-990bf0cd-18e7-43c4-ad9b-18c2d4c682c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-990bf0cd-18e7-43c4-ad9b-18c2d4c682c0
Content-Type: application/json

--- request body ---
{"handle":"qa-fcbcad177f41","password":"****"}

--- response: 401 in 37 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-990bf0cd-18e7-43c4-ad9b-18c2d4c682c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-990bf0cd-18e7-43c4-ad9b-18c2d4c682c0"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-3c57318e-47fa-4fe7-bc4b-93444d5fc83c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c57318e-47fa-4fe7-bc4b-93444d5fc83c
Content-Type: application/json

--- request body ---
{"handle":"qa-cca6a46ae8e8","password":"****"}

--- response: 200 in 29 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c57318e-47fa-4fe7-bc4b-93444d5fc83c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9bee5950-7c91-4d95-8d99-b04485f017b9"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9e936451-4b98-4f4d-84ae-fdeacbdcd8a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e936451-4b98-4f4d-84ae-fdeacbdcd8a8
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9e936451-4b98-4f4d-84ae-fdeacbdcd8a8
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
correlation: qa-fa653130-2a7a-488c-9d96-cbab05ddf95e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa653130-2a7a-488c-9d96-cbab05ddf95e
Content-Type: application/json

--- request body ---
{"handle":"qa-cca6a46ae8e8","password":"****"}

--- response: 401 in 54 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa653130-2a7a-488c-9d96-cbab05ddf95e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fa653130-2a7a-488c-9d96-cbab05ddf95e"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-16894e24-8dcf-4218-a350-c37d48ee913c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16894e24-8dcf-4218-a350-c37d48ee913c
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-16894e24-8dcf-4218-a350-c37d48ee913c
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-cfad5ead-ed1a-4dbe-b994-0001b2ede8a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfad5ead-ed1a-4dbe-b994-0001b2ede8a4
Content-Type: application/json

--- request body ---
{"handle":"qa-87cae0697726","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cfad5ead-ed1a-4dbe-b994-0001b2ede8a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cfad5ead-ed1a-4dbe-b994-0001b2ede8a4"}
```
