# Transcript: Every operation in the OpenAPI document answers as documented (checked per response)

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#everyOperationConformsToTheOpenApiDocument` |
| Features | FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 23 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 321 | `qa-67be44b0-124b-42a9-883e-b39fcb53031b` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-a1bf5518-6075-422a-9414-332bd1ad62c6` |
| 3 | `GET /health` | 200 | 25 | `qa-3ec690c2-bfc3-4bb8-abca-b672aa56b114` |
| 4 | `POST /v1/auth/token` | 200 | 17 | `qa-e318d972-0f9d-40c3-9bf7-73859a338672` |
| 5 | `GET /v1/accounts/me` | 200 | 11 | `qa-ec7ce433-dc15-4d74-b753-a76add4e3c29` |
| 6 | `PATCH /v1/accounts/me` | 200 | 25 | `qa-fc669218-b288-4793-a428-94ead6029db1` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 12 | `qa-62ada929-bbae-4752-8f2c-c277bb955f3f` |
| 8 | `POST /v1/conversations` | 201 | 13 | `qa-71b95c8c-dc6a-42a0-bce0-54b78ca32e62` |
| 9 | `GET /v1/conversations` | 200 | 11 | `qa-861963c9-31dd-4394-83c9-86ac2fd5a02d` |
| 10 | `POST /v1/auth/token` | 200 | 21 | `qa-26281f3e-d3d6-4914-8385-d13d792e3bd0` |
| 11 | `GET /v1/conversations/{id}` | 200 | 25 | `qa-b2cdc9ff-a9bf-4c87-bf4d-1a3c5e477ed7` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 11 | `qa-a85b5910-3e34-475c-8fab-fa2ff00f9bb2` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 15 | `qa-cc56d402-b1db-4964-b260-5e794f5126dd` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 15 | `qa-3d8a5965-b8db-4a20-b793-7ad2234801fd` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 7 | `qa-38ba5074-4abd-4175-bd37-a781df94ae43` |
| 16 | `GET /v1/credits/balance` | 200 | 8 | `qa-a4b9608d-9e35-4551-a4f1-8b6b846ae532` |
| 17 | `GET /v1/credits/ledger` | 200 | 8 | `qa-51530377-155d-442b-9e82-36fed43e6e87` |
| 18 | `POST /v1/credits/purchases` | 201 | 11 | `qa-79ef9084-01da-43a1-96a6-d9c326de6fd1` |
| 19 | `GET /v1/admin/stats` | 403 | 26 | `qa-a003c46c-058a-42e9-a1fd-fe779ee8eeb5` |
| 20 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-4a190934-e72b-4237-ab5d-86107be0f6b1` |
| 21 | `POST /v1/auth/token` | 401 | 19 | `qa-261e581e-0fd0-456a-ada1-d24d69e24d81` |
| 22 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-d8c78b0b-6234-4244-aafc-506fe1b24ea5` |
| 23 | `POST /v1/auth/token` | 401 | 13 | `qa-b5cb1951-69cc-4cfe-ba2e-53e575120c37` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-67be44b0-124b-42a9-883e-b39fcb53031b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67be44b0-124b-42a9-883e-b39fcb53031b
Content-Type: application/json

--- request body ---
{"handle":"qa-e7d454c6e887","displayName":"QA e7d454c6e887","password":"****","region":"eu"}

--- response: 201 in 321 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-67be44b0-124b-42a9-883e-b39fcb53031b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-e7d454c6e887
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8841915b-1729-4482-938f-542fa33d901a","handle":"qa-e7d454c6e887","displayName":"QA e7d454c6e887","region":"eu","role":"user","createdAt":"2026-12-05T10:53:47.386068339Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a1bf5518-6075-422a-9414-332bd1ad62c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1bf5518-6075-422a-9414-332bd1ad62c6
Content-Type: application/json

--- request body ---
{"handle":"qa-6e39217a69d8","displayName":"QA 6e39217a69d8","password":"****","region":"us"}

--- response: 201 in 45 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1bf5518-6075-422a-9414-332bd1ad62c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-6e39217a69d8
X-Served-Region: us
Content-Length: 181

{"id":"acc_9f8c8580-1d81-448e-8a35-990df745dc12","handle":"qa-6e39217a69d8","displayName":"QA 6e39217a69d8","region":"us","role":"user","createdAt":"2026-12-05T10:53:47.695603249Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-3ec690c2-bfc3-4bb8-abca-b672aa56b114

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ec690c2-bfc3-4bb8-abca-b672aa56b114
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ec690c2-bfc3-4bb8-abca-b672aa56b114
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 95

{"status":"UP","version":"1.0.0","region":"eu","regions":["in","eu","us"],"faultsEnabled":true}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-e318d972-0f9d-40c3-9bf7-73859a338672

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e318d972-0f9d-40c3-9bf7-73859a338672
Content-Type: application/json

--- request body ---
{"handle":"qa-e7d454c6e887","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-e318d972-0f9d-40c3-9bf7-73859a338672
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8841915b-1729-4482-938f-542fa33d901a"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-ec7ce433-dc15-4d74-b753-a76add4e3c29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec7ce433-dc15-4d74-b753-a76add4e3c29
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec7ce433-dc15-4d74-b753-a76add4e3c29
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
Content-Length: 181

{"id":"acc_8841915b-1729-4482-938f-542fa33d901a","handle":"qa-e7d454c6e887","displayName":"QA e7d454c6e887","region":"eu","role":"user","createdAt":"2026-12-05T10:53:47.386068339Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-fc669218-b288-4793-a428-94ead6029db1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc669218-b288-4793-a428-94ead6029db1
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc669218-b288-4793-a428-94ead6029db1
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
Content-Length: 178

{"id":"acc_8841915b-1729-4482-938f-542fa33d901a","handle":"qa-e7d454c6e887","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-05T10:53:47.386068339Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-6e39217a69d8
correlation: qa-62ada929-bbae-4752-8f2c-c277bb955f3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62ada929-bbae-4752-8f2c-c277bb955f3f
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-62ada929-bbae-4752-8f2c-c277bb955f3f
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
Content-Length: 74

{"handle":"qa-6e39217a69d8","displayName":"QA 6e39217a69d8","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-71b95c8c-dc6a-42a0-bce0-54b78ca32e62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71b95c8c-dc6a-42a0-bce0-54b78ca32e62
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6e39217a69d8","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-71b95c8c-dc6a-42a0-bce0-54b78ca32e62
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/conversations/cnv_b3753430-5253-458a-a6ec-930b161679a1
X-Data-Region: us
Content-Length: 238

{"id":"cnv_b3753430-5253-458a-a6ec-930b161679a1","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-e7d454c6e887","qa-6e39217a69d8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:47.919596700Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-861963c9-31dd-4394-83c9-86ac2fd5a02d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-861963c9-31dd-4394-83c9-86ac2fd5a02d
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-861963c9-31dd-4394-83c9-86ac2fd5a02d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 260

{"items":[{"id":"cnv_b3753430-5253-458a-a6ec-930b161679a1","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-e7d454c6e887","qa-6e39217a69d8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:47.919596700Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-26281f3e-d3d6-4914-8385-d13d792e3bd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26281f3e-d3d6-4914-8385-d13d792e3bd0
Content-Type: application/json

--- request body ---
{"handle":"qa-6e39217a69d8","password":"****"}

--- response: 200 in 21 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-26281f3e-d3d6-4914-8385-d13d792e3bd0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9f8c8580-1d81-448e-8a35-990df745dc12"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_b3753430-5253-458a-a6ec-930b161679a1
correlation: qa-b2cdc9ff-a9bf-4c87-bf4d-1a3c5e477ed7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2cdc9ff-a9bf-4c87-bf4d-1a3c5e477ed7
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2cdc9ff-a9bf-4c87-bf4d-1a3c5e477ed7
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
X-Served-Region: us
X-Data-Region: us
Content-Length: 238

{"id":"cnv_b3753430-5253-458a-a6ec-930b161679a1","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-e7d454c6e887","qa-6e39217a69d8"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-05T10:53:47.919596700Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_b3753430-5253-458a-a6ec-930b161679a1/messages
correlation: qa-a85b5910-3e34-475c-8fab-fa2ff00f9bb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a85b5910-3e34-475c-8fab-fa2ff00f9bb2
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-a85b5910-3e34-475c-8fab-fa2ff00f9bb2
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
X-Served-Region: us
Content-Length: 215

{"items":[{"id":"msg_24fce7a6-e894-42c7-a095-b7c4caa91666","conversationId":"cnv_b3753430-5253-458a-a6ec-930b161679a1","sender":"qa-e7d454c6e887","body":"Hi","createdAt":"2026-12-05T10:53:47.919622940Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_b3753430-5253-458a-a6ec-930b161679a1/messages
correlation: qa-cc56d402-b1db-4964-b260-5e794f5126dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc56d402-b1db-4964-b260-5e794f5126dd
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc56d402-b1db-4964-b260-5e794f5126dd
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
X-Served-Region: us
Content-Length: 196

{"id":"msg_42421052-0e27-42dd-a0de-1062e4d1bfa1","conversationId":"cnv_b3753430-5253-458a-a6ec-930b161679a1","sender":"qa-6e39217a69d8","body":"Reply","createdAt":"2026-12-05T10:53:48.064538507Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_b3753430-5253-458a-a6ec-930b161679a1/read
correlation: qa-3d8a5965-b8db-4a20-b793-7ad2234801fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d8a5965-b8db-4a20-b793-7ad2234801fd
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d8a5965-b8db-4a20-b793-7ad2234801fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 77

{"conversationId":"cnv_b3753430-5253-458a-a6ec-930b161679a1","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_b3753430-5253-458a-a6ec-930b161679a1/close
correlation: qa-38ba5074-4abd-4175-bd37-a781df94ae43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38ba5074-4abd-4175-bd37-a781df94ae43
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-38ba5074-4abd-4175-bd37-a781df94ae43
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_b3753430-5253-458a-a6ec-930b161679a1","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-e7d454c6e887","qa-6e39217a69d8"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-05T10:53:47.919596700Z","closedAt":"2026-12-05T10:53:48.118177447Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-a4b9608d-9e35-4551-a4f1-8b6b846ae532

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4b9608d-9e35-4551-a4f1-8b6b846ae532
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4b9608d-9e35-4551-a4f1-8b6b846ae532
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 89

{"balance":4,"currency":"credits","accountId":"acc_8841915b-1729-4482-938f-542fa33d901a"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-51530377-155d-442b-9e82-36fed43e6e87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51530377-155d-442b-9e82-36fed43e6e87
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-51530377-155d-442b-9e82-36fed43e6e87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 393

{"items":[{"id":"led_045f37ff-6523-4f2d-bd28-e7ca0fa6f374","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-05T10:53:47.386078164Z"},{"id":"led_64c0c49a-4dd4-4add-9e54-4a78daedc696","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_b3753430-5253-458a-a6ec-930b161679a1","createdAt":"2026-12-05T10:53:47.919563541Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-79ef9084-01da-43a1-96a6-d9c326de6fd1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-85710472c73441538d3eb5b1908637e9
X-Correlation-Id: qa-79ef9084-01da-43a1-96a6-d9c326de6fd1
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-79ef9084-01da-43a1-96a6-d9c326de6fd1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/credits/purchases/pur_6955f7c9-3ee9-4d29-8c4d-5f978c53e8c8
Content-Length: 144

{"id":"pur_6955f7c9-3ee9-4d29-8c4d-5f978c53e8c8","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-05T10:53:48.177020069Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-a003c46c-058a-42e9-a1fd-fe779ee8eeb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a003c46c-058a-42e9-a1fd-fe779ee8eeb5
Content-Type: application/json

--- response: 403 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a003c46c-058a-42e9-a1fd-fe779ee8eeb5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 215

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-a003c46c-058a-42e9-a1fd-fe779ee8eeb5"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4a190934-e72b-4237-ab5d-86107be0f6b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a190934-e72b-4237-ab5d-86107be0f6b1
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4a190934-e72b-4237-ab5d-86107be0f6b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: us
```

## 21. POST /v1/auth/token

```text
#21 POST http://localhost:7070/v1/auth/token
correlation: qa-261e581e-0fd0-456a-ada1-d24d69e24d81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-261e581e-0fd0-456a-ada1-d24d69e24d81
Content-Type: application/json

--- request body ---
{"handle":"qa-6e39217a69d8","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-261e581e-0fd0-456a-ada1-d24d69e24d81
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-261e581e-0fd0-456a-ada1-d24d69e24d81"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d8c78b0b-6234-4244-aafc-506fe1b24ea5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8c78b0b-6234-4244-aafc-506fe1b24ea5
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d8c78b0b-6234-4244-aafc-506fe1b24ea5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 48
RateLimit-Reset: 10
X-Served-Region: eu
```

## 23. POST /v1/auth/token

```text
#23 POST http://localhost:7070/v1/auth/token
correlation: qa-b5cb1951-69cc-4cfe-ba2e-53e575120c37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5cb1951-69cc-4cfe-ba2e-53e575120c37
Content-Type: application/json

--- request body ---
{"handle":"qa-e7d454c6e887","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5cb1951-69cc-4cfe-ba2e-53e575120c37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b5cb1951-69cc-4cfe-ba2e-53e575120c37"}
```
