# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[4]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-ba6dc4f5-9085-43da-b070-05ecacce9267` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-2ca18f18-ec70-4174-90b4-f750a2a4ddcd` |
| 3 | `POST /v1/accounts` | 201 | 18 | `qa-2e29445f-6499-4853-af32-aff267d14f43` |
| 4 | `POST /v1/auth/token` | 200 | 41 | `qa-5c33565b-3cef-4207-91f1-a541365ebca1` |
| 5 | `POST /v1/conversations` | 201 | 20 | `qa-f19469e0-c202-4758-81df-23e76405725c` |
| 6 | `POST /v1/auth/token` | 200 | 63 | `qa-f9327f5d-5e7a-44c0-9be0-5593017f2cb2` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 24 | `qa-5c0dbd06-9a9a-4cd4-b069-7acb102e4790` |
| 8 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-339eaa06-9374-437a-8ea7-d18eb2540bac` |
| 9 | `POST /v1/auth/token` | 401 | 3 | `qa-3769f611-51e0-4b00-965a-da088eed2350` |
| 10 | `POST /v1/auth/token` | 200 | 18 | `qa-01dc181e-c476-4478-b8b8-5edd0ecdca65` |
| 11 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-4e47cfd5-96b3-49fd-b588-4893dd2b1f9f` |
| 12 | `POST /v1/auth/token` | 401 | 10 | `qa-831cf7d6-e9eb-45cc-9099-66166027a536` |
| 13 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-351a39af-2b44-46b5-b102-673d15c3e407` |
| 14 | `POST /v1/auth/token` | 401 | 29 | `qa-82c06b68-5f8c-41e3-a104-014749d18803` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ba6dc4f5-9085-43da-b070-05ecacce9267

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba6dc4f5-9085-43da-b070-05ecacce9267
Content-Type: application/json

--- request body ---
{"handle":"qa-58a3e80b30c7","displayName":"QA 58a3e80b30c7","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba6dc4f5-9085-43da-b070-05ecacce9267
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 9
Location: /v1/accounts/qa-58a3e80b30c7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_be88ba68-90fe-4490-87fe-458d3a724f35","handle":"qa-58a3e80b30c7","displayName":"QA 58a3e80b30c7","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.444304191Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2ca18f18-ec70-4174-90b4-f750a2a4ddcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ca18f18-ec70-4174-90b4-f750a2a4ddcd
Content-Type: application/json

--- request body ---
{"handle":"qa-5d6b3301ea4c","displayName":"QA 5d6b3301ea4c","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ca18f18-ec70-4174-90b4-f750a2a4ddcd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 9
Location: /v1/accounts/qa-5d6b3301ea4c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_df5f3c96-3f73-4584-a6d0-54197db28fbe","handle":"qa-5d6b3301ea4c","displayName":"QA 5d6b3301ea4c","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.495809292Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-2e29445f-6499-4853-af32-aff267d14f43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e29445f-6499-4853-af32-aff267d14f43
Content-Type: application/json

--- request body ---
{"handle":"qa-1596591d04d1","displayName":"QA 1596591d04d1","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e29445f-6499-4853-af32-aff267d14f43
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 9
Location: /v1/accounts/qa-1596591d04d1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8703756e-4aa1-4aca-a54a-107a7a55a366","handle":"qa-1596591d04d1","displayName":"QA 1596591d04d1","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.519318839Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-5c33565b-3cef-4207-91f1-a541365ebca1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c33565b-3cef-4207-91f1-a541365ebca1
Content-Type: application/json

--- request body ---
{"handle":"qa-58a3e80b30c7","password":"****"}

--- response: 200 in 41 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c33565b-3cef-4207-91f1-a541365ebca1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_be88ba68-90fe-4490-87fe-458d3a724f35"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-f19469e0-c202-4758-81df-23e76405725c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f19469e0-c202-4758-81df-23e76405725c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5d6b3301ea4c","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f19469e0-c202-4758-81df-23e76405725c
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
Location: /v1/conversations/cnv_907efd46-05a6-49c6-84df-aed1ff4ea8bb
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_907efd46-05a6-49c6-84df-aed1ff4ea8bb","subject":"Error contract","status":"open","region":"eu","participants":["qa-58a3e80b30c7","qa-5d6b3301ea4c"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:00.605292464Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f9327f5d-5e7a-44c0-9be0-5593017f2cb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9327f5d-5e7a-44c0-9be0-5593017f2cb2
Content-Type: application/json

--- request body ---
{"handle":"qa-1596591d04d1","password":"****"}

--- response: 200 in 63 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9327f5d-5e7a-44c0-9be0-5593017f2cb2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8703756e-4aa1-4aca-a54a-107a7a55a366"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_907efd46-05a6-49c6-84df-aed1ff4ea8bb/close
correlation: qa-5c0dbd06-9a9a-4cd4-b069-7acb102e4790

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c0dbd06-9a9a-4cd4-b069-7acb102e4790
Content-Type: application/json

--- response: 403 in 24 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5c0dbd06-9a9a-4cd4-b069-7acb102e4790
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
Content-Length: 291

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_907efd46-05a6-49c6-84df-aed1ff4ea8bb/close","correlationId":"qa-5c0dbd06-9a9a-4cd4-b069-7acb102e4790"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-339eaa06-9374-437a-8ea7-d18eb2540bac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-339eaa06-9374-437a-8ea7-d18eb2540bac
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-339eaa06-9374-437a-8ea7-d18eb2540bac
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
correlation: qa-3769f611-51e0-4b00-965a-da088eed2350

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3769f611-51e0-4b00-965a-da088eed2350
Content-Type: application/json

--- request body ---
{"handle":"qa-1596591d04d1","password":"****"}

--- response: 401 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3769f611-51e0-4b00-965a-da088eed2350
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3769f611-51e0-4b00-965a-da088eed2350"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-01dc181e-c476-4478-b8b8-5edd0ecdca65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01dc181e-c476-4478-b8b8-5edd0ecdca65
Content-Type: application/json

--- request body ---
{"handle":"qa-5d6b3301ea4c","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-01dc181e-c476-4478-b8b8-5edd0ecdca65
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_df5f3c96-3f73-4584-a6d0-54197db28fbe"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4e47cfd5-96b3-49fd-b588-4893dd2b1f9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e47cfd5-96b3-49fd-b588-4893dd2b1f9f
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4e47cfd5-96b3-49fd-b588-4893dd2b1f9f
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
correlation: qa-831cf7d6-e9eb-45cc-9099-66166027a536

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-831cf7d6-e9eb-45cc-9099-66166027a536
Content-Type: application/json

--- request body ---
{"handle":"qa-5d6b3301ea4c","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-831cf7d6-e9eb-45cc-9099-66166027a536
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-831cf7d6-e9eb-45cc-9099-66166027a536"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-351a39af-2b44-46b5-b102-673d15c3e407

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-351a39af-2b44-46b5-b102-673d15c3e407
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-351a39af-2b44-46b5-b102-673d15c3e407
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
correlation: qa-82c06b68-5f8c-41e3-a104-014749d18803

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82c06b68-5f8c-41e3-a104-014749d18803
Content-Type: application/json

--- request body ---
{"handle":"qa-58a3e80b30c7","password":"****"}

--- response: 401 in 29 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82c06b68-5f8c-41e3-a104-014749d18803
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-82c06b68-5f8c-41e3-a104-014749d18803"}
```
