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
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-8b0f0dd7-ce6b-4db1-b9e7-8d4d760ed53f` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-e705b53c-5211-4de2-a04f-4e8e8ca0f8b2` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-8be20f02-e915-450b-af10-61678dae1669` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-38ba0899-3b39-4722-91d5-522578815e30` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 31 | `qa-55339398-9498-4bae-9a45-741547a79902` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-e555cd21-300b-4542-afd1-ff6d50bc45bc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-a232cb67-d314-49eb-b357-f6ede6eec9ae` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-4b4bb2cf-a4fd-439e-be39-739db3deb128` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-7f72b720-f42a-4222-bdeb-34c7b000f39c` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-fab58cde-9531-45c1-9257-f5cd447ce0a0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8b0f0dd7-ce6b-4db1-b9e7-8d4d760ed53f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b0f0dd7-ce6b-4db1-b9e7-8d4d760ed53f
Content-Type: application/json

--- request body ---
{"handle":"qa-4e1be254f7b1","displayName":"QA 4e1be254f7b1","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b0f0dd7-ce6b-4db1-b9e7-8d4d760ed53f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 9
Location: /v1/accounts/qa-4e1be254f7b1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_35a790d5-72e1-44bd-a6b2-3e43b69b74fa","handle":"qa-4e1be254f7b1","displayName":"QA 4e1be254f7b1","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.469667774Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e705b53c-5211-4de2-a04f-4e8e8ca0f8b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e705b53c-5211-4de2-a04f-4e8e8ca0f8b2
Content-Type: application/json

--- request body ---
{"handle":"qa-e9aac72eba7c","displayName":"QA e9aac72eba7c","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e705b53c-5211-4de2-a04f-4e8e8ca0f8b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 9
Location: /v1/accounts/qa-e9aac72eba7c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_38c125c7-4551-4364-82c3-63677bdbc6df","handle":"qa-e9aac72eba7c","displayName":"QA e9aac72eba7c","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.521415443Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8be20f02-e915-450b-af10-61678dae1669

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8be20f02-e915-450b-af10-61678dae1669
Content-Type: application/json

--- request body ---
{"handle":"qa-4e1be254f7b1","password":"****"}

--- response: 200 in 35 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8be20f02-e915-450b-af10-61678dae1669
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_35a790d5-72e1-44bd-a6b2-3e43b69b74fa"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-38ba0899-3b39-4722-91d5-522578815e30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38ba0899-3b39-4722-91d5-522578815e30
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e9aac72eba7c","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-38ba0899-3b39-4722-91d5-522578815e30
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
Location: /v1/conversations/cnv_527e338f-8d97-4f88-b25b-85a33c8cb236
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_527e338f-8d97-4f88-b25b-85a33c8cb236","subject":"Error contract","status":"open","region":"eu","participants":["qa-4e1be254f7b1","qa-e9aac72eba7c"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:00.606228861Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-4e1be254f7b1
correlation: qa-55339398-9498-4bae-9a45-741547a79902

--- request headers ---
Accept: application/json
X-Fault-Key: 3e1c6f09-212a-4f09-9294-60512c2c3750
X-Fault: unavailable-once
X-Correlation-Id: qa-55339398-9498-4bae-9a45-741547a79902
Content-Type: application/json

--- response: 503 in 31 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55339398-9498-4bae-9a45-741547a79902
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-4e1be254f7b1","correlationId":"qa-55339398-9498-4bae-9a45-741547a79902"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e555cd21-300b-4542-afd1-ff6d50bc45bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e555cd21-300b-4542-afd1-ff6d50bc45bc
Content-Type: application/json

--- request body ---
{"handle":"qa-e9aac72eba7c","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e555cd21-300b-4542-afd1-ff6d50bc45bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_38c125c7-4551-4364-82c3-63677bdbc6df"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a232cb67-d314-49eb-b357-f6ede6eec9ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a232cb67-d314-49eb-b357-f6ede6eec9ae
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a232cb67-d314-49eb-b357-f6ede6eec9ae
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
correlation: qa-4b4bb2cf-a4fd-439e-be39-739db3deb128

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b4bb2cf-a4fd-439e-be39-739db3deb128
Content-Type: application/json

--- request body ---
{"handle":"qa-e9aac72eba7c","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4b4bb2cf-a4fd-439e-be39-739db3deb128
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4b4bb2cf-a4fd-439e-be39-739db3deb128"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7f72b720-f42a-4222-bdeb-34c7b000f39c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f72b720-f42a-4222-bdeb-34c7b000f39c
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7f72b720-f42a-4222-bdeb-34c7b000f39c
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
correlation: qa-fab58cde-9531-45c1-9257-f5cd447ce0a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fab58cde-9531-45c1-9257-f5cd447ce0a0
Content-Type: application/json

--- request body ---
{"handle":"qa-4e1be254f7b1","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fab58cde-9531-45c1-9257-f5cd447ce0a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fab58cde-9531-45c1-9257-f5cd447ce0a0"}
```
