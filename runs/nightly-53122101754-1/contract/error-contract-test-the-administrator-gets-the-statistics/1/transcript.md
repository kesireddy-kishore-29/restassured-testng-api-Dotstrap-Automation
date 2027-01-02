# Transcript: The administrator gets the service statistics

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#theAdministratorGetsTheStatistics` |
| Features | FEAT-AUTHZ-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-583a94ad-bb0e-4947-9f46-db5f8ca7cec6` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-5fcb57b2-d5f2-494d-9b57-4ecd2beb98ea` |
| 3 | `POST /v1/auth/token` | 200 | 13 | `qa-55eec5d5-75f1-4358-a79d-3f33c08c2f5e` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-04ef0a76-e14f-496c-890b-2d63560fa680` |
| 5 | `POST /v1/auth/token` | 200 | 38 | `qa-59be3367-fcc4-4796-a5f5-0ebc4a3301e6` |
| 6 | `GET /v1/admin/stats` | 200 | 27 | `qa-506d49b8-5cbe-4750-835e-f4844a2d18ff` |
| 7 | `POST /v1/auth/token` | 200 | 19 | `qa-95b75eef-420a-408e-8d3e-debf8dff9ad4` |
| 8 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-ce00d7b8-4e6b-4e1d-8010-8ed57cef1b0d` |
| 9 | `POST /v1/auth/token` | 401 | 32 | `qa-65c2dbcb-43dd-4f07-8076-41c89071ce37` |
| 10 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-f2982979-c508-4091-b5fb-e2bbb1ccbbc6` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-264c1c65-83d5-44a1-a2a3-3fbea07e23e6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-583a94ad-bb0e-4947-9f46-db5f8ca7cec6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-583a94ad-bb0e-4947-9f46-db5f8ca7cec6
Content-Type: application/json

--- request body ---
{"handle":"qa-3790f2f7de8f","displayName":"QA 3790f2f7de8f","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-583a94ad-bb0e-4947-9f46-db5f8ca7cec6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 6
Location: /v1/accounts/qa-3790f2f7de8f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_19fa24cf-dc5c-4981-a4b4-ed7dfab9da8e","handle":"qa-3790f2f7de8f","displayName":"QA 3790f2f7de8f","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.932139115Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5fcb57b2-d5f2-494d-9b57-4ecd2beb98ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fcb57b2-d5f2-494d-9b57-4ecd2beb98ea
Content-Type: application/json

--- request body ---
{"handle":"qa-7c93f7665833","displayName":"QA 7c93f7665833","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fcb57b2-d5f2-494d-9b57-4ecd2beb98ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 6
Location: /v1/accounts/qa-7c93f7665833
X-Served-Region: eu
Content-Length: 181

{"id":"acc_96a36bc6-9dc7-4c27-a7bf-c0311abd18c9","handle":"qa-7c93f7665833","displayName":"QA 7c93f7665833","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.955445717Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-55eec5d5-75f1-4358-a79d-3f33c08c2f5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55eec5d5-75f1-4358-a79d-3f33c08c2f5e
Content-Type: application/json

--- request body ---
{"handle":"qa-3790f2f7de8f","password":"****"}

--- response: 200 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-55eec5d5-75f1-4358-a79d-3f33c08c2f5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_19fa24cf-dc5c-4981-a4b4-ed7dfab9da8e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-04ef0a76-e14f-496c-890b-2d63560fa680

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04ef0a76-e14f-496c-890b-2d63560fa680
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7c93f7665833","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-04ef0a76-e14f-496c-890b-2d63560fa680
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
Location: /v1/conversations/cnv_a8097d9b-515b-409b-a448-402dbcb5122b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a8097d9b-515b-409b-a448-402dbcb5122b","subject":"Error contract","status":"open","region":"eu","participants":["qa-3790f2f7de8f","qa-7c93f7665833"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:12.993853045Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-59be3367-fcc4-4796-a5f5-0ebc4a3301e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59be3367-fcc4-4796-a5f5-0ebc4a3301e6
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 38 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-59be3367-fcc4-4796-a5f5-0ebc4a3301e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bb78ea3e-0500-44a9-a9e6-22292c37bfc5"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-506d49b8-5cbe-4750-835e-f4844a2d18ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-506d49b8-5cbe-4750-835e-f4844a2d18ff
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-506d49b8-5cbe-4750-835e-f4844a2d18ff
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
Content-Length: 46

{"accounts":9,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-95b75eef-420a-408e-8d3e-debf8dff9ad4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95b75eef-420a-408e-8d3e-debf8dff9ad4
Content-Type: application/json

--- request body ---
{"handle":"qa-7c93f7665833","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-95b75eef-420a-408e-8d3e-debf8dff9ad4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_96a36bc6-9dc7-4c27-a7bf-c0311abd18c9"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ce00d7b8-4e6b-4e1d-8010-8ed57cef1b0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce00d7b8-4e6b-4e1d-8010-8ed57cef1b0d
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ce00d7b8-4e6b-4e1d-8010-8ed57cef1b0d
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-65c2dbcb-43dd-4f07-8076-41c89071ce37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65c2dbcb-43dd-4f07-8076-41c89071ce37
Content-Type: application/json

--- request body ---
{"handle":"qa-7c93f7665833","password":"****"}

--- response: 401 in 32 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-65c2dbcb-43dd-4f07-8076-41c89071ce37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-65c2dbcb-43dd-4f07-8076-41c89071ce37"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f2982979-c508-4091-b5fb-e2bbb1ccbbc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2982979-c508-4091-b5fb-e2bbb1ccbbc6
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f2982979-c508-4091-b5fb-e2bbb1ccbbc6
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-264c1c65-83d5-44a1-a2a3-3fbea07e23e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-264c1c65-83d5-44a1-a2a3-3fbea07e23e6
Content-Type: application/json

--- request body ---
{"handle":"qa-3790f2f7de8f","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-264c1c65-83d5-44a1-a2a3-3fbea07e23e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-264c1c65-83d5-44a1-a2a3-3fbea07e23e6"}
```
