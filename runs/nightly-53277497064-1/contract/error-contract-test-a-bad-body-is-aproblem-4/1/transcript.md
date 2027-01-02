# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-7e5ecd87-7f93-4dd0-a5ab-7ccb47f5d9f1` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-0b17ff3e-c667-4e60-8efa-07d55a2dbf32` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-f6a134fa-e07e-4121-83fb-763fe654baa4` |
| 4 | `POST /v1/conversations` | 201 | 59 | `qa-8e668b2d-93e7-4c70-8fc6-857c391f6bba` |
| 5 | `POST /v1/accounts` | 415 | 34 | `qa-a0c3626a-b19a-4f70-bf22-8b8e8e331aff` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-cd929a0f-4028-4ecc-a620-8969923d281e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-65782011-e2ff-438f-afe0-59513a3c0259` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-1fd23aa0-0ab2-450b-b923-7cdc82e1f71d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 48 | `qa-afc7f575-5118-43be-add4-e7fabf802a4c` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-aab6f34a-ddfb-4fda-9fd2-6853e11b382e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7e5ecd87-7f93-4dd0-a5ab-7ccb47f5d9f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e5ecd87-7f93-4dd0-a5ab-7ccb47f5d9f1
Content-Type: application/json

--- request body ---
{"handle":"qa-1ade85db803d","displayName":"QA 1ade85db803d","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e5ecd87-7f93-4dd0-a5ab-7ccb47f5d9f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 9
Location: /v1/accounts/qa-1ade85db803d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ff4ff080-96b1-45bb-a49b-89e10a599fa1","handle":"qa-1ade85db803d","displayName":"QA 1ade85db803d","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.468167400Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0b17ff3e-c667-4e60-8efa-07d55a2dbf32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b17ff3e-c667-4e60-8efa-07d55a2dbf32
Content-Type: application/json

--- request body ---
{"handle":"qa-d89e8267598b","displayName":"QA d89e8267598b","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b17ff3e-c667-4e60-8efa-07d55a2dbf32
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 9
Location: /v1/accounts/qa-d89e8267598b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8e5dcd24-62a7-4248-829c-e5fd68165c54","handle":"qa-d89e8267598b","displayName":"QA d89e8267598b","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.510101943Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f6a134fa-e07e-4121-83fb-763fe654baa4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6a134fa-e07e-4121-83fb-763fe654baa4
Content-Type: application/json

--- request body ---
{"handle":"qa-1ade85db803d","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6a134fa-e07e-4121-83fb-763fe654baa4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ff4ff080-96b1-45bb-a49b-89e10a599fa1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8e668b2d-93e7-4c70-8fc6-857c391f6bba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e668b2d-93e7-4c70-8fc6-857c391f6bba
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d89e8267598b","subject":"Error contract","message":"Hi"}

--- response: 201 in 59 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e668b2d-93e7-4c70-8fc6-857c391f6bba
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
Location: /v1/conversations/cnv_ff06e24f-b40d-4821-819d-4278da981916
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ff06e24f-b40d-4821-819d-4278da981916","subject":"Error contract","status":"open","region":"eu","participants":["qa-1ade85db803d","qa-d89e8267598b"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:00.628448881Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-a0c3626a-b19a-4f70-bf22-8b8e8e331aff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0c3626a-b19a-4f70-bf22-8b8e8e331aff
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 34 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a0c3626a-b19a-4f70-bf22-8b8e8e331aff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 8
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-a0c3626a-b19a-4f70-bf22-8b8e8e331aff"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cd929a0f-4028-4ecc-a620-8969923d281e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd929a0f-4028-4ecc-a620-8969923d281e
Content-Type: application/json

--- request body ---
{"handle":"qa-d89e8267598b","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd929a0f-4028-4ecc-a620-8969923d281e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8e5dcd24-62a7-4248-829c-e5fd68165c54"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-65782011-e2ff-438f-afe0-59513a3c0259

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65782011-e2ff-438f-afe0-59513a3c0259
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-65782011-e2ff-438f-afe0-59513a3c0259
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
correlation: qa-1fd23aa0-0ab2-450b-b923-7cdc82e1f71d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fd23aa0-0ab2-450b-b923-7cdc82e1f71d
Content-Type: application/json

--- request body ---
{"handle":"qa-d89e8267598b","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1fd23aa0-0ab2-450b-b923-7cdc82e1f71d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1fd23aa0-0ab2-450b-b923-7cdc82e1f71d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-afc7f575-5118-43be-add4-e7fabf802a4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afc7f575-5118-43be-add4-e7fabf802a4c
Content-Type: application/json

--- response: 204 in 48 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-afc7f575-5118-43be-add4-e7fabf802a4c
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
correlation: qa-aab6f34a-ddfb-4fda-9fd2-6853e11b382e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aab6f34a-ddfb-4fda-9fd2-6853e11b382e
Content-Type: application/json

--- request body ---
{"handle":"qa-1ade85db803d","password":"****"}

--- response: 401 in 27 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aab6f34a-ddfb-4fda-9fd2-6853e11b382e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aab6f34a-ddfb-4fda-9fd2-6853e11b382e"}
```
