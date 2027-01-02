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
| 1 | `POST /v1/accounts` | 201 | 57 | `qa-9e985926-2b18-4673-b3f5-5284c78780f9` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-10c0f3a7-22b2-4aaf-9601-63539a3cde4a` |
| 3 | `POST /v1/accounts` | 201 | 22 | `qa-92524056-9259-4b67-9032-2a34772bc0a0` |
| 4 | `POST /v1/auth/token` | 200 | 28 | `qa-bf4040b8-4cf2-4e31-94cf-f2cce8abe274` |
| 5 | `POST /v1/conversations` | 201 | 15 | `qa-b01879fa-2d4a-4aa6-b58e-e460a342f0c6` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-4457b29f-0258-43c5-a641-c7a9f47ac8fa` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 13 | `qa-69138f8a-ac89-4f67-af67-4b749d324407` |
| 8 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-3aefa54a-f81c-476e-acd0-0b4809f3d195` |
| 9 | `POST /v1/auth/token` | 401 | 18 | `qa-5f0cae38-7390-45ff-8904-7fa486444ddf` |
| 10 | `POST /v1/auth/token` | 200 | 86 | `qa-24345bb4-9a62-47c8-964a-1d66a68d52e6` |
| 11 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-cb037857-4c7e-41fc-a9b9-fbb7668bf603` |
| 12 | `POST /v1/auth/token` | 401 | 17 | `qa-ae15e2de-97e4-442a-ba8e-7d9ab20c8ed5` |
| 13 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-26d2a34b-3371-41ae-9f32-829e010f1090` |
| 14 | `POST /v1/auth/token` | 401 | 16 | `qa-8d2928b8-8c06-4fe7-933c-31132f8dcb5e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9e985926-2b18-4673-b3f5-5284c78780f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e985926-2b18-4673-b3f5-5284c78780f9
Content-Type: application/json

--- request body ---
{"handle":"qa-e4b057ed80d8","displayName":"QA e4b057ed80d8","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e985926-2b18-4673-b3f5-5284c78780f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 9
Location: /v1/accounts/qa-e4b057ed80d8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4725ba02-a12f-43bb-9350-e8366bcc3e25","handle":"qa-e4b057ed80d8","displayName":"QA e4b057ed80d8","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.521529729Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-10c0f3a7-22b2-4aaf-9601-63539a3cde4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10c0f3a7-22b2-4aaf-9601-63539a3cde4a
Content-Type: application/json

--- request body ---
{"handle":"qa-4c26faf134bc","displayName":"QA 4c26faf134bc","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-10c0f3a7-22b2-4aaf-9601-63539a3cde4a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Location: /v1/accounts/qa-4c26faf134bc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d243adc6-0fee-4b26-a8e9-0b9e13600792","handle":"qa-4c26faf134bc","displayName":"QA 4c26faf134bc","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.576527588Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-92524056-9259-4b67-9032-2a34772bc0a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92524056-9259-4b67-9032-2a34772bc0a0
Content-Type: application/json

--- request body ---
{"handle":"qa-b9fde1a98a21","displayName":"QA b9fde1a98a21","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-92524056-9259-4b67-9032-2a34772bc0a0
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
Location: /v1/accounts/qa-b9fde1a98a21
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f509868b-10e5-4b98-be20-62a13a82927b","handle":"qa-b9fde1a98a21","displayName":"QA b9fde1a98a21","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.631361942Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-bf4040b8-4cf2-4e31-94cf-f2cce8abe274

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf4040b8-4cf2-4e31-94cf-f2cce8abe274
Content-Type: application/json

--- request body ---
{"handle":"qa-e4b057ed80d8","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf4040b8-4cf2-4e31-94cf-f2cce8abe274
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4725ba02-a12f-43bb-9350-e8366bcc3e25"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-b01879fa-2d4a-4aa6-b58e-e460a342f0c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b01879fa-2d4a-4aa6-b58e-e460a342f0c6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4c26faf134bc","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-b01879fa-2d4a-4aa6-b58e-e460a342f0c6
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
Location: /v1/conversations/cnv_14808628-bdae-4d38-ae91-f970d75364ef
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_14808628-bdae-4d38-ae91-f970d75364ef","subject":"Error contract","status":"open","region":"eu","participants":["qa-e4b057ed80d8","qa-4c26faf134bc"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:09.705377732Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4457b29f-0258-43c5-a641-c7a9f47ac8fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4457b29f-0258-43c5-a641-c7a9f47ac8fa
Content-Type: application/json

--- request body ---
{"handle":"qa-b9fde1a98a21","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-4457b29f-0258-43c5-a641-c7a9f47ac8fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f509868b-10e5-4b98-be20-62a13a82927b"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_14808628-bdae-4d38-ae91-f970d75364ef/messages
correlation: qa-69138f8a-ac89-4f67-af67-4b749d324407

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69138f8a-ac89-4f67-af67-4b749d324407
Content-Type: application/json

--- response: 403 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69138f8a-ac89-4f67-af67-4b749d324407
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_14808628-bdae-4d38-ae91-f970d75364ef/messages","correlationId":"qa-69138f8a-ac89-4f67-af67-4b749d324407"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3aefa54a-f81c-476e-acd0-0b4809f3d195

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3aefa54a-f81c-476e-acd0-0b4809f3d195
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3aefa54a-f81c-476e-acd0-0b4809f3d195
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
correlation: qa-5f0cae38-7390-45ff-8904-7fa486444ddf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f0cae38-7390-45ff-8904-7fa486444ddf
Content-Type: application/json

--- request body ---
{"handle":"qa-b9fde1a98a21","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5f0cae38-7390-45ff-8904-7fa486444ddf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5f0cae38-7390-45ff-8904-7fa486444ddf"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-24345bb4-9a62-47c8-964a-1d66a68d52e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24345bb4-9a62-47c8-964a-1d66a68d52e6
Content-Type: application/json

--- request body ---
{"handle":"qa-4c26faf134bc","password":"****"}

--- response: 200 in 86 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-24345bb4-9a62-47c8-964a-1d66a68d52e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d243adc6-0fee-4b26-a8e9-0b9e13600792"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cb037857-4c7e-41fc-a9b9-fbb7668bf603

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb037857-4c7e-41fc-a9b9-fbb7668bf603
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cb037857-4c7e-41fc-a9b9-fbb7668bf603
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
correlation: qa-ae15e2de-97e4-442a-ba8e-7d9ab20c8ed5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae15e2de-97e4-442a-ba8e-7d9ab20c8ed5
Content-Type: application/json

--- request body ---
{"handle":"qa-4c26faf134bc","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ae15e2de-97e4-442a-ba8e-7d9ab20c8ed5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ae15e2de-97e4-442a-ba8e-7d9ab20c8ed5"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-26d2a34b-3371-41ae-9f32-829e010f1090

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26d2a34b-3371-41ae-9f32-829e010f1090
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-26d2a34b-3371-41ae-9f32-829e010f1090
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
correlation: qa-8d2928b8-8c06-4fe7-933c-31132f8dcb5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d2928b8-8c06-4fe7-933c-31132f8dcb5e
Content-Type: application/json

--- request body ---
{"handle":"qa-e4b057ed80d8","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d2928b8-8c06-4fe7-933c-31132f8dcb5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8d2928b8-8c06-4fe7-933c-31132f8dcb5e"}
```
