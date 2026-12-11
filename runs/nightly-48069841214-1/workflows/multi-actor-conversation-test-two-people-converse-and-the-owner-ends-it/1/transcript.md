# Transcript: Two people exchange messages; an outsider is kept out; closing stops the thread

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiActorConversationTest#twoPeopleConverseAndTheOwnerEndsIt` |
| Features | FEAT-CONV-01, FEAT-CONV-02, FEAT-CONV-03, FEAT-AUTHZ-01, FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 33 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 489 | `qa-8b90874d-3e3f-457e-89ea-658a4446978b` |
| 2 | `POST /v1/accounts` | 201 | 70 | `qa-0095fe49-d63a-442d-a06a-c48aacc0e913` |
| 3 | `POST /v1/accounts` | 201 | 47 | `qa-976f8fc1-1b1f-423a-95a8-dfd9f38bfcb9` |
| 4 | `POST /v1/auth/token` | 200 | 28 | `qa-47b73099-a2cb-4fa3-a816-77d4196b53d4` |
| 5 | `POST /v1/conversations` | 201 | 50 | `qa-dd3813c0-d298-4786-b60a-457bfb152141` |
| 6 | `POST /v1/auth/token` | 200 | 71 | `qa-5dc8358b-e634-47dd-825a-d45512952b28` |
| 7 | `GET /v1/conversations` | 200 | 21 | `qa-c2063d0d-f1a3-409f-98a3-75fc6e0cedc5` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 56 | `qa-b74ea4e4-7d75-4aa2-a012-f269fa825cd4` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 28 | `qa-9b14cca0-b25d-465d-b99c-b5a41e1e8b0a` |
| 10 | `GET /v1/conversations/{id}` | 200 | 14 | `qa-fcf653f6-4146-4026-9ed8-beba7f1338f9` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 16 | `qa-a24e71e1-dcb2-4b9a-b4f1-dc8105ff535d` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 16 | `qa-9d426e38-6a6b-464f-91f7-f6f2187b3195` |
| 13 | `GET /v1/conversations/{id}` | 200 | 15 | `qa-c38114b2-62dd-4004-850b-4bcf70999938` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 12 | `qa-97381c0c-d70c-4428-9db4-b2b0b8d37c22` |
| 15 | `GET /v1/credits/balance` | 200 | 14 | `qa-75bf784d-05f6-4394-abe7-e681044e9ea2` |
| 16 | `GET /v1/credits/balance` | 200 | 13 | `qa-f213a467-17fe-47e4-bcf5-9243e44c109d` |
| 17 | `POST /v1/auth/token` | 200 | 18 | `qa-c0f7286b-2d6e-472f-8bc5-9f97a3a0a783` |
| 18 | `GET /v1/conversations/{id}` | 403 | 7 | `qa-30170fcd-f11d-43ca-ab7b-e1ff11abfcc1` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 18 | `qa-f649b38b-471e-4d70-b00c-1e31a2eda16f` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 8 | `qa-b5abc3e8-2a21-4f93-9e86-6fec49c97eb6` |
| 21 | `GET /v1/conversations` | 200 | 8 | `qa-b9168377-78c3-4de4-88e5-25a11eac677e` |
| 22 | `GET /v1/credits/balance` | 200 | 7 | `qa-42ae5cc6-4fbf-4721-97e5-47762e487c88` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 9 | `qa-613a1c61-02c5-438b-b696-d1ded6362c0b` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 8 | `qa-d52176cc-63b8-4dbd-9830-12d7ebc678df` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 7 | `qa-cfb260fa-577b-4487-b6b8-b926b4570700` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 11 | `qa-f3c48e0d-7a73-4b44-9aa6-f786fdbaffd9` |
| 27 | `GET /v1/credits/balance` | 200 | 6 | `qa-2557f9f4-67ee-4109-b146-eb3db7f95d6f` |
| 28 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-1869613d-eb70-4445-bc84-b8a56e94e4be` |
| 29 | `POST /v1/auth/token` | 401 | 5 | `qa-e152420c-87bf-471d-aa50-34914b3b634e` |
| 30 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-06c3ca90-ab9a-4d08-a9ba-4dbc6dd58665` |
| 31 | `POST /v1/auth/token` | 401 | 7 | `qa-8d8db774-835f-48d4-bd90-21a3caafbb82` |
| 32 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-c6e4df66-6786-430b-97fd-381932510907` |
| 33 | `POST /v1/auth/token` | 401 | 6 | `qa-7d56fe12-19b3-48b1-b7d1-5b0dca2b450c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8b90874d-3e3f-457e-89ea-658a4446978b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b90874d-3e3f-457e-89ea-658a4446978b
Content-Type: application/json

--- request body ---
{"handle":"qa-5281184d920e","displayName":"QA 5281184d920e","password":"****","region":"eu"}

--- response: 201 in 489 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b90874d-3e3f-457e-89ea-658a4446978b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-5281184d920e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_03b1d85d-844a-4fbb-ad83-7382f6b0c5ea","handle":"qa-5281184d920e","displayName":"QA 5281184d920e","region":"eu","role":"user","createdAt":"2026-12-08T13:25:21.000006186Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0095fe49-d63a-442d-a06a-c48aacc0e913

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0095fe49-d63a-442d-a06a-c48aacc0e913
Content-Type: application/json

--- request body ---
{"handle":"qa-d040471d53ee","displayName":"QA d040471d53ee","password":"****","region":"us"}

--- response: 201 in 70 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-0095fe49-d63a-442d-a06a-c48aacc0e913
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
Location: /v1/accounts/qa-d040471d53ee
X-Served-Region: us
Content-Length: 181

{"id":"acc_6dada11f-83f6-4574-98d1-4c69451104f4","handle":"qa-d040471d53ee","displayName":"QA d040471d53ee","region":"us","role":"user","createdAt":"2026-12-08T13:25:21.514944545Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-976f8fc1-1b1f-423a-95a8-dfd9f38bfcb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-976f8fc1-1b1f-423a-95a8-dfd9f38bfcb9
Content-Type: application/json

--- request body ---
{"handle":"qa-bed16129cca9","displayName":"QA bed16129cca9","password":"****","region":"in"}

--- response: 201 in 47 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-976f8fc1-1b1f-423a-95a8-dfd9f38bfcb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Location: /v1/accounts/qa-bed16129cca9
X-Served-Region: in
Content-Length: 181

{"id":"acc_69a2134f-ffc1-4ad1-8c09-2d1dac9aa720","handle":"qa-bed16129cca9","displayName":"QA bed16129cca9","region":"in","role":"user","createdAt":"2026-12-08T13:25:21.578431396Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-47b73099-a2cb-4fa3-a816-77d4196b53d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47b73099-a2cb-4fa3-a816-77d4196b53d4
Content-Type: application/json

--- request body ---
{"handle":"qa-5281184d920e","password":"****"}

--- response: 200 in 28 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-47b73099-a2cb-4fa3-a816-77d4196b53d4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_03b1d85d-844a-4fbb-ad83-7382f6b0c5ea"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-dd3813c0-d298-4786-b60a-457bfb152141

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd3813c0-d298-4786-b60a-457bfb152141
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d040471d53ee","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 50 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd3813c0-d298-4786-b60a-457bfb152141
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
Location: /v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1
X-Data-Region: us
Content-Length: 238

{"id":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","subject":"Project kickoff","status":"open","region":"us","participants":["qa-5281184d920e","qa-d040471d53ee"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:21.701117290Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5dc8358b-e634-47dd-825a-d45512952b28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dc8358b-e634-47dd-825a-d45512952b28
Content-Type: application/json

--- request body ---
{"handle":"qa-d040471d53ee","password":"****"}

--- response: 200 in 71 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-5dc8358b-e634-47dd-825a-d45512952b28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6dada11f-83f6-4574-98d1-4c69451104f4"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-c2063d0d-f1a3-409f-98a3-75fc6e0cedc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2063d0d-f1a3-409f-98a3-75fc6e0cedc5
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2063d0d-f1a3-409f-98a3-75fc6e0cedc5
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
Content-Length: 260

{"items":[{"id":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","subject":"Project kickoff","status":"open","region":"us","participants":["qa-5281184d920e","qa-d040471d53ee"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-08T13:25:21.701117290Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1/messages
correlation: qa-b74ea4e4-7d75-4aa2-a012-f269fa825cd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b74ea4e4-7d75-4aa2-a012-f269fa825cd4
Content-Type: application/json

--- response: 200 in 56 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b74ea4e4-7d75-4aa2-a012-f269fa825cd4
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
Content-Length: 234

{"items":[{"id":"msg_f5a36350-b2ae-40e0-a751-d5fbaea1397c","conversationId":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","sender":"qa-5281184d920e","body":"Hi Ben, got a minute?","createdAt":"2026-12-08T13:25:21.701127669Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1/read
correlation: qa-9b14cca0-b25d-465d-b99c-b5a41e1e8b0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b14cca0-b25d-465d-b99c-b5a41e1e8b0a
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b14cca0-b25d-465d-b99c-b5a41e1e8b0a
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
Content-Length: 77

{"conversationId":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1
correlation: qa-fcf653f6-4146-4026-9ed8-beba7f1338f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcf653f6-4146-4026-9ed8-beba7f1338f9
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcf653f6-4146-4026-9ed8-beba7f1338f9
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
X-Data-Region: us
Content-Length: 238

{"id":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","subject":"Project kickoff","status":"open","region":"us","participants":["qa-5281184d920e","qa-d040471d53ee"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:21.701117290Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1/messages
correlation: qa-a24e71e1-dcb2-4b9a-b4f1-dc8105ff535d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a24e71e1-dcb2-4b9a-b4f1-dc8105ff535d
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a24e71e1-dcb2-4b9a-b4f1-dc8105ff535d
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
X-Served-Region: us
Content-Length: 206

{"id":"msg_e2ca9e79-6fb6-424e-a5e7-860cf0b6ff3c","conversationId":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","sender":"qa-d040471d53ee","body":"Sure, now works","createdAt":"2026-12-08T13:25:22.404692061Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1/messages
correlation: qa-9d426e38-6a6b-464f-91f7-f6f2187b3195

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d426e38-6a6b-464f-91f7-f6f2187b3195
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d426e38-6a6b-464f-91f7-f6f2187b3195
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
X-Served-Region: us
Content-Length: 202

{"id":"msg_a62977ce-8d58-476b-9cef-c0eabe6d6b1d","conversationId":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","sender":"qa-d040471d53ee","body":"Calling you","createdAt":"2026-12-08T13:25:22.448345518Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1
correlation: qa-c38114b2-62dd-4004-850b-4bcf70999938

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c38114b2-62dd-4004-850b-4bcf70999938
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c38114b2-62dd-4004-850b-4bcf70999938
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
X-Data-Region: us
Content-Length: 238

{"id":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","subject":"Project kickoff","status":"open","region":"us","participants":["qa-5281184d920e","qa-d040471d53ee"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-08T13:25:21.701117290Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1/messages
correlation: qa-97381c0c-d70c-4428-9db4-b2b0b8d37c22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97381c0c-d70c-4428-9db4-b2b0b8d37c22
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-97381c0c-d70c-4428-9db4-b2b0b8d37c22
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
Content-Length: 644

{"items":[{"id":"msg_f5a36350-b2ae-40e0-a751-d5fbaea1397c","conversationId":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","sender":"qa-5281184d920e","body":"Hi Ben, got a minute?","createdAt":"2026-12-08T13:25:21.701127669Z"},{"id":"msg_e2ca9e79-6fb6-424e-a5e7-860cf0b6ff3c","conversationId":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","sender":"qa-d040471d53ee","body":"Sure, now works","createdAt":"2026-12-08T13:25:22.404692061Z"},{"id":"msg_a62977ce-8d58-476b-9cef-c0eabe6d6b1d","conversationId":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","sender":"qa-d040471d53ee","body":"Calling you","createdAt":"2026-12-08T13:25:22.448345518Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-75bf784d-05f6-4394-abe7-e681044e9ea2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75bf784d-05f6-4394-abe7-e681044e9ea2
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-75bf784d-05f6-4394-abe7-e681044e9ea2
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
Content-Length: 89

{"balance":4,"currency":"credits","accountId":"acc_03b1d85d-844a-4fbb-ad83-7382f6b0c5ea"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-f213a467-17fe-47e4-bcf5-9243e44c109d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f213a467-17fe-47e4-bcf5-9243e44c109d
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-f213a467-17fe-47e4-bcf5-9243e44c109d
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
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_6dada11f-83f6-4574-98d1-4c69451104f4"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-c0f7286b-2d6e-472f-8bc5-9f97a3a0a783

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0f7286b-2d6e-472f-8bc5-9f97a3a0a783
Content-Type: application/json

--- request body ---
{"handle":"qa-bed16129cca9","password":"****"}

--- response: 200 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0f7286b-2d6e-472f-8bc5-9f97a3a0a783
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_69a2134f-ffc1-4ad1-8c09-2d1dac9aa720"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1
correlation: qa-30170fcd-f11d-43ca-ab7b-e1ff11abfcc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30170fcd-f11d-43ca-ab7b-e1ff11abfcc1
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-30170fcd-f11d-43ca-ab7b-e1ff11abfcc1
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
X-Served-Region: in
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","correlationId":"qa-30170fcd-f11d-43ca-ab7b-e1ff11abfcc1"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1/messages
correlation: qa-f649b38b-471e-4d70-b00c-1e31a2eda16f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f649b38b-471e-4d70-b00c-1e31a2eda16f
Content-Type: application/json

--- response: 403 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f649b38b-471e-4d70-b00c-1e31a2eda16f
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
X-Served-Region: in
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1/messages","correlationId":"qa-f649b38b-471e-4d70-b00c-1e31a2eda16f"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1/messages
correlation: qa-b5abc3e8-2a21-4f93-9e86-6fec49c97eb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5abc3e8-2a21-4f93-9e86-6fec49c97eb6
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5abc3e8-2a21-4f93-9e86-6fec49c97eb6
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
X-Served-Region: in
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1/messages","correlationId":"qa-b5abc3e8-2a21-4f93-9e86-6fec49c97eb6"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-b9168377-78c3-4de4-88e5-25a11eac677e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9168377-78c3-4de4-88e5-25a11eac677e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9168377-78c3-4de4-88e5-25a11eac677e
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
X-Served-Region: in
Content-Length: 22

{"items":[],"total":0}
```

## 22. GET /v1/credits/balance

```text
#22 GET http://localhost:7070/v1/credits/balance
correlation: qa-42ae5cc6-4fbf-4721-97e5-47762e487c88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42ae5cc6-4fbf-4721-97e5-47762e487c88
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-42ae5cc6-4fbf-4721-97e5-47762e487c88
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
X-Served-Region: in
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_69a2134f-ffc1-4ad1-8c09-2d1dac9aa720"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1/close
correlation: qa-613a1c61-02c5-438b-b696-d1ded6362c0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-613a1c61-02c5-438b-b696-d1ded6362c0b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-613a1c61-02c5-438b-b696-d1ded6362c0b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-5281184d920e","qa-d040471d53ee"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-08T13:25:21.701117290Z","closedAt":"2026-12-08T13:25:23.162345357Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1/close
correlation: qa-d52176cc-63b8-4dbd-9830-12d7ebc678df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d52176cc-63b8-4dbd-9830-12d7ebc678df
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d52176cc-63b8-4dbd-9830-12d7ebc678df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-5281184d920e","qa-d040471d53ee"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-08T13:25:21.701117290Z","closedAt":"2026-12-08T13:25:23.162345357Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1/messages
correlation: qa-cfb260fa-577b-4487-b6b8-b926b4570700

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfb260fa-577b-4487-b6b8-b926b4570700
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfb260fa-577b-4487-b6b8-b926b4570700
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 9
X-Served-Region: us
Content-Length: 644

{"items":[{"id":"msg_f5a36350-b2ae-40e0-a751-d5fbaea1397c","conversationId":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","sender":"qa-5281184d920e","body":"Hi Ben, got a minute?","createdAt":"2026-12-08T13:25:21.701127669Z"},{"id":"msg_e2ca9e79-6fb6-424e-a5e7-860cf0b6ff3c","conversationId":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","sender":"qa-d040471d53ee","body":"Sure, now works","createdAt":"2026-12-08T13:25:22.404692061Z"},{"id":"msg_a62977ce-8d58-476b-9cef-c0eabe6d6b1d","conversationId":"cnv_703356f7-86bc-4491-9274-0bbeca3e54a1","sender":"qa-d040471d53ee","body":"Calling you","createdAt":"2026-12-08T13:25:22.448345518Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1/messages
correlation: qa-f3c48e0d-7a73-4b44-9aa6-f786fdbaffd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3c48e0d-7a73-4b44-9aa6-f786fdbaffd9
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f3c48e0d-7a73-4b44-9aa6-f786fdbaffd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 9
X-Served-Region: us
Content-Length: 329

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_703356f7-86bc-4491-9274-0bbeca3e54a1/messages","correlationId":"qa-f3c48e0d-7a73-4b44-9aa6-f786fdbaffd9"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-2557f9f4-67ee-4109-b146-eb3db7f95d6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2557f9f4-67ee-4109-b146-eb3db7f95d6f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-2557f9f4-67ee-4109-b146-eb3db7f95d6f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 9
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_6dada11f-83f6-4574-98d1-4c69451104f4"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1869613d-eb70-4445-bc84-b8a56e94e4be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1869613d-eb70-4445-bc84-b8a56e94e4be
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1869613d-eb70-4445-bc84-b8a56e94e4be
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
X-Served-Region: in
```

## 29. POST /v1/auth/token

```text
#29 POST http://localhost:7070/v1/auth/token
correlation: qa-e152420c-87bf-471d-aa50-34914b3b634e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e152420c-87bf-471d-aa50-34914b3b634e
Content-Type: application/json

--- request body ---
{"handle":"qa-bed16129cca9","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e152420c-87bf-471d-aa50-34914b3b634e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e152420c-87bf-471d-aa50-34914b3b634e"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-06c3ca90-ab9a-4d08-a9ba-4dbc6dd58665

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06c3ca90-ab9a-4d08-a9ba-4dbc6dd58665
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-06c3ca90-ab9a-4d08-a9ba-4dbc6dd58665
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 9
X-Served-Region: us
```

## 31. POST /v1/auth/token

```text
#31 POST http://localhost:7070/v1/auth/token
correlation: qa-8d8db774-835f-48d4-bd90-21a3caafbb82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d8db774-835f-48d4-bd90-21a3caafbb82
Content-Type: application/json

--- request body ---
{"handle":"qa-d040471d53ee","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d8db774-835f-48d4-bd90-21a3caafbb82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8d8db774-835f-48d4-bd90-21a3caafbb82"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c6e4df66-6786-430b-97fd-381932510907

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6e4df66-6786-430b-97fd-381932510907
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c6e4df66-6786-430b-97fd-381932510907
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 9
X-Served-Region: eu
```

## 33. POST /v1/auth/token

```text
#33 POST http://localhost:7070/v1/auth/token
correlation: qa-7d56fe12-19b3-48b1-b7d1-5b0dca2b450c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d56fe12-19b3-48b1-b7d1-5b0dca2b450c
Content-Type: application/json

--- request body ---
{"handle":"qa-5281184d920e","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d56fe12-19b3-48b1-b7d1-5b0dca2b450c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7d56fe12-19b3-48b1-b7d1-5b0dca2b450c"}
```
