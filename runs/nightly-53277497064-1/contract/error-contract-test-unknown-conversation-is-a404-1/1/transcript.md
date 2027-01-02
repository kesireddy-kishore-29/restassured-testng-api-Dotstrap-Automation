# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-fd5b756f-b261-44f8-9ae6-fef362b88f85` |
| 2 | `POST /v1/auth/token` | 200 | 6 | `qa-edd6d661-3d52-4311-b1bd-5c21aaef266c` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 8 | `qa-cc8fb84d-bc15-4aee-9ba7-8cc2c422c504` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-82c8540f-5e99-44f7-a0ee-2f82baf843eb` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-37800c0a-d929-413f-bf37-7a98392c4129` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fd5b756f-b261-44f8-9ae6-fef362b88f85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd5b756f-b261-44f8-9ae6-fef362b88f85
Content-Type: application/json

--- request body ---
{"handle":"qa-ccd3e0e77977","displayName":"QA ccd3e0e77977","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd5b756f-b261-44f8-9ae6-fef362b88f85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 7
Location: /v1/accounts/qa-ccd3e0e77977
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7f8025ed-0409-49c1-bcd1-73d3dd8fafe6","handle":"qa-ccd3e0e77977","displayName":"QA ccd3e0e77977","region":"eu","role":"user","createdAt":"2027-01-02T09:20:02.006957109Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-edd6d661-3d52-4311-b1bd-5c21aaef266c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edd6d661-3d52-4311-b1bd-5c21aaef266c
Content-Type: application/json

--- request body ---
{"handle":"qa-ccd3e0e77977","password":"****"}

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-edd6d661-3d52-4311-b1bd-5c21aaef266c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7f8025ed-0409-49c1-bcd1-73d3dd8fafe6"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-cc8fb84d-bc15-4aee-9ba7-8cc2c422c504

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc8fb84d-bc15-4aee-9ba7-8cc2c422c504
Content-Type: application/json

--- response: 404 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc8fb84d-bc15-4aee-9ba7-8cc2c422c504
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-cc8fb84d-bc15-4aee-9ba7-8cc2c422c504"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-82c8540f-5e99-44f7-a0ee-2f82baf843eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82c8540f-5e99-44f7-a0ee-2f82baf843eb
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-82c8540f-5e99-44f7-a0ee-2f82baf843eb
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-37800c0a-d929-413f-bf37-7a98392c4129

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37800c0a-d929-413f-bf37-7a98392c4129
Content-Type: application/json

--- request body ---
{"handle":"qa-ccd3e0e77977","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-37800c0a-d929-413f-bf37-7a98392c4129
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-37800c0a-d929-413f-bf37-7a98392c4129"}
```
