# Transcript: Past the limit: 429 with Retry-After, then recovery

| | |
|---|---|
| Test | `com.qaautomation.tests.security.RateLimitTest#exceedingTheLimitIs429ThenRecovers` |
| Features | FEAT-RATE-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 83 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 361 | `qa-f5cb22e4-f1fb-470c-bdc8-99dc76eba35a` |
| 2 | `POST /v1/auth/token` | 200 | 58 | `qa-c04f5982-482d-4772-8e05-24efdb87e74b` |
| 3 | `GET /v1/accounts/me` | 200 | 70 | `qa-f435bee2-c8c5-4d11-9ea0-31501d45b3b2` |
| 4 | `GET /v1/accounts/me` | 200 | 17 | `qa-86317955-76fb-48d6-ae50-d9353828b1e4` |
| 5 | `GET /v1/accounts/me` | 200 | 12 | `qa-04f7681f-62d9-4b12-b05c-44c7e095647e` |
| 6 | `GET /v1/accounts/me` | 200 | 8 | `qa-cc9315f9-6f62-4869-99ad-72468f7a5df0` |
| 7 | `GET /v1/accounts/me` | 200 | 12 | `qa-d05b0201-a626-46d5-94ad-ff104d1f69b2` |
| 8 | `GET /v1/accounts/me` | 200 | 24 | `qa-639564d4-7970-4740-8db6-091e04b55928` |
| 9 | `GET /v1/accounts/me` | 200 | 13 | `qa-f4ea1b35-f929-47c1-a3dd-1552343860d9` |
| 10 | `GET /v1/accounts/me` | 200 | 12 | `qa-49a97323-afd7-4858-9f34-e14827ed5dbb` |
| 11 | `GET /v1/accounts/me` | 200 | 16 | `qa-bb7a137d-f1cf-46f3-992f-a85cc5e4f1e6` |
| 12 | `GET /v1/accounts/me` | 200 | 12 | `qa-3b7c0b41-fc77-4bdb-8239-ff1c8005ec9e` |
| 13 | `GET /v1/accounts/me` | 200 | 15 | `qa-80492d3b-49bc-4896-acb5-a39e982a9cd2` |
| 14 | `GET /v1/accounts/me` | 200 | 10 | `qa-abdad379-7ba9-4743-8f12-1b02bf68c9eb` |
| 15 | `GET /v1/accounts/me` | 200 | 8 | `qa-6247ef1f-85a0-4824-b8cd-e65ef40324bd` |
| 16 | `GET /v1/accounts/me` | 200 | 16 | `qa-9f50dd01-3ed0-43d8-8630-b063be7ae73b` |
| 17 | `GET /v1/accounts/me` | 200 | 12 | `qa-0365a5cb-b4f2-4c51-94b0-7927c1d2b53e` |
| 18 | `GET /v1/accounts/me` | 200 | 10 | `qa-87383573-63f6-485a-aedb-f200ada4decd` |
| 19 | `GET /v1/accounts/me` | 200 | 16 | `qa-215a0ae9-1119-46f4-b8c4-84a67589fe0d` |
| 20 | `GET /v1/accounts/me` | 200 | 9 | `qa-f5a458d0-db48-4afe-a364-780cec2f7c1e` |
| 21 | `GET /v1/accounts/me` | 200 | 8 | `qa-8b0632c2-fe04-41ca-ab8b-5514061bd467` |
| 22 | `GET /v1/accounts/me` | 200 | 8 | `qa-5fd5af96-fcc5-4ae7-bdc6-85d7ae3e05ae` |
| 23 | `GET /v1/accounts/me` | 200 | 7 | `qa-5105827a-96bd-400c-9c7f-2d360a604278` |
| 24 | `GET /v1/accounts/me` | 200 | 13 | `qa-81259ad1-14fa-4fd0-98c6-06ab9ae402f7` |
| 25 | `GET /v1/accounts/me` | 200 | 11 | `qa-93a4638c-5716-4753-84d5-4bee6b8cf5e5` |
| 26 | `GET /v1/accounts/me` | 200 | 7 | `qa-3675631a-4dc1-48a3-a5d0-793bba3faf1a` |
| 27 | `GET /v1/accounts/me` | 200 | 7 | `qa-93e175d5-f8a8-4a7d-8884-ed15f5ac646b` |
| 28 | `GET /v1/accounts/me` | 200 | 7 | `qa-dfa71b8e-d4dd-4df0-ab3d-1e7f5603370b` |
| 29 | `GET /v1/accounts/me` | 200 | 6 | `qa-9164fe7b-b50e-4a8b-8f12-da73f72ae2c7` |
| 30 | `GET /v1/accounts/me` | 200 | 8 | `qa-87cfc324-54b2-47dd-bf98-4b3249eb1545` |
| 31 | `GET /v1/accounts/me` | 200 | 7 | `qa-dc9e7fd7-67e7-4046-99fa-29e72adb71f9` |
| 32 | `GET /v1/accounts/me` | 200 | 14 | `qa-54f03eab-deff-4f77-8830-c7afc143250a` |
| 33 | `GET /v1/accounts/me` | 200 | 12 | `qa-4a6e1117-8905-4732-b4dc-f9036cdfccc9` |
| 34 | `GET /v1/accounts/me` | 200 | 17 | `qa-59a848e4-b3a5-4b5b-adea-3902e4e09266` |
| 35 | `GET /v1/accounts/me` | 200 | 9 | `qa-9eb0d5c2-df79-421f-a575-9dba54d4a26a` |
| 36 | `GET /v1/accounts/me` | 200 | 10 | `qa-ab6405ce-2e1e-4215-9048-25ab93ac3d0d` |
| 37 | `GET /v1/accounts/me` | 200 | 16 | `qa-212fc0a8-0db0-439b-be91-7ca46c72dd05` |
| 38 | `GET /v1/accounts/me` | 200 | 12 | `qa-d42350cd-ba54-46a1-800a-6faaee798dc9` |
| 39 | `GET /v1/accounts/me` | 200 | 8 | `qa-37b901a0-c98f-452a-9325-2de6677ff3c4` |
| 40 | `GET /v1/accounts/me` | 200 | 12 | `qa-6c438293-cd6a-4f47-9931-431d6a5c29ef` |
| 41 | `GET /v1/accounts/me` | 200 | 8 | `qa-5b1fc979-f932-4cbb-9885-852556b5c5a9` |
| 42 | `GET /v1/accounts/me` | 200 | 7 | `qa-0819bebc-21fc-44c8-958a-a506db605b3f` |
| 43 | `GET /v1/accounts/me` | 200 | 6 | `qa-08f13fe1-193a-40b9-9540-a3a5e797c4f9` |
| 44 | `GET /v1/accounts/me` | 200 | 6 | `qa-1387f5a1-1091-4924-a5f0-b0cffa7696ed` |
| 45 | `GET /v1/accounts/me` | 200 | 6 | `qa-ed3794ba-1f76-463b-8db5-243171f6654d` |
| 46 | `GET /v1/accounts/me` | 200 | 8 | `qa-5cc8d317-ee9d-4114-998d-11e860b33216` |
| 47 | `GET /v1/accounts/me` | 200 | 10 | `qa-8e0beb9a-bb41-42fe-a9a1-a998b003f685` |
| 48 | `GET /v1/accounts/me` | 200 | 6 | `qa-3ee1e595-1a94-4da8-afb6-fc00c03ce137` |
| 49 | `GET /v1/accounts/me` | 200 | 9 | `qa-1e15bf8a-b1fb-43c4-8446-2f2995e7bcaf` |
| 50 | `GET /v1/accounts/me` | 200 | 7 | `qa-cd366703-3f02-4697-ada4-9d89ec934f96` |
| 51 | `GET /v1/accounts/me` | 200 | 6 | `qa-390f34e6-9329-4b3b-b6cc-f840f52dc3a6` |
| 52 | `GET /v1/accounts/me` | 200 | 6 | `qa-2dd7d90c-0db1-4bf7-8ae1-841faa5a125e` |
| 53 | `GET /v1/accounts/me` | 200 | 5 | `qa-3892e3f0-0e78-4f54-b0aa-256e3ba028db` |
| 54 | `GET /v1/accounts/me` | 200 | 5 | `qa-f30c72c9-2d38-4c5b-b837-a01031e1e69a` |
| 55 | `GET /v1/accounts/me` | 200 | 8 | `qa-d82a56a4-b45b-447d-834b-7682c1e67765` |
| 56 | `GET /v1/accounts/me` | 200 | 6 | `qa-9ac9a898-ec48-47e6-9ae4-453562b30609` |
| 57 | `GET /v1/accounts/me` | 200 | 8 | `qa-0cd4d442-d1ad-4d8a-9b05-a00e91843804` |
| 58 | `GET /v1/accounts/me` | 200 | 6 | `qa-c2a2a2cd-0e25-4a65-a580-992973f0fc4a` |
| 59 | `GET /v1/accounts/me` | 200 | 4 | `qa-919ee4a2-5293-4470-abe9-b75f67be7c3d` |
| 60 | `GET /v1/accounts/me` | 200 | 4 | `qa-ece65482-1e40-4482-8eb7-23ec5cb15c3c` |
| 61 | `GET /v1/accounts/me` | 200 | 5 | `qa-5d482cab-7177-42eb-aa0c-3eb1fa2ca0fc` |
| 62 | `GET /v1/accounts/me` | 200 | 5 | `qa-92f77605-b145-4d41-a5db-9792c39b09fe` |
| 63 | `GET /v1/accounts/me` | 429 | 5 | `qa-d5db6017-dd1f-4805-b431-04852eab2ef8` |
| 64 | `GET /v1/accounts/me` | 429 | 5 | `qa-fd240681-fba9-431c-aa16-19ad72cddac6` |
| 65 | `GET /v1/accounts/me` | 429 | 5 | `qa-ff59e6c9-ff38-444f-bc6e-ddc5bf2b5227` |
| 66 | `GET /v1/accounts/me` | 429 | 5 | `qa-81cbec20-f4f5-4f63-8ed4-50462612cca5` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-a6851efc-355f-4955-8ab4-16398bc82549` |
| 68 | `GET /v1/accounts/me` | 429 | 4 | `qa-9f048ac2-324b-4e54-a7f7-dd73dcc833eb` |
| 69 | `GET /v1/accounts/me` | 429 | 4 | `qa-c80c8ca7-fd97-4a5c-987a-1a0c7a66584a` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-72f996d1-159e-43bb-b0e4-dc15f59effeb` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-3b6bb912-c080-481a-bf50-c2e5da04b1ba` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-fa8e049a-3e86-48de-ae5f-6974740d8ac3` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-d8892c89-0cd5-4586-8867-c67bc0901859` |
| 74 | `GET /v1/accounts/me` | 429 | 5 | `qa-759cef39-d564-4348-ba01-56f6980ec575` |
| 75 | `GET /v1/accounts/me` | 429 | 5 | `qa-7bc60dc6-7d3f-4a1f-97ef-382ede023010` |
| 76 | `GET /v1/accounts/me` | 429 | 5 | `qa-df896b0d-6a19-4e4a-b29a-030ed2d849d1` |
| 77 | `GET /v1/accounts/me` | 429 | 5 | `qa-fb233ea2-bd23-41da-84ca-80d171e256a6` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-9a87f81e-30de-4d93-9ee2-72e128855b2d` |
| 79 | `GET /v1/accounts/me` | 429 | 5 | `qa-10250bec-0146-49a0-86c8-e7f1e11f30a7` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-881e683e-b40d-4df8-87b7-b08079ec10f8` |
| 81 | `GET /v1/accounts/me` | 200 | 4 | `qa-e7195ab4-aa51-4602-b3cf-588ba81d967f` |
| 82 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-dd33bcb1-4e2b-42bd-9568-244018e9daab` |
| 83 | `POST /v1/auth/token` | 401 | 4 | `qa-f1a9116e-b658-4251-b45d-a6043cac7623` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f5cb22e4-f1fb-470c-bdc8-99dc76eba35a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5cb22e4-f1fb-470c-bdc8-99dc76eba35a
Content-Type: application/json

--- request body ---
{"handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","password":"****","region":"eu"}

--- response: 201 in 361 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5cb22e4-f1fb-470c-bdc8-99dc76eba35a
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
Location: /v1/accounts/qa-998c3a9bbc9f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c04f5982-482d-4772-8e05-24efdb87e74b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c04f5982-482d-4772-8e05-24efdb87e74b
Content-Type: application/json

--- request body ---
{"handle":"qa-998c3a9bbc9f","password":"****"}

--- response: 200 in 58 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-c04f5982-482d-4772-8e05-24efdb87e74b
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-f435bee2-c8c5-4d11-9ea0-31501d45b3b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f435bee2-c8c5-4d11-9ea0-31501d45b3b2
Content-Type: application/json

--- response: 200 in 70 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-f435bee2-c8c5-4d11-9ea0-31501d45b3b2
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

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-86317955-76fb-48d6-ae50-d9353828b1e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86317955-76fb-48d6-ae50-d9353828b1e4
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-86317955-76fb-48d6-ae50-d9353828b1e4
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
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-04f7681f-62d9-4b12-b05c-44c7e095647e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04f7681f-62d9-4b12-b05c-44c7e095647e
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-04f7681f-62d9-4b12-b05c-44c7e095647e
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
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-cc9315f9-6f62-4869-99ad-72468f7a5df0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc9315f9-6f62-4869-99ad-72468f7a5df0
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc9315f9-6f62-4869-99ad-72468f7a5df0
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
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-d05b0201-a626-46d5-94ad-ff104d1f69b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d05b0201-a626-46d5-94ad-ff104d1f69b2
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-d05b0201-a626-46d5-94ad-ff104d1f69b2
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
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-639564d4-7970-4740-8db6-091e04b55928

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-639564d4-7970-4740-8db6-091e04b55928
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-639564d4-7970-4740-8db6-091e04b55928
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
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-f4ea1b35-f929-47c1-a3dd-1552343860d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4ea1b35-f929-47c1-a3dd-1552343860d9
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4ea1b35-f929-47c1-a3dd-1552343860d9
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
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-49a97323-afd7-4858-9f34-e14827ed5dbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49a97323-afd7-4858-9f34-e14827ed5dbb
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-49a97323-afd7-4858-9f34-e14827ed5dbb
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
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-bb7a137d-f1cf-46f3-992f-a85cc5e4f1e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb7a137d-f1cf-46f3-992f-a85cc5e4f1e6
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb7a137d-f1cf-46f3-992f-a85cc5e4f1e6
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
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-3b7c0b41-fc77-4bdb-8239-ff1c8005ec9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b7c0b41-fc77-4bdb-8239-ff1c8005ec9e
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b7c0b41-fc77-4bdb-8239-ff1c8005ec9e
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
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-80492d3b-49bc-4896-acb5-a39e982a9cd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80492d3b-49bc-4896-acb5-a39e982a9cd2
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-80492d3b-49bc-4896-acb5-a39e982a9cd2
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
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-abdad379-7ba9-4743-8f12-1b02bf68c9eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abdad379-7ba9-4743-8f12-1b02bf68c9eb
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-abdad379-7ba9-4743-8f12-1b02bf68c9eb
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
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-6247ef1f-85a0-4824-b8cd-e65ef40324bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6247ef1f-85a0-4824-b8cd-e65ef40324bd
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-6247ef1f-85a0-4824-b8cd-e65ef40324bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 47
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-9f50dd01-3ed0-43d8-8630-b063be7ae73b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f50dd01-3ed0-43d8-8630-b063be7ae73b
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f50dd01-3ed0-43d8-8630-b063be7ae73b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 46
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-0365a5cb-b4f2-4c51-94b0-7927c1d2b53e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0365a5cb-b4f2-4c51-94b0-7927c1d2b53e
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-0365a5cb-b4f2-4c51-94b0-7927c1d2b53e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 45
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-87383573-63f6-485a-aedb-f200ada4decd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87383573-63f6-485a-aedb-f200ada4decd
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-87383573-63f6-485a-aedb-f200ada4decd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 44
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-215a0ae9-1119-46f4-b8c4-84a67589fe0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-215a0ae9-1119-46f4-b8c4-84a67589fe0d
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-215a0ae9-1119-46f4-b8c4-84a67589fe0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 43
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-f5a458d0-db48-4afe-a364-780cec2f7c1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5a458d0-db48-4afe-a364-780cec2f7c1e
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5a458d0-db48-4afe-a364-780cec2f7c1e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 42
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-8b0632c2-fe04-41ca-ab8b-5514061bd467

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b0632c2-fe04-41ca-ab8b-5514061bd467
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b0632c2-fe04-41ca-ab8b-5514061bd467
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 41
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-5fd5af96-fcc5-4ae7-bdc6-85d7ae3e05ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fd5af96-fcc5-4ae7-bdc6-85d7ae3e05ae
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fd5af96-fcc5-4ae7-bdc6-85d7ae3e05ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 40
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-5105827a-96bd-400c-9c7f-2d360a604278

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5105827a-96bd-400c-9c7f-2d360a604278
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-5105827a-96bd-400c-9c7f-2d360a604278
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 39
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-81259ad1-14fa-4fd0-98c6-06ab9ae402f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81259ad1-14fa-4fd0-98c6-06ab9ae402f7
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-81259ad1-14fa-4fd0-98c6-06ab9ae402f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 38
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-93a4638c-5716-4753-84d5-4bee6b8cf5e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93a4638c-5716-4753-84d5-4bee6b8cf5e5
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-93a4638c-5716-4753-84d5-4bee6b8cf5e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 37
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-3675631a-4dc1-48a3-a5d0-793bba3faf1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3675631a-4dc1-48a3-a5d0-793bba3faf1a
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-3675631a-4dc1-48a3-a5d0-793bba3faf1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 36
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-93e175d5-f8a8-4a7d-8884-ed15f5ac646b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93e175d5-f8a8-4a7d-8884-ed15f5ac646b
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-93e175d5-f8a8-4a7d-8884-ed15f5ac646b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 35
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-dfa71b8e-d4dd-4df0-ab3d-1e7f5603370b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfa71b8e-d4dd-4df0-ab3d-1e7f5603370b
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-dfa71b8e-d4dd-4df0-ab3d-1e7f5603370b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 34
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-9164fe7b-b50e-4a8b-8f12-da73f72ae2c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9164fe7b-b50e-4a8b-8f12-da73f72ae2c7
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-9164fe7b-b50e-4a8b-8f12-da73f72ae2c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 33
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-87cfc324-54b2-47dd-bf98-4b3249eb1545

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87cfc324-54b2-47dd-bf98-4b3249eb1545
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-87cfc324-54b2-47dd-bf98-4b3249eb1545
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 32
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc9e7fd7-67e7-4046-99fa-29e72adb71f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc9e7fd7-67e7-4046-99fa-29e72adb71f9
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc9e7fd7-67e7-4046-99fa-29e72adb71f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 31
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-54f03eab-deff-4f77-8830-c7afc143250a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54f03eab-deff-4f77-8830-c7afc143250a
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-54f03eab-deff-4f77-8830-c7afc143250a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 30
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-4a6e1117-8905-4732-b4dc-f9036cdfccc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a6e1117-8905-4732-b4dc-f9036cdfccc9
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a6e1117-8905-4732-b4dc-f9036cdfccc9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 29
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-59a848e4-b3a5-4b5b-adea-3902e4e09266

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59a848e4-b3a5-4b5b-adea-3902e4e09266
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-59a848e4-b3a5-4b5b-adea-3902e4e09266
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 28
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-9eb0d5c2-df79-421f-a575-9dba54d4a26a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9eb0d5c2-df79-421f-a575-9dba54d4a26a
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-9eb0d5c2-df79-421f-a575-9dba54d4a26a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 27
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-ab6405ce-2e1e-4215-9048-25ab93ac3d0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab6405ce-2e1e-4215-9048-25ab93ac3d0d
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab6405ce-2e1e-4215-9048-25ab93ac3d0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 26
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-212fc0a8-0db0-439b-be91-7ca46c72dd05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-212fc0a8-0db0-439b-be91-7ca46c72dd05
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-212fc0a8-0db0-439b-be91-7ca46c72dd05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 25
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-d42350cd-ba54-46a1-800a-6faaee798dc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d42350cd-ba54-46a1-800a-6faaee798dc9
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-d42350cd-ba54-46a1-800a-6faaee798dc9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 24
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-37b901a0-c98f-452a-9325-2de6677ff3c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37b901a0-c98f-452a-9325-2de6677ff3c4
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-37b901a0-c98f-452a-9325-2de6677ff3c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 23
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-6c438293-cd6a-4f47-9931-431d6a5c29ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c438293-cd6a-4f47-9931-431d6a5c29ef
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c438293-cd6a-4f47-9931-431d6a5c29ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 22
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-5b1fc979-f932-4cbb-9885-852556b5c5a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b1fc979-f932-4cbb-9885-852556b5c5a9
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b1fc979-f932-4cbb-9885-852556b5c5a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 21
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-0819bebc-21fc-44c8-958a-a506db605b3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0819bebc-21fc-44c8-958a-a506db605b3f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-0819bebc-21fc-44c8-958a-a506db605b3f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 20
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-08f13fe1-193a-40b9-9540-a3a5e797c4f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08f13fe1-193a-40b9-9540-a3a5e797c4f9
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-08f13fe1-193a-40b9-9540-a3a5e797c4f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 19
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-1387f5a1-1091-4924-a5f0-b0cffa7696ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1387f5a1-1091-4924-a5f0-b0cffa7696ed
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-1387f5a1-1091-4924-a5f0-b0cffa7696ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 18
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-ed3794ba-1f76-463b-8db5-243171f6654d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed3794ba-1f76-463b-8db5-243171f6654d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed3794ba-1f76-463b-8db5-243171f6654d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 17
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-5cc8d317-ee9d-4114-998d-11e860b33216

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cc8d317-ee9d-4114-998d-11e860b33216
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-5cc8d317-ee9d-4114-998d-11e860b33216
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 16
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-8e0beb9a-bb41-42fe-a9a1-a998b003f685

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e0beb9a-bb41-42fe-a9a1-a998b003f685
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e0beb9a-bb41-42fe-a9a1-a998b003f685
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 15
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-3ee1e595-1a94-4da8-afb6-fc00c03ce137

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ee1e595-1a94-4da8-afb6-fc00c03ce137
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ee1e595-1a94-4da8-afb6-fc00c03ce137
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 14
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-1e15bf8a-b1fb-43c4-8446-2f2995e7bcaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e15bf8a-b1fb-43c4-8446-2f2995e7bcaf
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e15bf8a-b1fb-43c4-8446-2f2995e7bcaf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 13
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-cd366703-3f02-4697-ada4-9d89ec934f96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd366703-3f02-4697-ada4-9d89ec934f96
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd366703-3f02-4697-ada4-9d89ec934f96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 12
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-390f34e6-9329-4b3b-b6cc-f840f52dc3a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-390f34e6-9329-4b3b-b6cc-f840f52dc3a6
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-390f34e6-9329-4b3b-b6cc-f840f52dc3a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 11
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-2dd7d90c-0db1-4bf7-8ae1-841faa5a125e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dd7d90c-0db1-4bf7-8ae1-841faa5a125e
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-2dd7d90c-0db1-4bf7-8ae1-841faa5a125e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 10
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-3892e3f0-0e78-4f54-b0aa-256e3ba028db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3892e3f0-0e78-4f54-b0aa-256e3ba028db
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-3892e3f0-0e78-4f54-b0aa-256e3ba028db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 9
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-f30c72c9-2d38-4c5b-b837-a01031e1e69a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f30c72c9-2d38-4c5b-b837-a01031e1e69a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-f30c72c9-2d38-4c5b-b837-a01031e1e69a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 8
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-d82a56a4-b45b-447d-834b-7682c1e67765

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d82a56a4-b45b-447d-834b-7682c1e67765
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-d82a56a4-b45b-447d-834b-7682c1e67765
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 7
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-9ac9a898-ec48-47e6-9ae4-453562b30609

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ac9a898-ec48-47e6-9ae4-453562b30609
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ac9a898-ec48-47e6-9ae4-453562b30609
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 6
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-0cd4d442-d1ad-4d8a-9b05-a00e91843804

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cd4d442-d1ad-4d8a-9b05-a00e91843804
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-0cd4d442-d1ad-4d8a-9b05-a00e91843804
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 5
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-c2a2a2cd-0e25-4a65-a580-992973f0fc4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2a2a2cd-0e25-4a65-a580-992973f0fc4a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2a2a2cd-0e25-4a65-a580-992973f0fc4a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 4
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-919ee4a2-5293-4470-abe9-b75f67be7c3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-919ee4a2-5293-4470-abe9-b75f67be7c3d
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-919ee4a2-5293-4470-abe9-b75f67be7c3d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 3
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-ece65482-1e40-4482-8eb7-23ec5cb15c3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ece65482-1e40-4482-8eb7-23ec5cb15c3c
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-ece65482-1e40-4482-8eb7-23ec5cb15c3c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 2
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-5d482cab-7177-42eb-aa0c-3eb1fa2ca0fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d482cab-7177-42eb-aa0c-3eb1fa2ca0fc
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d482cab-7177-42eb-aa0c-3eb1fa2ca0fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 1
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-92f77605-b145-4d41-a5db-9792c39b09fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92f77605-b145-4d41-a5db-9792c39b09fe
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-92f77605-b145-4d41-a5db-9792c39b09fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-d5db6017-dd1f-4805-b431-04852eab2ef8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5db6017-dd1f-4805-b431-04852eab2ef8
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d5db6017-dd1f-4805-b431-04852eab2ef8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 9
Retry-After: 9
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d5db6017-dd1f-4805-b431-04852eab2ef8"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-fd240681-fba9-431c-aa16-19ad72cddac6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd240681-fba9-431c-aa16-19ad72cddac6
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fd240681-fba9-431c-aa16-19ad72cddac6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 9
Retry-After: 9
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fd240681-fba9-431c-aa16-19ad72cddac6"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-ff59e6c9-ff38-444f-bc6e-ddc5bf2b5227

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff59e6c9-ff38-444f-bc6e-ddc5bf2b5227
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff59e6c9-ff38-444f-bc6e-ddc5bf2b5227
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ff59e6c9-ff38-444f-bc6e-ddc5bf2b5227"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-81cbec20-f4f5-4f63-8ed4-50462612cca5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81cbec20-f4f5-4f63-8ed4-50462612cca5
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81cbec20-f4f5-4f63-8ed4-50462612cca5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-81cbec20-f4f5-4f63-8ed4-50462612cca5"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-a6851efc-355f-4955-8ab4-16398bc82549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6851efc-355f-4955-8ab4-16398bc82549
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a6851efc-355f-4955-8ab4-16398bc82549
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 7
Retry-After: 7
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a6851efc-355f-4955-8ab4-16398bc82549"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-9f048ac2-324b-4e54-a7f7-dd73dcc833eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f048ac2-324b-4e54-a7f7-dd73dcc833eb
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f048ac2-324b-4e54-a7f7-dd73dcc833eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 7
Retry-After: 7
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9f048ac2-324b-4e54-a7f7-dd73dcc833eb"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-c80c8ca7-fd97-4a5c-987a-1a0c7a66584a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c80c8ca7-fd97-4a5c-987a-1a0c7a66584a
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c80c8ca7-fd97-4a5c-987a-1a0c7a66584a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 6
Retry-After: 6
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c80c8ca7-fd97-4a5c-987a-1a0c7a66584a"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-72f996d1-159e-43bb-b0e4-dc15f59effeb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72f996d1-159e-43bb-b0e4-dc15f59effeb
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72f996d1-159e-43bb-b0e4-dc15f59effeb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 6
Retry-After: 6
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-72f996d1-159e-43bb-b0e4-dc15f59effeb"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-3b6bb912-c080-481a-bf50-c2e5da04b1ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b6bb912-c080-481a-bf50-c2e5da04b1ba
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b6bb912-c080-481a-bf50-c2e5da04b1ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 5
Retry-After: 5
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3b6bb912-c080-481a-bf50-c2e5da04b1ba"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-fa8e049a-3e86-48de-ae5f-6974740d8ac3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa8e049a-3e86-48de-ae5f-6974740d8ac3
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa8e049a-3e86-48de-ae5f-6974740d8ac3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 5
Retry-After: 5
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fa8e049a-3e86-48de-ae5f-6974740d8ac3"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-d8892c89-0cd5-4586-8867-c67bc0901859

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8892c89-0cd5-4586-8867-c67bc0901859
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8892c89-0cd5-4586-8867-c67bc0901859
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 4
Retry-After: 4
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d8892c89-0cd5-4586-8867-c67bc0901859"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-759cef39-d564-4348-ba01-56f6980ec575

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-759cef39-d564-4348-ba01-56f6980ec575
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-759cef39-d564-4348-ba01-56f6980ec575
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 4
Retry-After: 4
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-759cef39-d564-4348-ba01-56f6980ec575"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-7bc60dc6-7d3f-4a1f-97ef-382ede023010

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bc60dc6-7d3f-4a1f-97ef-382ede023010
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7bc60dc6-7d3f-4a1f-97ef-382ede023010
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 3
Retry-After: 3
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7bc60dc6-7d3f-4a1f-97ef-382ede023010"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-df896b0d-6a19-4e4a-b29a-030ed2d849d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df896b0d-6a19-4e4a-b29a-030ed2d849d1
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df896b0d-6a19-4e4a-b29a-030ed2d849d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 3
Retry-After: 3
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-df896b0d-6a19-4e4a-b29a-030ed2d849d1"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-fb233ea2-bd23-41da-84ca-80d171e256a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb233ea2-bd23-41da-84ca-80d171e256a6
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb233ea2-bd23-41da-84ca-80d171e256a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 2
Retry-After: 2
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fb233ea2-bd23-41da-84ca-80d171e256a6"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-9a87f81e-30de-4d93-9ee2-72e128855b2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a87f81e-30de-4d93-9ee2-72e128855b2d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9a87f81e-30de-4d93-9ee2-72e128855b2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 2
Retry-After: 2
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9a87f81e-30de-4d93-9ee2-72e128855b2d"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-10250bec-0146-49a0-86c8-e7f1e11f30a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10250bec-0146-49a0-86c8-e7f1e11f30a7
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-10250bec-0146-49a0-86c8-e7f1e11f30a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 1
Retry-After: 1
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-10250bec-0146-49a0-86c8-e7f1e11f30a7"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-881e683e-b40d-4df8-87b7-b08079ec10f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-881e683e-b40d-4df8-87b7-b08079ec10f8
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-881e683e-b40d-4df8-87b7-b08079ec10f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 1
Retry-After: 1
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-881e683e-b40d-4df8-87b7-b08079ec10f8"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-e7195ab4-aa51-4602-b3cf-588ba81d967f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7195ab4-aa51-4602-b3cf-588ba81d967f
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7195ab4-aa51-4602-b3cf-588ba81d967f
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

{"id":"acc_dc2da1ec-8c6d-44e2-9f7b-3d81d8ff9a79","handle":"qa-998c3a9bbc9f","displayName":"QA 998c3a9bbc9f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.498210218Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dd33bcb1-4e2b-42bd-9568-244018e9daab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd33bcb1-4e2b-42bd-9568-244018e9daab
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 02 Jan 2027 09:19:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dd33bcb1-4e2b-42bd-9568-244018e9daab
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

## 83. POST /v1/auth/token

```text
#83 POST http://localhost:7070/v1/auth/token
correlation: qa-f1a9116e-b658-4251-b45d-a6043cac7623

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1a9116e-b658-4251-b45d-a6043cac7623
Content-Type: application/json

--- request body ---
{"handle":"qa-998c3a9bbc9f","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1a9116e-b658-4251-b45d-a6043cac7623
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f1a9116e-b658-4251-b45d-a6043cac7623"}
```
