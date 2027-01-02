# Transcript: Anyone signed in sees a public profile with no private fields

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#publicProfileExposesNoPrivateFields` |
| Features | FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-9ce9b9c7-0e47-48b0-8d00-fa0d5d08d8e6` |
| 2 | `POST /v1/accounts` | 201 | 10 | `qa-7cca69cd-1e3f-4a8a-99eb-6505a8e4def2` |
| 3 | `POST /v1/auth/token` | 200 | 11 | `qa-0129691c-165c-42f2-a3de-eed0447160b8` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 12 | `qa-49acebd0-3dd8-4c60-9911-edeff31488b4` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 9 | `qa-bc39bb8a-94ea-4162-9375-6a897b393580` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 9 | `qa-939f476c-4927-40af-9140-155b9ad45a2a` |
| 7 | `POST /v1/auth/token` | 200 | 9 | `qa-8c6e7d1a-fc15-4379-a91f-a5f803808f06` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-3c6e5bec-fb4e-4fc3-b94c-73fb924a3bc0` |
| 9 | `POST /v1/auth/token` | 401 | 8 | `qa-3f60db75-6238-4797-8de8-3e2fc5817d62` |
| 10 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-a592488e-40a0-4af9-b8fc-c9ee199aef9c` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-e3b8f09c-f748-4c00-ab27-f92259cb7863` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9ce9b9c7-0e47-48b0-8d00-fa0d5d08d8e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ce9b9c7-0e47-48b0-8d00-fa0d5d08d8e6
Content-Type: application/json

--- request body ---
{"handle":"qa-ed450f8ff066","displayName":"QA ed450f8ff066","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ce9b9c7-0e47-48b0-8d00-fa0d5d08d8e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-ed450f8ff066
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4b6b8611-9696-49a4-b844-d2ed5235f96e","handle":"qa-ed450f8ff066","displayName":"QA ed450f8ff066","region":"eu","role":"user","createdAt":"2027-01-02T09:19:31.699997378Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7cca69cd-1e3f-4a8a-99eb-6505a8e4def2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cca69cd-1e3f-4a8a-99eb-6505a8e4def2
Content-Type: application/json

--- request body ---
{"handle":"qa-b216db6e4f34","displayName":"QA b216db6e4f34","password":"****","region":"us"}

--- response: 201 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-7cca69cd-1e3f-4a8a-99eb-6505a8e4def2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-b216db6e4f34
X-Served-Region: us
Content-Length: 181

{"id":"acc_04cb17d7-ccb2-4124-9eca-5d47118bc05c","handle":"qa-b216db6e4f34","displayName":"QA b216db6e4f34","region":"us","role":"user","createdAt":"2027-01-02T09:19:31.718809791Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0129691c-165c-42f2-a3de-eed0447160b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0129691c-165c-42f2-a3de-eed0447160b8
Content-Type: application/json

--- request body ---
{"handle":"qa-ed450f8ff066","password":"****"}

--- response: 200 in 11 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-0129691c-165c-42f2-a3de-eed0447160b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4b6b8611-9696-49a4-b844-d2ed5235f96e"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-b216db6e4f34
correlation: qa-49acebd0-3dd8-4c60-9911-edeff31488b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49acebd0-3dd8-4c60-9911-edeff31488b4
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-49acebd0-3dd8-4c60-9911-edeff31488b4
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
Content-Length: 74

{"handle":"qa-b216db6e4f34","displayName":"QA b216db6e4f34","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-b216db6e4f34
correlation: qa-bc39bb8a-94ea-4162-9375-6a897b393580

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc39bb8a-94ea-4162-9375-6a897b393580
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc39bb8a-94ea-4162-9375-6a897b393580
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
Content-Length: 74

{"handle":"qa-b216db6e4f34","displayName":"QA b216db6e4f34","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-b216db6e4f34
correlation: qa-939f476c-4927-40af-9140-155b9ad45a2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-939f476c-4927-40af-9140-155b9ad45a2a
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-939f476c-4927-40af-9140-155b9ad45a2a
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

{"handle":"qa-b216db6e4f34","displayName":"QA b216db6e4f34","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-8c6e7d1a-fc15-4379-a91f-a5f803808f06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c6e7d1a-fc15-4379-a91f-a5f803808f06
Content-Type: application/json

--- request body ---
{"handle":"qa-b216db6e4f34","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c6e7d1a-fc15-4379-a91f-a5f803808f06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_04cb17d7-ccb2-4124-9eca-5d47118bc05c"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3c6e5bec-fb4e-4fc3-b94c-73fb924a3bc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c6e5bec-fb4e-4fc3-b94c-73fb924a3bc0
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3c6e5bec-fb4e-4fc3-b94c-73fb924a3bc0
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
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-3f60db75-6238-4797-8de8-3e2fc5817d62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f60db75-6238-4797-8de8-3e2fc5817d62
Content-Type: application/json

--- request body ---
{"handle":"qa-b216db6e4f34","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3f60db75-6238-4797-8de8-3e2fc5817d62
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3f60db75-6238-4797-8de8-3e2fc5817d62"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a592488e-40a0-4af9-b8fc-c9ee199aef9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a592488e-40a0-4af9-b8fc-c9ee199aef9c
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a592488e-40a0-4af9-b8fc-c9ee199aef9c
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-e3b8f09c-f748-4c00-ab27-f92259cb7863

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3b8f09c-f748-4c00-ab27-f92259cb7863
Content-Type: application/json

--- request body ---
{"handle":"qa-ed450f8ff066","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e3b8f09c-f748-4c00-ab27-f92259cb7863
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e3b8f09c-f748-4c00-ab27-f92259cb7863"}
```
