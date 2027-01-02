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
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-46d673b9-1781-4de0-a1d4-070ca96c0528` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-3d33c14e-f643-4079-b064-cc9f8d810ee1` |
| 3 | `POST /v1/accounts` | 201 | 28 | `qa-689ea9b8-0ecb-4835-bdf8-90ee4ee80327` |
| 4 | `POST /v1/auth/token` | 200 | 19 | `qa-6c530e17-dc6d-4d67-bcc4-2cc9d4ed93c0` |
| 5 | `POST /v1/conversations` | 201 | 15 | `qa-ddd952fb-a8aa-4a2d-93f0-76f978cdc2b7` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-f8225a9c-82c2-4257-a61d-9dca0bd6553e` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 12 | `qa-7a6cffe9-0f03-4ef3-813e-0674832a81ab` |
| 8 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-ddbb302c-39cc-482d-84b4-007569f973c7` |
| 9 | `POST /v1/auth/token` | 401 | 29 | `qa-06c37b85-7e05-4185-8034-23112016a74a` |
| 10 | `POST /v1/auth/token` | 200 | 37 | `qa-c3c491ac-05ed-44f8-b969-fef01a08134d` |
| 11 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-d9bd04f8-d657-4e7c-a551-5aeb54a3d467` |
| 12 | `POST /v1/auth/token` | 401 | 28 | `qa-dc966a00-71f0-476e-b866-789ab83f3d55` |
| 13 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-a83430fd-a007-49a2-a71c-89a8ab7472af` |
| 14 | `POST /v1/auth/token` | 401 | 23 | `qa-fb5babf5-ce8b-4320-965c-29dbf241d670` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-46d673b9-1781-4de0-a1d4-070ca96c0528

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46d673b9-1781-4de0-a1d4-070ca96c0528
Content-Type: application/json

--- request body ---
{"handle":"qa-3aa6b6356e63","displayName":"QA 3aa6b6356e63","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-46d673b9-1781-4de0-a1d4-070ca96c0528
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Location: /v1/accounts/qa-3aa6b6356e63
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7b997706-f486-4ada-b708-57d360faee20","handle":"qa-3aa6b6356e63","displayName":"QA 3aa6b6356e63","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.543941549Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3d33c14e-f643-4079-b064-cc9f8d810ee1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d33c14e-f643-4079-b064-cc9f8d810ee1
Content-Type: application/json

--- request body ---
{"handle":"qa-b17b5190cf63","displayName":"QA b17b5190cf63","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d33c14e-f643-4079-b064-cc9f8d810ee1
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
Location: /v1/accounts/qa-b17b5190cf63
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0844310e-5ae7-4f5e-a85b-8a4c902712e3","handle":"qa-b17b5190cf63","displayName":"QA b17b5190cf63","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.607458125Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-689ea9b8-0ecb-4835-bdf8-90ee4ee80327

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-689ea9b8-0ecb-4835-bdf8-90ee4ee80327
Content-Type: application/json

--- request body ---
{"handle":"qa-182529dafaba","displayName":"QA 182529dafaba","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-689ea9b8-0ecb-4835-bdf8-90ee4ee80327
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
Location: /v1/accounts/qa-182529dafaba
X-Served-Region: eu
Content-Length: 181

{"id":"acc_79faa8c4-5264-42d4-86a5-80b04f826ee6","handle":"qa-182529dafaba","displayName":"QA 182529dafaba","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.650705772Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-6c530e17-dc6d-4d67-bcc4-2cc9d4ed93c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c530e17-dc6d-4d67-bcc4-2cc9d4ed93c0
Content-Type: application/json

--- request body ---
{"handle":"qa-3aa6b6356e63","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c530e17-dc6d-4d67-bcc4-2cc9d4ed93c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b997706-f486-4ada-b708-57d360faee20"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-ddd952fb-a8aa-4a2d-93f0-76f978cdc2b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddd952fb-a8aa-4a2d-93f0-76f978cdc2b7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b17b5190cf63","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddd952fb-a8aa-4a2d-93f0-76f978cdc2b7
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
Location: /v1/conversations/cnv_320dd61b-bf1b-4551-be97-62c2046dbafb
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_320dd61b-bf1b-4551-be97-62c2046dbafb","subject":"Error contract","status":"open","region":"eu","participants":["qa-3aa6b6356e63","qa-b17b5190cf63"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:09.729098758Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f8225a9c-82c2-4257-a61d-9dca0bd6553e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8225a9c-82c2-4257-a61d-9dca0bd6553e
Content-Type: application/json

--- request body ---
{"handle":"qa-182529dafaba","password":"****"}

--- response: 200 in 34 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8225a9c-82c2-4257-a61d-9dca0bd6553e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_79faa8c4-5264-42d4-86a5-80b04f826ee6"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_320dd61b-bf1b-4551-be97-62c2046dbafb/messages
correlation: qa-7a6cffe9-0f03-4ef3-813e-0674832a81ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a6cffe9-0f03-4ef3-813e-0674832a81ab
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a6cffe9-0f03-4ef3-813e-0674832a81ab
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_320dd61b-bf1b-4551-be97-62c2046dbafb/messages","correlationId":"qa-7a6cffe9-0f03-4ef3-813e-0674832a81ab"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ddbb302c-39cc-482d-84b4-007569f973c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddbb302c-39cc-482d-84b4-007569f973c7
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ddbb302c-39cc-482d-84b4-007569f973c7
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
correlation: qa-06c37b85-7e05-4185-8034-23112016a74a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06c37b85-7e05-4185-8034-23112016a74a
Content-Type: application/json

--- request body ---
{"handle":"qa-182529dafaba","password":"****"}

--- response: 401 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06c37b85-7e05-4185-8034-23112016a74a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-06c37b85-7e05-4185-8034-23112016a74a"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-c3c491ac-05ed-44f8-b969-fef01a08134d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3c491ac-05ed-44f8-b969-fef01a08134d
Content-Type: application/json

--- request body ---
{"handle":"qa-b17b5190cf63","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3c491ac-05ed-44f8-b969-fef01a08134d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0844310e-5ae7-4f5e-a85b-8a4c902712e3"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d9bd04f8-d657-4e7c-a551-5aeb54a3d467

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9bd04f8-d657-4e7c-a551-5aeb54a3d467
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d9bd04f8-d657-4e7c-a551-5aeb54a3d467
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
correlation: qa-dc966a00-71f0-476e-b866-789ab83f3d55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc966a00-71f0-476e-b866-789ab83f3d55
Content-Type: application/json

--- request body ---
{"handle":"qa-b17b5190cf63","password":"****"}

--- response: 401 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc966a00-71f0-476e-b866-789ab83f3d55
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dc966a00-71f0-476e-b866-789ab83f3d55"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a83430fd-a007-49a2-a71c-89a8ab7472af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a83430fd-a007-49a2-a71c-89a8ab7472af
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a83430fd-a007-49a2-a71c-89a8ab7472af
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
correlation: qa-fb5babf5-ce8b-4320-965c-29dbf241d670

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb5babf5-ce8b-4320-965c-29dbf241d670
Content-Type: application/json

--- request body ---
{"handle":"qa-3aa6b6356e63","password":"****"}

--- response: 401 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb5babf5-ce8b-4320-965c-29dbf241d670
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fb5babf5-ce8b-4320-965c-29dbf241d670"}
```
