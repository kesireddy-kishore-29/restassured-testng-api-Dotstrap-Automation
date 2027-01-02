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
| 1 | `POST /v1/accounts` | 201 | 373 | `qa-40929b15-587a-40ac-a659-a2a65843cae8` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-c4e387a2-1537-4984-887c-01672de8ff54` |
| 3 | `POST /v1/accounts` | 201 | 14 | `qa-3812e22e-680b-4f00-b5f8-c784de81a6a9` |
| 4 | `POST /v1/auth/token` | 200 | 43 | `qa-12c77d59-4c5c-4bfb-b2cb-cfb85065cce2` |
| 5 | `POST /v1/conversations` | 201 | 47 | `qa-caf5ae83-79c3-48d4-856b-5626d8c02ff2` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-f2af8b91-f8fe-475c-8266-1978856a2038` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 25 | `qa-3ca5429d-e376-4094-8059-7c8e7805c2f7` |
| 8 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-64158184-8768-425b-87f5-d84ba6502219` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-75419718-6f58-4fa7-93e5-0dc45ba5bd3c` |
| 10 | `POST /v1/auth/token` | 200 | 37 | `qa-d2af7b91-b1ee-4d2b-80fe-e775b9ea8a78` |
| 11 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-bf56d9e8-014c-481a-98ce-3d40f529345e` |
| 12 | `POST /v1/auth/token` | 401 | 10 | `qa-892b535d-3ca5-4153-af01-de12b22381f6` |
| 13 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-04695f62-1f1b-4496-913b-5b53d2ebe976` |
| 14 | `POST /v1/auth/token` | 401 | 19 | `qa-d1990b2c-e7ae-426b-8263-4e0ab91a3fe8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-40929b15-587a-40ac-a659-a2a65843cae8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40929b15-587a-40ac-a659-a2a65843cae8
Content-Type: application/json

--- request body ---
{"handle":"qa-372a1737eb7a","displayName":"QA 372a1737eb7a","password":"****","region":"eu"}

--- response: 201 in 373 ms ---
Date: Sun, 27 Dec 2026 08:58:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-40929b15-587a-40ac-a659-a2a65843cae8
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
Location: /v1/accounts/qa-372a1737eb7a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_52478656-c751-4a5a-9ff6-98394daa6afa","handle":"qa-372a1737eb7a","displayName":"QA 372a1737eb7a","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.074572749Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c4e387a2-1537-4984-887c-01672de8ff54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4e387a2-1537-4984-887c-01672de8ff54
Content-Type: application/json

--- request body ---
{"handle":"qa-be7d0b22bae9","displayName":"QA be7d0b22bae9","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4e387a2-1537-4984-887c-01672de8ff54
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Location: /v1/accounts/qa-be7d0b22bae9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_446effae-6e0c-4aa1-8c53-324f6666b56f","handle":"qa-be7d0b22bae9","displayName":"QA be7d0b22bae9","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.378801511Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-3812e22e-680b-4f00-b5f8-c784de81a6a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3812e22e-680b-4f00-b5f8-c784de81a6a9
Content-Type: application/json

--- request body ---
{"handle":"qa-7d67545dc4fb","displayName":"QA 7d67545dc4fb","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-3812e22e-680b-4f00-b5f8-c784de81a6a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Location: /v1/accounts/qa-7d67545dc4fb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8f4f233e-c69e-49c4-9e20-4cea3347879d","handle":"qa-7d67545dc4fb","displayName":"QA 7d67545dc4fb","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.403103651Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-12c77d59-4c5c-4bfb-b2cb-cfb85065cce2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12c77d59-4c5c-4bfb-b2cb-cfb85065cce2
Content-Type: application/json

--- request body ---
{"handle":"qa-372a1737eb7a","password":"****"}

--- response: 200 in 43 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-12c77d59-4c5c-4bfb-b2cb-cfb85065cce2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_52478656-c751-4a5a-9ff6-98394daa6afa"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-caf5ae83-79c3-48d4-856b-5626d8c02ff2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caf5ae83-79c3-48d4-856b-5626d8c02ff2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-be7d0b22bae9","subject":"Error contract","message":"Hi"}

--- response: 201 in 47 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-caf5ae83-79c3-48d4-856b-5626d8c02ff2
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
Location: /v1/conversations/cnv_d5fab8d2-adff-4cfc-894f-b095c1a40c0d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d5fab8d2-adff-4cfc-894f-b095c1a40c0d","subject":"Error contract","status":"open","region":"eu","participants":["qa-372a1737eb7a","qa-be7d0b22bae9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:58.538418550Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f2af8b91-f8fe-475c-8266-1978856a2038

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2af8b91-f8fe-475c-8266-1978856a2038
Content-Type: application/json

--- request body ---
{"handle":"qa-7d67545dc4fb","password":"****"}

--- response: 200 in 37 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2af8b91-f8fe-475c-8266-1978856a2038
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8f4f233e-c69e-49c4-9e20-4cea3347879d"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_d5fab8d2-adff-4cfc-894f-b095c1a40c0d/messages
correlation: qa-3ca5429d-e376-4094-8059-7c8e7805c2f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ca5429d-e376-4094-8059-7c8e7805c2f7
Content-Type: application/json

--- response: 403 in 25 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ca5429d-e376-4094-8059-7c8e7805c2f7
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_d5fab8d2-adff-4cfc-894f-b095c1a40c0d/messages","correlationId":"qa-3ca5429d-e376-4094-8059-7c8e7805c2f7"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-64158184-8768-425b-87f5-d84ba6502219

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64158184-8768-425b-87f5-d84ba6502219
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-64158184-8768-425b-87f5-d84ba6502219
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
correlation: qa-75419718-6f58-4fa7-93e5-0dc45ba5bd3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75419718-6f58-4fa7-93e5-0dc45ba5bd3c
Content-Type: application/json

--- request body ---
{"handle":"qa-7d67545dc4fb","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75419718-6f58-4fa7-93e5-0dc45ba5bd3c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-75419718-6f58-4fa7-93e5-0dc45ba5bd3c"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-d2af7b91-b1ee-4d2b-80fe-e775b9ea8a78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2af7b91-b1ee-4d2b-80fe-e775b9ea8a78
Content-Type: application/json

--- request body ---
{"handle":"qa-be7d0b22bae9","password":"****"}

--- response: 200 in 37 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2af7b91-b1ee-4d2b-80fe-e775b9ea8a78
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_446effae-6e0c-4aa1-8c53-324f6666b56f"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bf56d9e8-014c-481a-98ce-3d40f529345e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf56d9e8-014c-481a-98ce-3d40f529345e
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bf56d9e8-014c-481a-98ce-3d40f529345e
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
correlation: qa-892b535d-3ca5-4153-af01-de12b22381f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-892b535d-3ca5-4153-af01-de12b22381f6
Content-Type: application/json

--- request body ---
{"handle":"qa-be7d0b22bae9","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-892b535d-3ca5-4153-af01-de12b22381f6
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-892b535d-3ca5-4153-af01-de12b22381f6"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-04695f62-1f1b-4496-913b-5b53d2ebe976

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04695f62-1f1b-4496-913b-5b53d2ebe976
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-04695f62-1f1b-4496-913b-5b53d2ebe976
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
correlation: qa-d1990b2c-e7ae-426b-8263-4e0ab91a3fe8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1990b2c-e7ae-426b-8263-4e0ab91a3fe8
Content-Type: application/json

--- request body ---
{"handle":"qa-372a1737eb7a","password":"****"}

--- response: 401 in 19 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d1990b2c-e7ae-426b-8263-4e0ab91a3fe8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d1990b2c-e7ae-426b-8263-4e0ab91a3fe8"}
```
