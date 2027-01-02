# Transcript: Two people start a conversation and exchange messages

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#twoPeopleExchangeMessages` |
| Features | FEAT-CONV-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 348 | `qa-fde1f878-793e-4825-b66d-7aa7bfbb460a` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-b464f5d1-f35b-4443-a485-dd565899d191` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-e7e7d1c5-2222-4749-93e5-3968dec847be` |
| 4 | `POST /v1/conversations` | 201 | 52 | `qa-a3a06437-8b4d-4bd7-9d3c-00c341b438ae` |
| 5 | `POST /v1/auth/token` | 200 | 33 | `qa-17a64d40-e4c8-401c-9631-8f73fba36e20` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 48 | `qa-2f65c937-0cc7-41dc-b4e7-724b3d556d02` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 28 | `qa-97d757e1-8fe5-403e-aff6-39f89c4fccf4` |
| 8 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-4353690d-aed9-4fb5-b47d-72029000f9b7` |
| 9 | `POST /v1/auth/token` | 401 | 11 | `qa-3c6ba419-488a-4f62-bee3-146075568bf9` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-6a59d8e8-4c4e-40bb-b1a8-ed7ac4d900ae` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-9448ca0c-afff-4a42-a82f-be1e7791a5cf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fde1f878-793e-4825-b66d-7aa7bfbb460a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fde1f878-793e-4825-b66d-7aa7bfbb460a
Content-Type: application/json

--- request body ---
{"handle":"qa-c46d5e661fe1","displayName":"QA c46d5e661fe1","password":"****","region":"eu"}

--- response: 201 in 348 ms ---
Date: Fri, 01 Jan 2027 09:55:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-fde1f878-793e-4825-b66d-7aa7bfbb460a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-c46d5e661fe1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_da4f45e1-d0e7-4c38-ace4-d54d5d67251d","handle":"qa-c46d5e661fe1","displayName":"QA c46d5e661fe1","region":"eu","role":"user","createdAt":"2027-01-01T09:55:06.607941808Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b464f5d1-f35b-4443-a485-dd565899d191

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b464f5d1-f35b-4443-a485-dd565899d191
Content-Type: application/json

--- request body ---
{"handle":"qa-e27955f6a7d2","displayName":"QA e27955f6a7d2","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Fri, 01 Jan 2027 09:55:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-b464f5d1-f35b-4443-a485-dd565899d191
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-e27955f6a7d2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c6f4d101-15bd-4547-86dd-de79ba2386ed","handle":"qa-e27955f6a7d2","displayName":"QA e27955f6a7d2","region":"eu","role":"user","createdAt":"2027-01-01T09:55:06.950902658Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e7e7d1c5-2222-4749-93e5-3968dec847be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7e7d1c5-2222-4749-93e5-3968dec847be
Content-Type: application/json

--- request body ---
{"handle":"qa-c46d5e661fe1","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7e7d1c5-2222-4749-93e5-3968dec847be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_da4f45e1-d0e7-4c38-ace4-d54d5d67251d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a3a06437-8b4d-4bd7-9d3c-00c341b438ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3a06437-8b4d-4bd7-9d3c-00c341b438ae
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e27955f6a7d2","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 52 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3a06437-8b4d-4bd7-9d3c-00c341b438ae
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
Location: /v1/conversations/cnv_32fe43e0-dc3f-4ebf-8b5d-aaa581739896
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_32fe43e0-dc3f-4ebf-8b5d-aaa581739896","subject":"Lunch?","status":"open","region":"eu","participants":["qa-c46d5e661fe1","qa-e27955f6a7d2"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:07.068161954Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-17a64d40-e4c8-401c-9631-8f73fba36e20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17a64d40-e4c8-401c-9631-8f73fba36e20
Content-Type: application/json

--- request body ---
{"handle":"qa-e27955f6a7d2","password":"****"}

--- response: 200 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-17a64d40-e4c8-401c-9631-8f73fba36e20
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c6f4d101-15bd-4547-86dd-de79ba2386ed"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_32fe43e0-dc3f-4ebf-8b5d-aaa581739896/messages
correlation: qa-2f65c937-0cc7-41dc-b4e7-724b3d556d02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f65c937-0cc7-41dc-b4e7-724b3d556d02
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 48 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f65c937-0cc7-41dc-b4e7-724b3d556d02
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
Content-Length: 203

{"id":"msg_beb37ef1-6e43-4bbc-b00b-a7732cff0a98","conversationId":"cnv_32fe43e0-dc3f-4ebf-8b5d-aaa581739896","sender":"qa-e27955f6a7d2","body":"Friday works","createdAt":"2027-01-01T09:55:07.218859051Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_32fe43e0-dc3f-4ebf-8b5d-aaa581739896/messages
correlation: qa-97d757e1-8fe5-403e-aff6-39f89c4fccf4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97d757e1-8fe5-403e-aff6-39f89c4fccf4
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-97d757e1-8fe5-403e-aff6-39f89c4fccf4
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
Content-Length: 432

{"items":[{"id":"msg_1db498b3-916c-470e-b5a6-5ec7337cfc1c","conversationId":"cnv_32fe43e0-dc3f-4ebf-8b5d-aaa581739896","sender":"qa-c46d5e661fe1","body":"Free on Friday?","createdAt":"2027-01-01T09:55:07.068388482Z"},{"id":"msg_beb37ef1-6e43-4bbc-b00b-a7732cff0a98","conversationId":"cnv_32fe43e0-dc3f-4ebf-8b5d-aaa581739896","sender":"qa-e27955f6a7d2","body":"Friday works","createdAt":"2027-01-01T09:55:07.218859051Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4353690d-aed9-4fb5-b47d-72029000f9b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4353690d-aed9-4fb5-b47d-72029000f9b7
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4353690d-aed9-4fb5-b47d-72029000f9b7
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
correlation: qa-3c6ba419-488a-4f62-bee3-146075568bf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c6ba419-488a-4f62-bee3-146075568bf9
Content-Type: application/json

--- request body ---
{"handle":"qa-e27955f6a7d2","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c6ba419-488a-4f62-bee3-146075568bf9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3c6ba419-488a-4f62-bee3-146075568bf9"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6a59d8e8-4c4e-40bb-b1a8-ed7ac4d900ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a59d8e8-4c4e-40bb-b1a8-ed7ac4d900ae
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6a59d8e8-4c4e-40bb-b1a8-ed7ac4d900ae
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
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-9448ca0c-afff-4a42-a82f-be1e7791a5cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9448ca0c-afff-4a42-a82f-be1e7791a5cf
Content-Type: application/json

--- request body ---
{"handle":"qa-c46d5e661fe1","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9448ca0c-afff-4a42-a82f-be1e7791a5cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9448ca0c-afff-4a42-a82f-be1e7791a5cf"}
```
