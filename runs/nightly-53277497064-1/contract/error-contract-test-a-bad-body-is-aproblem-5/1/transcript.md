# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-75a2da0d-bd00-4d5a-936d-9a99c6263033` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-aa233d50-5404-4fad-bec8-5c7807094c4c` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-6f2eb36a-28ce-40eb-bbce-9d1179e82509` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-6cfa5966-e32c-4639-90e0-ec049462b889` |
| 5 | `POST /v1/accounts` | 422 | 14 | `qa-49666341-e79f-4edd-a0bd-ac23dccdab25` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-1fcc2a6a-946e-46f9-8139-a692ff982f9c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-5c0cf9c3-c49d-490b-846a-92dbbcfac1ca` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-9c3b2fd7-a9d4-4585-8edf-d7a85bae6a8f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-a25dd31e-e07b-449e-8f19-f624c3e59428` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-80597b43-04ff-4e7a-90e8-26e58ccfa92a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-75a2da0d-bd00-4d5a-936d-9a99c6263033

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75a2da0d-bd00-4d5a-936d-9a99c6263033
Content-Type: application/json

--- request body ---
{"handle":"qa-f1357cebec00","displayName":"QA f1357cebec00","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-75a2da0d-bd00-4d5a-936d-9a99c6263033
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 9
Location: /v1/accounts/qa-f1357cebec00
X-Served-Region: eu
Content-Length: 181

{"id":"acc_862fd88a-95ad-4671-a170-7892d9058394","handle":"qa-f1357cebec00","displayName":"QA f1357cebec00","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.456935807Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-aa233d50-5404-4fad-bec8-5c7807094c4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa233d50-5404-4fad-bec8-5c7807094c4c
Content-Type: application/json

--- request body ---
{"handle":"qa-e564c717fcea","displayName":"QA e564c717fcea","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa233d50-5404-4fad-bec8-5c7807094c4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 9
Location: /v1/accounts/qa-e564c717fcea
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d800d04f-8a2d-49bc-a097-d33c03fb7484","handle":"qa-e564c717fcea","displayName":"QA e564c717fcea","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.504132266Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6f2eb36a-28ce-40eb-bbce-9d1179e82509

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f2eb36a-28ce-40eb-bbce-9d1179e82509
Content-Type: application/json

--- request body ---
{"handle":"qa-f1357cebec00","password":"****"}

--- response: 200 in 37 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f2eb36a-28ce-40eb-bbce-9d1179e82509
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_862fd88a-95ad-4671-a170-7892d9058394"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6cfa5966-e32c-4639-90e0-ec049462b889

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cfa5966-e32c-4639-90e0-ec049462b889
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e564c717fcea","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cfa5966-e32c-4639-90e0-ec049462b889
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
Location: /v1/conversations/cnv_eab80c45-ccc9-4408-9813-bcae78de5621
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_eab80c45-ccc9-4408-9813-bcae78de5621","subject":"Error contract","status":"open","region":"eu","participants":["qa-f1357cebec00","qa-e564c717fcea"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:00.591116289Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-49666341-e79f-4edd-a0bd-ac23dccdab25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49666341-e79f-4edd-a0bd-ac23dccdab25
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-49666341-e79f-4edd-a0bd-ac23dccdab25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 9
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-49666341-e79f-4edd-a0bd-ac23dccdab25","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1fcc2a6a-946e-46f9-8139-a692ff982f9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fcc2a6a-946e-46f9-8139-a692ff982f9c
Content-Type: application/json

--- request body ---
{"handle":"qa-e564c717fcea","password":"****"}

--- response: 200 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-1fcc2a6a-946e-46f9-8139-a692ff982f9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d800d04f-8a2d-49bc-a097-d33c03fb7484"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5c0cf9c3-c49d-490b-846a-92dbbcfac1ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c0cf9c3-c49d-490b-846a-92dbbcfac1ca
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5c0cf9c3-c49d-490b-846a-92dbbcfac1ca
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
correlation: qa-9c3b2fd7-a9d4-4585-8edf-d7a85bae6a8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c3b2fd7-a9d4-4585-8edf-d7a85bae6a8f
Content-Type: application/json

--- request body ---
{"handle":"qa-e564c717fcea","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c3b2fd7-a9d4-4585-8edf-d7a85bae6a8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c3b2fd7-a9d4-4585-8edf-d7a85bae6a8f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a25dd31e-e07b-449e-8f19-f624c3e59428

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a25dd31e-e07b-449e-8f19-f624c3e59428
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a25dd31e-e07b-449e-8f19-f624c3e59428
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
correlation: qa-80597b43-04ff-4e7a-90e8-26e58ccfa92a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80597b43-04ff-4e7a-90e8-26e58ccfa92a
Content-Type: application/json

--- request body ---
{"handle":"qa-f1357cebec00","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80597b43-04ff-4e7a-90e8-26e58ccfa92a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80597b43-04ff-4e7a-90e8-26e58ccfa92a"}
```
