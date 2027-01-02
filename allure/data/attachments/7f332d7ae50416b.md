# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-272e3add-32dc-485e-afcb-133c8cacc1a1` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-a9f989c7-6e07-4f63-bdc9-36dc7d068850` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-e780518e-7262-47fb-a7e8-ea7c4ac5896c` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-cd6b921e-2f3d-42f0-84aa-72684fae991a` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 10 | `qa-01ea0e19-2868-457d-87b6-aa582dfc96bf` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-ccd2512c-169a-4502-9210-f7422e3c1111` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-3dad9229-0379-447d-9a8a-a7afaeb43002` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-b1155418-3c77-434d-85fe-418097d52d9a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-9374f9ce-ad5d-42ec-9120-265082989467` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-1e1a673a-778a-4c15-b27e-1e5e3b8c023d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-272e3add-32dc-485e-afcb-133c8cacc1a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-272e3add-32dc-485e-afcb-133c8cacc1a1
Content-Type: application/json

--- request body ---
{"handle":"qa-0fe9940d6f16","displayName":"QA 0fe9940d6f16","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-272e3add-32dc-485e-afcb-133c8cacc1a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 8
Location: /v1/accounts/qa-0fe9940d6f16
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f14295a6-d1ce-4d25-908e-fdb4913ff441","handle":"qa-0fe9940d6f16","displayName":"QA 0fe9940d6f16","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.992308046Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a9f989c7-6e07-4f63-bdc9-36dc7d068850

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9f989c7-6e07-4f63-bdc9-36dc7d068850
Content-Type: application/json

--- request body ---
{"handle":"qa-d87cba476d77","displayName":"QA d87cba476d77","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9f989c7-6e07-4f63-bdc9-36dc7d068850
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 8
Location: /v1/accounts/qa-d87cba476d77
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5fc97669-cfb5-4776-832b-885bdcd9cb74","handle":"qa-d87cba476d77","displayName":"QA d87cba476d77","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.038963376Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e780518e-7262-47fb-a7e8-ea7c4ac5896c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e780518e-7262-47fb-a7e8-ea7c4ac5896c
Content-Type: application/json

--- request body ---
{"handle":"qa-0fe9940d6f16","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-e780518e-7262-47fb-a7e8-ea7c4ac5896c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f14295a6-d1ce-4d25-908e-fdb4913ff441"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cd6b921e-2f3d-42f0-84aa-72684fae991a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd6b921e-2f3d-42f0-84aa-72684fae991a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d87cba476d77","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd6b921e-2f3d-42f0-84aa-72684fae991a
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
Location: /v1/conversations/cnv_d7cb58b2-fcb0-43b4-8ac2-ca8a5bf13329
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d7cb58b2-fcb0-43b4-8ac2-ca8a5bf13329","subject":"Error contract","status":"open","region":"eu","participants":["qa-0fe9940d6f16","qa-d87cba476d77"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.109026855Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_d7cb58b2-fcb0-43b4-8ac2-ca8a5bf13329/read
correlation: qa-01ea0e19-2868-457d-87b6-aa582dfc96bf

--- request headers ---
Accept: application/json
X-Fault-Key: 55c95d02-db40-47a3-acfb-ad286f942c76
X-Fault: unavailable-once
X-Correlation-Id: qa-01ea0e19-2868-457d-87b6-aa582dfc96bf
Content-Type: application/json

--- response: 503 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-01ea0e19-2868-457d-87b6-aa582dfc96bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_d7cb58b2-fcb0-43b4-8ac2-ca8a5bf13329/read","correlationId":"qa-01ea0e19-2868-457d-87b6-aa582dfc96bf"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ccd2512c-169a-4502-9210-f7422e3c1111

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccd2512c-169a-4502-9210-f7422e3c1111
Content-Type: application/json

--- request body ---
{"handle":"qa-d87cba476d77","password":"****"}

--- response: 200 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccd2512c-169a-4502-9210-f7422e3c1111
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5fc97669-cfb5-4776-832b-885bdcd9cb74"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3dad9229-0379-447d-9a8a-a7afaeb43002

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3dad9229-0379-447d-9a8a-a7afaeb43002
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3dad9229-0379-447d-9a8a-a7afaeb43002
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
correlation: qa-b1155418-3c77-434d-85fe-418097d52d9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1155418-3c77-434d-85fe-418097d52d9a
Content-Type: application/json

--- request body ---
{"handle":"qa-d87cba476d77","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1155418-3c77-434d-85fe-418097d52d9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b1155418-3c77-434d-85fe-418097d52d9a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9374f9ce-ad5d-42ec-9120-265082989467

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9374f9ce-ad5d-42ec-9120-265082989467
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9374f9ce-ad5d-42ec-9120-265082989467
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
correlation: qa-1e1a673a-778a-4c15-b27e-1e5e3b8c023d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e1a673a-778a-4c15-b27e-1e5e3b8c023d
Content-Type: application/json

--- request body ---
{"handle":"qa-0fe9940d6f16","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e1a673a-778a-4c15-b27e-1e5e3b8c023d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1e1a673a-778a-4c15-b27e-1e5e3b8c023d"}
```
