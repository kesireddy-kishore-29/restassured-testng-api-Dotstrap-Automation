# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-78b8295b-6773-4ab5-9007-b3b1eacb6eb9` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-8fb66c50-ec22-4f69-8a32-64f6ac037f94` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-fc56e29e-bda5-44fc-bec6-10c643994702` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-d03ea701-ff98-412c-89d9-15efd93a8ca9` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 18 | `qa-1f5d6d90-e53c-4316-9fca-92c82001db8e` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-c040b8d8-4d58-4c4d-8c07-a2334f4f4abc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-3f1c2459-c36c-4400-bfe9-92c571dee3ca` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-e4c84ffa-da35-470a-b8da-2024eed751ac` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-b3cfc059-e7ee-4e8f-b3a1-6ed29455a062` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-478ce9ed-2eec-431c-be4e-2190ef2fb7be` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-78b8295b-6773-4ab5-9007-b3b1eacb6eb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78b8295b-6773-4ab5-9007-b3b1eacb6eb9
Content-Type: application/json

--- request body ---
{"handle":"qa-e292acee42ab","displayName":"QA e292acee42ab","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-78b8295b-6773-4ab5-9007-b3b1eacb6eb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 8
Location: /v1/accounts/qa-e292acee42ab
X-Served-Region: eu
Content-Length: 181

{"id":"acc_70d58665-83b3-44d9-b628-6c5e3320abfb","handle":"qa-e292acee42ab","displayName":"QA e292acee42ab","region":"eu","role":"user","createdAt":"2027-01-01T09:55:10.971474516Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8fb66c50-ec22-4f69-8a32-64f6ac037f94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fb66c50-ec22-4f69-8a32-64f6ac037f94
Content-Type: application/json

--- request body ---
{"handle":"qa-e727ceb67663","displayName":"QA e727ceb67663","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-8fb66c50-ec22-4f69-8a32-64f6ac037f94
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 8
Location: /v1/accounts/qa-e727ceb67663
X-Served-Region: eu
Content-Length: 181

{"id":"acc_222d4334-7640-4dee-91e9-9fbd47b2f9e1","handle":"qa-e727ceb67663","displayName":"QA e727ceb67663","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.022497983Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fc56e29e-bda5-44fc-bec6-10c643994702

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc56e29e-bda5-44fc-bec6-10c643994702
Content-Type: application/json

--- request body ---
{"handle":"qa-e292acee42ab","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc56e29e-bda5-44fc-bec6-10c643994702
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_70d58665-83b3-44d9-b628-6c5e3320abfb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d03ea701-ff98-412c-89d9-15efd93a8ca9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d03ea701-ff98-412c-89d9-15efd93a8ca9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e727ceb67663","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-d03ea701-ff98-412c-89d9-15efd93a8ca9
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
Location: /v1/conversations/cnv_39814118-9909-4957-a964-9c78bc04349a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_39814118-9909-4957-a964-9c78bc04349a","subject":"Error contract","status":"open","region":"eu","participants":["qa-e292acee42ab","qa-e727ceb67663"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.120579644Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-e292acee42ab
correlation: qa-1f5d6d90-e53c-4316-9fca-92c82001db8e

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: e2ffb6bf-b666-4e92-9637-e611a3e44205
X-Correlation-Id: qa-1f5d6d90-e53c-4316-9fca-92c82001db8e
Content-Type: application/json

--- response: 503 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f5d6d90-e53c-4316-9fca-92c82001db8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-e292acee42ab","correlationId":"qa-1f5d6d90-e53c-4316-9fca-92c82001db8e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c040b8d8-4d58-4c4d-8c07-a2334f4f4abc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c040b8d8-4d58-4c4d-8c07-a2334f4f4abc
Content-Type: application/json

--- request body ---
{"handle":"qa-e727ceb67663","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c040b8d8-4d58-4c4d-8c07-a2334f4f4abc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_222d4334-7640-4dee-91e9-9fbd47b2f9e1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3f1c2459-c36c-4400-bfe9-92c571dee3ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f1c2459-c36c-4400-bfe9-92c571dee3ca
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3f1c2459-c36c-4400-bfe9-92c571dee3ca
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
correlation: qa-e4c84ffa-da35-470a-b8da-2024eed751ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4c84ffa-da35-470a-b8da-2024eed751ac
Content-Type: application/json

--- request body ---
{"handle":"qa-e727ceb67663","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e4c84ffa-da35-470a-b8da-2024eed751ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e4c84ffa-da35-470a-b8da-2024eed751ac"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3cfc059-e7ee-4e8f-b3a1-6ed29455a062

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3cfc059-e7ee-4e8f-b3a1-6ed29455a062
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3cfc059-e7ee-4e8f-b3a1-6ed29455a062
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-478ce9ed-2eec-431c-be4e-2190ef2fb7be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-478ce9ed-2eec-431c-be4e-2190ef2fb7be
Content-Type: application/json

--- request body ---
{"handle":"qa-e292acee42ab","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-478ce9ed-2eec-431c-be4e-2190ef2fb7be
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-478ce9ed-2eec-431c-be4e-2190ef2fb7be"}
```
