# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[2]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 430 | `qa-cc22697c-dc34-4fae-9bb8-411e95cb3074` |
| 2 | `POST /v1/accounts` | 201 | 66 | `qa-d331cb12-e89b-4f1d-8aab-59309921f74a` |
| 3 | `POST /v1/accounts` | 201 | 31 | `qa-2c392885-e3bd-4baa-bfd0-4cc94e1534c6` |
| 4 | `POST /v1/auth/token` | 200 | 27 | `qa-d86f4394-ae2a-4b14-aba3-6fd5148482d7` |
| 5 | `POST /v1/conversations` | 201 | 35 | `qa-db1c07cd-5959-4f1b-a33b-cc4448f426ac` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-fd534f79-b7ba-424e-8b9a-394316268d5d` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 20 | `qa-6cfb23e6-3779-4a22-b4be-bec572503ab1` |
| 8 | `DELETE /v1/accounts/me` | 204 | 45 | `qa-49b58868-f669-43d5-aa6e-423ce0b6c61a` |
| 9 | `POST /v1/auth/token` | 401 | 22 | `qa-b87a9956-6a1f-4f73-857e-ad36b9538104` |
| 10 | `POST /v1/auth/token` | 200 | 29 | `qa-2e656541-e77d-48e2-aef7-ffe446125da9` |
| 11 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-abf9bff5-ebde-4840-9711-2e871eee015e` |
| 12 | `POST /v1/auth/token` | 401 | 39 | `qa-a7dc281c-5759-43f7-bae8-520532eea958` |
| 13 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-a2277267-b27d-46ef-a946-52b60708cedf` |
| 14 | `POST /v1/auth/token` | 401 | 8 | `qa-3ba808ad-376b-4bbf-b95f-0fd53bea1144` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cc22697c-dc34-4fae-9bb8-411e95cb3074

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc22697c-dc34-4fae-9bb8-411e95cb3074
Content-Type: application/json

--- request body ---
{"handle":"qa-99fb5a2ece06","displayName":"QA 99fb5a2ece06","password":"****","region":"eu"}

--- response: 201 in 430 ms ---
Date: Sat, 02 Jan 2027 09:19:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc22697c-dc34-4fae-9bb8-411e95cb3074
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Location: /v1/accounts/qa-99fb5a2ece06
X-Served-Region: eu
Content-Length: 181

{"id":"acc_29a91510-0fd5-4e6d-a424-ae772365332c","handle":"qa-99fb5a2ece06","displayName":"QA 99fb5a2ece06","region":"eu","role":"user","createdAt":"2027-01-02T09:19:58.784341987Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d331cb12-e89b-4f1d-8aab-59309921f74a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d331cb12-e89b-4f1d-8aab-59309921f74a
Content-Type: application/json

--- request body ---
{"handle":"qa-229999c624fb","displayName":"QA 229999c624fb","password":"****","region":"eu"}

--- response: 201 in 66 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-d331cb12-e89b-4f1d-8aab-59309921f74a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Location: /v1/accounts/qa-229999c624fb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_24718abf-1fa8-42ec-85e1-b92027e569d8","handle":"qa-229999c624fb","displayName":"QA 229999c624fb","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.180302747Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-2c392885-e3bd-4baa-bfd0-4cc94e1534c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c392885-e3bd-4baa-bfd0-4cc94e1534c6
Content-Type: application/json

--- request body ---
{"handle":"qa-db4475a38338","displayName":"QA db4475a38338","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c392885-e3bd-4baa-bfd0-4cc94e1534c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Location: /v1/accounts/qa-db4475a38338
X-Served-Region: eu
Content-Length: 181

{"id":"acc_94c2e553-82bb-4ada-a587-354bc0bf9b73","handle":"qa-db4475a38338","displayName":"QA db4475a38338","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.236719501Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-d86f4394-ae2a-4b14-aba3-6fd5148482d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d86f4394-ae2a-4b14-aba3-6fd5148482d7
Content-Type: application/json

--- request body ---
{"handle":"qa-99fb5a2ece06","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-d86f4394-ae2a-4b14-aba3-6fd5148482d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29a91510-0fd5-4e6d-a424-ae772365332c"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-db1c07cd-5959-4f1b-a33b-cc4448f426ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db1c07cd-5959-4f1b-a33b-cc4448f426ac
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-229999c624fb","subject":"Error contract","message":"Hi"}

--- response: 201 in 35 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-db1c07cd-5959-4f1b-a33b-cc4448f426ac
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
Location: /v1/conversations/cnv_2b2f2407-7159-4ad5-9f2a-4ec6e296729a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2b2f2407-7159-4ad5-9f2a-4ec6e296729a","subject":"Error contract","status":"open","region":"eu","participants":["qa-99fb5a2ece06","qa-229999c624fb"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:59.337694357Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fd534f79-b7ba-424e-8b9a-394316268d5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd534f79-b7ba-424e-8b9a-394316268d5d
Content-Type: application/json

--- request body ---
{"handle":"qa-db4475a38338","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd534f79-b7ba-424e-8b9a-394316268d5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_94c2e553-82bb-4ada-a587-354bc0bf9b73"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_2b2f2407-7159-4ad5-9f2a-4ec6e296729a/messages
correlation: qa-6cfb23e6-3779-4a22-b4be-bec572503ab1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cfb23e6-3779-4a22-b4be-bec572503ab1
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 20 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6cfb23e6-3779-4a22-b4be-bec572503ab1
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_2b2f2407-7159-4ad5-9f2a-4ec6e296729a/messages","correlationId":"qa-6cfb23e6-3779-4a22-b4be-bec572503ab1"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-49b58868-f669-43d5-aa6e-423ce0b6c61a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49b58868-f669-43d5-aa6e-423ce0b6c61a
Content-Type: application/json

--- response: 204 in 45 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-49b58868-f669-43d5-aa6e-423ce0b6c61a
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
correlation: qa-b87a9956-6a1f-4f73-857e-ad36b9538104

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b87a9956-6a1f-4f73-857e-ad36b9538104
Content-Type: application/json

--- request body ---
{"handle":"qa-db4475a38338","password":"****"}

--- response: 401 in 22 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b87a9956-6a1f-4f73-857e-ad36b9538104
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b87a9956-6a1f-4f73-857e-ad36b9538104"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-2e656541-e77d-48e2-aef7-ffe446125da9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e656541-e77d-48e2-aef7-ffe446125da9
Content-Type: application/json

--- request body ---
{"handle":"qa-229999c624fb","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e656541-e77d-48e2-aef7-ffe446125da9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_24718abf-1fa8-42ec-85e1-b92027e569d8"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-abf9bff5-ebde-4840-9711-2e871eee015e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abf9bff5-ebde-4840-9711-2e871eee015e
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-abf9bff5-ebde-4840-9711-2e871eee015e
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
correlation: qa-a7dc281c-5759-43f7-bae8-520532eea958

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7dc281c-5759-43f7-bae8-520532eea958
Content-Type: application/json

--- request body ---
{"handle":"qa-229999c624fb","password":"****"}

--- response: 401 in 39 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a7dc281c-5759-43f7-bae8-520532eea958
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a7dc281c-5759-43f7-bae8-520532eea958"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a2277267-b27d-46ef-a946-52b60708cedf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2277267-b27d-46ef-a946-52b60708cedf
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a2277267-b27d-46ef-a946-52b60708cedf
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-3ba808ad-376b-4bbf-b95f-0fd53bea1144

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ba808ad-376b-4bbf-b95f-0fd53bea1144
Content-Type: application/json

--- request body ---
{"handle":"qa-99fb5a2ece06","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ba808ad-376b-4bbf-b95f-0fd53bea1144
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3ba808ad-376b-4bbf-b95f-0fd53bea1144"}
```
