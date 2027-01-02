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
| 1 | `POST /v1/accounts` | 201 | 357 | `qa-713a56d9-8a95-4aec-800a-ef9ebff25904` |
| 2 | `POST /v1/auth/token` | 200 | 25 | `qa-1500791f-222e-40a2-bf94-436fe1d00ec3` |
| 3 | `GET /v1/accounts/me` | 200 | 27 | `qa-79634e87-5183-432f-8a53-26fecd57126e` |
| 4 | `GET /v1/accounts/me` | 200 | 9 | `qa-0fa73b94-45c4-4805-8ae7-f9791d73cd5b` |
| 5 | `GET /v1/accounts/me` | 200 | 11 | `qa-80306ba1-d3b4-4f73-8796-7a8c7323f11b` |
| 6 | `GET /v1/accounts/me` | 200 | 12 | `qa-4ea57e0c-ce36-43d1-afc7-cdff63e94e2a` |
| 7 | `GET /v1/accounts/me` | 200 | 18 | `qa-2df3968f-8749-4fb1-907d-76c621297620` |
| 8 | `GET /v1/accounts/me` | 200 | 24 | `qa-e7de00da-87cb-47c4-bfe6-f1721eaabccc` |
| 9 | `GET /v1/accounts/me` | 200 | 15 | `qa-50436faf-b504-4d83-a81b-141e16d6e8a3` |
| 10 | `GET /v1/accounts/me` | 200 | 10 | `qa-c2b6b350-9eef-4cf1-9c77-b099d8a7947b` |
| 11 | `GET /v1/accounts/me` | 200 | 12 | `qa-f1532190-693c-46e2-b299-01d2fda71383` |
| 12 | `GET /v1/accounts/me` | 200 | 14 | `qa-00847b1c-b026-44fc-a38d-ba97280e4fb1` |
| 13 | `GET /v1/accounts/me` | 200 | 14 | `qa-0471a064-c543-4f33-99e7-016ebafbc185` |
| 14 | `GET /v1/accounts/me` | 200 | 10 | `qa-240ea9e3-8746-40bc-9814-07ae5939ad72` |
| 15 | `GET /v1/accounts/me` | 200 | 10 | `qa-00d80dbc-16a8-4c95-bc38-e72af93efb49` |
| 16 | `GET /v1/accounts/me` | 200 | 11 | `qa-f2c429f6-4349-420a-90ab-c0eaa84c6f61` |
| 17 | `GET /v1/accounts/me` | 200 | 9 | `qa-29dd2a17-9beb-431e-9aa4-31846c1d5098` |
| 18 | `GET /v1/accounts/me` | 200 | 7 | `qa-0703149c-a7c0-4557-b0e4-eeb046f0983c` |
| 19 | `GET /v1/accounts/me` | 200 | 6 | `qa-d053e94b-4ce8-47fb-a0ea-1ed9dc719416` |
| 20 | `GET /v1/accounts/me` | 200 | 10 | `qa-e17eb781-73eb-49b5-8330-a231ebea968e` |
| 21 | `GET /v1/accounts/me` | 200 | 6 | `qa-f60c06e7-27b6-4ae0-a9ad-5f76c4c14bd6` |
| 22 | `GET /v1/accounts/me` | 200 | 4 | `qa-9a5eaf56-93a9-4887-8380-0dd4e3a4389f` |
| 23 | `GET /v1/accounts/me` | 200 | 6 | `qa-de3e168d-f207-430c-b62b-1d2e272f65a2` |
| 24 | `GET /v1/accounts/me` | 200 | 5 | `qa-ad8203a1-fd69-447c-a937-7ac3370f1df0` |
| 25 | `GET /v1/accounts/me` | 200 | 4 | `qa-cba98f4a-c2f9-48b0-97f7-057e5a26b811` |
| 26 | `GET /v1/accounts/me` | 200 | 4 | `qa-6845dc9e-1e57-4586-af2d-9ffd2e30adee` |
| 27 | `GET /v1/accounts/me` | 200 | 6 | `qa-33bbeb05-2f65-431e-b376-eb0b273ab6e6` |
| 28 | `GET /v1/accounts/me` | 200 | 10 | `qa-3eb73912-e392-4782-89cc-eca5f73910ac` |
| 29 | `GET /v1/accounts/me` | 200 | 7 | `qa-e0e21611-17e8-415b-9671-518a951e2cf7` |
| 30 | `GET /v1/accounts/me` | 200 | 6 | `qa-34c9f9bc-d7d8-4657-95ca-142daa5edb0d` |
| 31 | `GET /v1/accounts/me` | 200 | 8 | `qa-fa4b592e-1a8d-4d75-a140-d6c8328c8745` |
| 32 | `GET /v1/accounts/me` | 200 | 9 | `qa-45b58dcd-2018-4295-be58-6afcc74d4726` |
| 33 | `GET /v1/accounts/me` | 200 | 8 | `qa-826165e3-d56a-494f-87ed-12032cf5ba4a` |
| 34 | `GET /v1/accounts/me` | 200 | 4 | `qa-88c9a9f0-5caa-4350-ab12-80dddf1a4195` |
| 35 | `GET /v1/accounts/me` | 200 | 7 | `qa-dd6598f8-24aa-4bb6-ba38-b737d1149dbf` |
| 36 | `GET /v1/accounts/me` | 200 | 6 | `qa-7a389a9c-50ae-42f7-914a-4242ca6e8b09` |
| 37 | `GET /v1/accounts/me` | 200 | 6 | `qa-c18eb77e-4e00-4b36-aa8b-e57231584139` |
| 38 | `GET /v1/accounts/me` | 200 | 5 | `qa-525e5a66-d39c-4ea6-b2ce-1d072242f64a` |
| 39 | `GET /v1/accounts/me` | 200 | 5 | `qa-e4bafc21-d421-4cbb-be93-1c22dea1d422` |
| 40 | `GET /v1/accounts/me` | 200 | 5 | `qa-9b174f0e-ac36-48c1-b641-d95c7ae6999b` |
| 41 | `GET /v1/accounts/me` | 200 | 3 | `qa-bab865a7-40cf-4c92-940b-881a985e6629` |
| 42 | `GET /v1/accounts/me` | 200 | 4 | `qa-dcdf8223-1e4a-450e-8778-698b24970152` |
| 43 | `GET /v1/accounts/me` | 200 | 3 | `qa-9061f89c-d329-4ffc-a613-4317023c17aa` |
| 44 | `GET /v1/accounts/me` | 200 | 3 | `qa-022492c6-b854-48f8-ba51-e70e7feb3e9b` |
| 45 | `GET /v1/accounts/me` | 200 | 6 | `qa-83af38ad-08bf-4b27-a141-63df6fecabcc` |
| 46 | `GET /v1/accounts/me` | 200 | 3 | `qa-efcf3305-49db-4f11-9d30-0cfc75bf6faa` |
| 47 | `GET /v1/accounts/me` | 200 | 7 | `qa-36f22187-e84c-4cbf-9920-c70609cd5733` |
| 48 | `GET /v1/accounts/me` | 200 | 7 | `qa-61b2e268-842f-4adb-b890-477d6d97673c` |
| 49 | `GET /v1/accounts/me` | 200 | 4 | `qa-49d47af7-8247-4b74-9a47-dffc88025357` |
| 50 | `GET /v1/accounts/me` | 200 | 4 | `qa-407a05d4-4506-4743-ae4b-d71f7484e877` |
| 51 | `GET /v1/accounts/me` | 200 | 5 | `qa-cd8f1bc9-fea9-4324-ae86-db43a64d3a47` |
| 52 | `GET /v1/accounts/me` | 200 | 4 | `qa-3393007b-153e-4bcc-9d7d-3862f1a37ba4` |
| 53 | `GET /v1/accounts/me` | 200 | 6 | `qa-f305cb32-5051-431f-a9fa-974ac09912cd` |
| 54 | `GET /v1/accounts/me` | 200 | 5 | `qa-f5f89a28-e1d8-448e-802d-a63a31598005` |
| 55 | `GET /v1/accounts/me` | 200 | 3 | `qa-610ca21d-228d-4bda-9956-99133a98b98e` |
| 56 | `GET /v1/accounts/me` | 200 | 3 | `qa-ea957534-d2b3-4cbc-acdc-d49fdba7a4c4` |
| 57 | `GET /v1/accounts/me` | 200 | 6 | `qa-7395fc7b-c4e6-465f-99ec-0083ba40a9f2` |
| 58 | `GET /v1/accounts/me` | 200 | 3 | `qa-bb095ba2-566d-422c-973a-b098a0809c8e` |
| 59 | `GET /v1/accounts/me` | 200 | 4 | `qa-32fc6bfc-5a70-4192-b3f9-72d5a093ce23` |
| 60 | `GET /v1/accounts/me` | 200 | 6 | `qa-75c1ea26-1a93-452c-ae95-6379ac646125` |
| 61 | `GET /v1/accounts/me` | 200 | 3 | `qa-4b5e3b67-58f4-4a71-ab97-8bce07d65327` |
| 62 | `GET /v1/accounts/me` | 200 | 3 | `qa-1469a378-dbdf-4019-8b5c-ad9cefad1418` |
| 63 | `GET /v1/accounts/me` | 429 | 5 | `qa-69c938ec-67a1-4b2c-a1c5-b525b362102a` |
| 64 | `GET /v1/accounts/me` | 429 | 6 | `qa-42214b1f-e35d-45a8-ab37-bcbc714da366` |
| 65 | `GET /v1/accounts/me` | 429 | 7 | `qa-aa5fc7df-0fc2-4703-ba40-c3eb797c0a62` |
| 66 | `GET /v1/accounts/me` | 429 | 4 | `qa-d3c47cf1-7fa8-4cae-a7c1-4baaa3054f5d` |
| 67 | `GET /v1/accounts/me` | 429 | 5 | `qa-e70c43e8-cb17-4d56-82fd-3eacda00cb30` |
| 68 | `GET /v1/accounts/me` | 429 | 4 | `qa-9727a3aa-7093-4384-9bb4-86d3f7d05faf` |
| 69 | `GET /v1/accounts/me` | 429 | 5 | `qa-86b3f225-e45e-433a-9ce9-64432b856b87` |
| 70 | `GET /v1/accounts/me` | 429 | 5 | `qa-81b5fc12-dc96-4672-85ab-36b4b2c98faa` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-7a3ce744-cf07-4a63-85ae-585a2692f87b` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-25de158e-4219-4108-a00f-8194ee3aad0c` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-1de30bd5-f11d-4d89-a121-e39d3b2aace9` |
| 74 | `GET /v1/accounts/me` | 429 | 5 | `qa-7addfbbd-7b4e-4e27-8934-9f63ae343956` |
| 75 | `GET /v1/accounts/me` | 429 | 4 | `qa-1b9593a7-36b9-4428-87a1-799a9f09eee2` |
| 76 | `GET /v1/accounts/me` | 429 | 5 | `qa-7e823712-613a-4c02-a02b-c4b07fb426ab` |
| 77 | `GET /v1/accounts/me` | 429 | 4 | `qa-6127a16b-81ca-4ea0-ba51-70fc77c99d76` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-3445d05d-4f56-4666-9026-f3b766ec4ec9` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-a30ec57e-7334-4cfc-a979-ddf1f55dad44` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-2cbc73a5-55ef-4e6d-860a-27068411fee3` |
| 81 | `GET /v1/accounts/me` | 200 | 4 | `qa-4e1da76e-db60-453a-9309-6a21deac9ef6` |
| 82 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-80ab2f6b-f7c9-44b9-9c2d-644acd50971e` |
| 83 | `POST /v1/auth/token` | 401 | 2 | `qa-c2acb5b8-fdc3-4417-99fb-718d78ae7171` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-713a56d9-8a95-4aec-800a-ef9ebff25904

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-713a56d9-8a95-4aec-800a-ef9ebff25904
Content-Type: application/json

--- request body ---
{"handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","password":"****","region":"eu"}

--- response: 201 in 357 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-713a56d9-8a95-4aec-800a-ef9ebff25904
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
Location: /v1/accounts/qa-9d80ccfeb468
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1500791f-222e-40a2-bf94-436fe1d00ec3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1500791f-222e-40a2-bf94-436fe1d00ec3
Content-Type: application/json

--- request body ---
{"handle":"qa-9d80ccfeb468","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-1500791f-222e-40a2-bf94-436fe1d00ec3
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-79634e87-5183-432f-8a53-26fecd57126e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79634e87-5183-432f-8a53-26fecd57126e
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-79634e87-5183-432f-8a53-26fecd57126e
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-0fa73b94-45c4-4805-8ae7-f9791d73cd5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fa73b94-45c4-4805-8ae7-f9791d73cd5b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0fa73b94-45c4-4805-8ae7-f9791d73cd5b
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-80306ba1-d3b4-4f73-8796-7a8c7323f11b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80306ba1-d3b4-4f73-8796-7a8c7323f11b
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-80306ba1-d3b4-4f73-8796-7a8c7323f11b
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-4ea57e0c-ce36-43d1-afc7-cdff63e94e2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ea57e0c-ce36-43d1-afc7-cdff63e94e2a
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ea57e0c-ce36-43d1-afc7-cdff63e94e2a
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-2df3968f-8749-4fb1-907d-76c621297620

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2df3968f-8749-4fb1-907d-76c621297620
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-2df3968f-8749-4fb1-907d-76c621297620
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-e7de00da-87cb-47c4-bfe6-f1721eaabccc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7de00da-87cb-47c4-bfe6-f1721eaabccc
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7de00da-87cb-47c4-bfe6-f1721eaabccc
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-50436faf-b504-4d83-a81b-141e16d6e8a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50436faf-b504-4d83-a81b-141e16d6e8a3
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-50436faf-b504-4d83-a81b-141e16d6e8a3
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-c2b6b350-9eef-4cf1-9c77-b099d8a7947b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2b6b350-9eef-4cf1-9c77-b099d8a7947b
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2b6b350-9eef-4cf1-9c77-b099d8a7947b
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-f1532190-693c-46e2-b299-01d2fda71383

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1532190-693c-46e2-b299-01d2fda71383
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1532190-693c-46e2-b299-01d2fda71383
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-00847b1c-b026-44fc-a38d-ba97280e4fb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00847b1c-b026-44fc-a38d-ba97280e4fb1
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-00847b1c-b026-44fc-a38d-ba97280e4fb1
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-0471a064-c543-4f33-99e7-016ebafbc185

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0471a064-c543-4f33-99e7-016ebafbc185
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0471a064-c543-4f33-99e7-016ebafbc185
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-240ea9e3-8746-40bc-9814-07ae5939ad72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-240ea9e3-8746-40bc-9814-07ae5939ad72
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-240ea9e3-8746-40bc-9814-07ae5939ad72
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-00d80dbc-16a8-4c95-bc38-e72af93efb49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00d80dbc-16a8-4c95-bc38-e72af93efb49
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-00d80dbc-16a8-4c95-bc38-e72af93efb49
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-f2c429f6-4349-420a-90ab-c0eaa84c6f61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2c429f6-4349-420a-90ab-c0eaa84c6f61
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2c429f6-4349-420a-90ab-c0eaa84c6f61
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-29dd2a17-9beb-431e-9aa4-31846c1d5098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29dd2a17-9beb-431e-9aa4-31846c1d5098
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-29dd2a17-9beb-431e-9aa4-31846c1d5098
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-0703149c-a7c0-4557-b0e4-eeb046f0983c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0703149c-a7c0-4557-b0e4-eeb046f0983c
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0703149c-a7c0-4557-b0e4-eeb046f0983c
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-d053e94b-4ce8-47fb-a0ea-1ed9dc719416

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d053e94b-4ce8-47fb-a0ea-1ed9dc719416
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-d053e94b-4ce8-47fb-a0ea-1ed9dc719416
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-e17eb781-73eb-49b5-8330-a231ebea968e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e17eb781-73eb-49b5-8330-a231ebea968e
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-e17eb781-73eb-49b5-8330-a231ebea968e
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-f60c06e7-27b6-4ae0-a9ad-5f76c4c14bd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f60c06e7-27b6-4ae0-a9ad-5f76c4c14bd6
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-f60c06e7-27b6-4ae0-a9ad-5f76c4c14bd6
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-9a5eaf56-93a9-4887-8380-0dd4e3a4389f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a5eaf56-93a9-4887-8380-0dd4e3a4389f
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a5eaf56-93a9-4887-8380-0dd4e3a4389f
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-de3e168d-f207-430c-b62b-1d2e272f65a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de3e168d-f207-430c-b62b-1d2e272f65a2
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-de3e168d-f207-430c-b62b-1d2e272f65a2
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-ad8203a1-fd69-447c-a937-7ac3370f1df0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad8203a1-fd69-447c-a937-7ac3370f1df0
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad8203a1-fd69-447c-a937-7ac3370f1df0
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-cba98f4a-c2f9-48b0-97f7-057e5a26b811

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cba98f4a-c2f9-48b0-97f7-057e5a26b811
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-cba98f4a-c2f9-48b0-97f7-057e5a26b811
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-6845dc9e-1e57-4586-af2d-9ffd2e30adee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6845dc9e-1e57-4586-af2d-9ffd2e30adee
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-6845dc9e-1e57-4586-af2d-9ffd2e30adee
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-33bbeb05-2f65-431e-b376-eb0b273ab6e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33bbeb05-2f65-431e-b376-eb0b273ab6e6
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-33bbeb05-2f65-431e-b376-eb0b273ab6e6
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-3eb73912-e392-4782-89cc-eca5f73910ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3eb73912-e392-4782-89cc-eca5f73910ac
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-3eb73912-e392-4782-89cc-eca5f73910ac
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-e0e21611-17e8-415b-9671-518a951e2cf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0e21611-17e8-415b-9671-518a951e2cf7
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0e21611-17e8-415b-9671-518a951e2cf7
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-34c9f9bc-d7d8-4657-95ca-142daa5edb0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34c9f9bc-d7d8-4657-95ca-142daa5edb0d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-34c9f9bc-d7d8-4657-95ca-142daa5edb0d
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-fa4b592e-1a8d-4d75-a140-d6c8328c8745

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa4b592e-1a8d-4d75-a140-d6c8328c8745
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa4b592e-1a8d-4d75-a140-d6c8328c8745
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-45b58dcd-2018-4295-be58-6afcc74d4726

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45b58dcd-2018-4295-be58-6afcc74d4726
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-45b58dcd-2018-4295-be58-6afcc74d4726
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-826165e3-d56a-494f-87ed-12032cf5ba4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-826165e3-d56a-494f-87ed-12032cf5ba4a
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-826165e3-d56a-494f-87ed-12032cf5ba4a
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-88c9a9f0-5caa-4350-ab12-80dddf1a4195

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88c9a9f0-5caa-4350-ab12-80dddf1a4195
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-88c9a9f0-5caa-4350-ab12-80dddf1a4195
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-dd6598f8-24aa-4bb6-ba38-b737d1149dbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd6598f8-24aa-4bb6-ba38-b737d1149dbf
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd6598f8-24aa-4bb6-ba38-b737d1149dbf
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-7a389a9c-50ae-42f7-914a-4242ca6e8b09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a389a9c-50ae-42f7-914a-4242ca6e8b09
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a389a9c-50ae-42f7-914a-4242ca6e8b09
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-c18eb77e-4e00-4b36-aa8b-e57231584139

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c18eb77e-4e00-4b36-aa8b-e57231584139
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-c18eb77e-4e00-4b36-aa8b-e57231584139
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-525e5a66-d39c-4ea6-b2ce-1d072242f64a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-525e5a66-d39c-4ea6-b2ce-1d072242f64a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-525e5a66-d39c-4ea6-b2ce-1d072242f64a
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-e4bafc21-d421-4cbb-be93-1c22dea1d422

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4bafc21-d421-4cbb-be93-1c22dea1d422
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4bafc21-d421-4cbb-be93-1c22dea1d422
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-9b174f0e-ac36-48c1-b641-d95c7ae6999b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b174f0e-ac36-48c1-b641-d95c7ae6999b
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b174f0e-ac36-48c1-b641-d95c7ae6999b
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-bab865a7-40cf-4c92-940b-881a985e6629

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bab865a7-40cf-4c92-940b-881a985e6629
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-bab865a7-40cf-4c92-940b-881a985e6629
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-dcdf8223-1e4a-450e-8778-698b24970152

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcdf8223-1e4a-450e-8778-698b24970152
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcdf8223-1e4a-450e-8778-698b24970152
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-9061f89c-d329-4ffc-a613-4317023c17aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9061f89c-d329-4ffc-a613-4317023c17aa
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-9061f89c-d329-4ffc-a613-4317023c17aa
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-022492c6-b854-48f8-ba51-e70e7feb3e9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-022492c6-b854-48f8-ba51-e70e7feb3e9b
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-022492c6-b854-48f8-ba51-e70e7feb3e9b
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-83af38ad-08bf-4b27-a141-63df6fecabcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83af38ad-08bf-4b27-a141-63df6fecabcc
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-83af38ad-08bf-4b27-a141-63df6fecabcc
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-efcf3305-49db-4f11-9d30-0cfc75bf6faa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efcf3305-49db-4f11-9d30-0cfc75bf6faa
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-efcf3305-49db-4f11-9d30-0cfc75bf6faa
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-36f22187-e84c-4cbf-9920-c70609cd5733

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36f22187-e84c-4cbf-9920-c70609cd5733
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-36f22187-e84c-4cbf-9920-c70609cd5733
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 15
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-61b2e268-842f-4adb-b890-477d6d97673c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61b2e268-842f-4adb-b890-477d6d97673c
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-61b2e268-842f-4adb-b890-477d6d97673c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 14
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-49d47af7-8247-4b74-9a47-dffc88025357

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49d47af7-8247-4b74-9a47-dffc88025357
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-49d47af7-8247-4b74-9a47-dffc88025357
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 13
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-407a05d4-4506-4743-ae4b-d71f7484e877

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-407a05d4-4506-4743-ae4b-d71f7484e877
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-407a05d4-4506-4743-ae4b-d71f7484e877
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 12
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-cd8f1bc9-fea9-4324-ae86-db43a64d3a47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd8f1bc9-fea9-4324-ae86-db43a64d3a47
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd8f1bc9-fea9-4324-ae86-db43a64d3a47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 11
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-3393007b-153e-4bcc-9d7d-3862f1a37ba4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3393007b-153e-4bcc-9d7d-3862f1a37ba4
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-3393007b-153e-4bcc-9d7d-3862f1a37ba4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 10
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-f305cb32-5051-431f-a9fa-974ac09912cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f305cb32-5051-431f-a9fa-974ac09912cd
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-f305cb32-5051-431f-a9fa-974ac09912cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 9
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-f5f89a28-e1d8-448e-802d-a63a31598005

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5f89a28-e1d8-448e-802d-a63a31598005
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5f89a28-e1d8-448e-802d-a63a31598005
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 8
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-610ca21d-228d-4bda-9956-99133a98b98e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-610ca21d-228d-4bda-9956-99133a98b98e
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-610ca21d-228d-4bda-9956-99133a98b98e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 7
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-ea957534-d2b3-4cbc-acdc-d49fdba7a4c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea957534-d2b3-4cbc-acdc-d49fdba7a4c4
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea957534-d2b3-4cbc-acdc-d49fdba7a4c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 6
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-7395fc7b-c4e6-465f-99ec-0083ba40a9f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7395fc7b-c4e6-465f-99ec-0083ba40a9f2
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-7395fc7b-c4e6-465f-99ec-0083ba40a9f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 5
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-bb095ba2-566d-422c-973a-b098a0809c8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb095ba2-566d-422c-973a-b098a0809c8e
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb095ba2-566d-422c-973a-b098a0809c8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 4
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-32fc6bfc-5a70-4192-b3f9-72d5a093ce23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32fc6bfc-5a70-4192-b3f9-72d5a093ce23
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-32fc6bfc-5a70-4192-b3f9-72d5a093ce23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 3
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-75c1ea26-1a93-452c-ae95-6379ac646125

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75c1ea26-1a93-452c-ae95-6379ac646125
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-75c1ea26-1a93-452c-ae95-6379ac646125
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 2
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-4b5e3b67-58f4-4a71-ab97-8bce07d65327

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b5e3b67-58f4-4a71-ab97-8bce07d65327
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b5e3b67-58f4-4a71-ab97-8bce07d65327
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 1
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-1469a378-dbdf-4019-8b5c-ad9cefad1418

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1469a378-dbdf-4019-8b5c-ad9cefad1418
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-1469a378-dbdf-4019-8b5c-ad9cefad1418
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-69c938ec-67a1-4b2c-a1c5-b525b362102a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69c938ec-67a1-4b2c-a1c5-b525b362102a
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69c938ec-67a1-4b2c-a1c5-b525b362102a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 10
Retry-After: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 10 second(s).","instance":"/v1/accounts/me","correlationId":"qa-69c938ec-67a1-4b2c-a1c5-b525b362102a"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-42214b1f-e35d-45a8-ab37-bcbc714da366

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42214b1f-e35d-45a8-ab37-bcbc714da366
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-42214b1f-e35d-45a8-ab37-bcbc714da366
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-42214b1f-e35d-45a8-ab37-bcbc714da366"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa5fc7df-0fc2-4703-ba40-c3eb797c0a62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa5fc7df-0fc2-4703-ba40-c3eb797c0a62
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aa5fc7df-0fc2-4703-ba40-c3eb797c0a62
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-aa5fc7df-0fc2-4703-ba40-c3eb797c0a62"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-d3c47cf1-7fa8-4cae-a7c1-4baaa3054f5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3c47cf1-7fa8-4cae-a7c1-4baaa3054f5d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3c47cf1-7fa8-4cae-a7c1-4baaa3054f5d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d3c47cf1-7fa8-4cae-a7c1-4baaa3054f5d"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-e70c43e8-cb17-4d56-82fd-3eacda00cb30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e70c43e8-cb17-4d56-82fd-3eacda00cb30
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e70c43e8-cb17-4d56-82fd-3eacda00cb30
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e70c43e8-cb17-4d56-82fd-3eacda00cb30"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-9727a3aa-7093-4384-9bb4-86d3f7d05faf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9727a3aa-7093-4384-9bb4-86d3f7d05faf
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9727a3aa-7093-4384-9bb4-86d3f7d05faf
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9727a3aa-7093-4384-9bb4-86d3f7d05faf"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-86b3f225-e45e-433a-9ce9-64432b856b87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86b3f225-e45e-433a-9ce9-64432b856b87
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-86b3f225-e45e-433a-9ce9-64432b856b87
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-86b3f225-e45e-433a-9ce9-64432b856b87"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-81b5fc12-dc96-4672-85ab-36b4b2c98faa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81b5fc12-dc96-4672-85ab-36b4b2c98faa
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81b5fc12-dc96-4672-85ab-36b4b2c98faa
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-81b5fc12-dc96-4672-85ab-36b4b2c98faa"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-7a3ce744-cf07-4a63-85ae-585a2692f87b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a3ce744-cf07-4a63-85ae-585a2692f87b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a3ce744-cf07-4a63-85ae-585a2692f87b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7a3ce744-cf07-4a63-85ae-585a2692f87b"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-25de158e-4219-4108-a00f-8194ee3aad0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25de158e-4219-4108-a00f-8194ee3aad0c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25de158e-4219-4108-a00f-8194ee3aad0c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-25de158e-4219-4108-a00f-8194ee3aad0c"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-1de30bd5-f11d-4d89-a121-e39d3b2aace9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1de30bd5-f11d-4d89-a121-e39d3b2aace9
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1de30bd5-f11d-4d89-a121-e39d3b2aace9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1de30bd5-f11d-4d89-a121-e39d3b2aace9"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-7addfbbd-7b4e-4e27-8934-9f63ae343956

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7addfbbd-7b4e-4e27-8934-9f63ae343956
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7addfbbd-7b4e-4e27-8934-9f63ae343956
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7addfbbd-7b4e-4e27-8934-9f63ae343956"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-1b9593a7-36b9-4428-87a1-799a9f09eee2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b9593a7-36b9-4428-87a1-799a9f09eee2
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1b9593a7-36b9-4428-87a1-799a9f09eee2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1b9593a7-36b9-4428-87a1-799a9f09eee2"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-7e823712-613a-4c02-a02b-c4b07fb426ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e823712-613a-4c02-a02b-c4b07fb426ab
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7e823712-613a-4c02-a02b-c4b07fb426ab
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7e823712-613a-4c02-a02b-c4b07fb426ab"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-6127a16b-81ca-4ea0-ba51-70fc77c99d76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6127a16b-81ca-4ea0-ba51-70fc77c99d76
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6127a16b-81ca-4ea0-ba51-70fc77c99d76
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6127a16b-81ca-4ea0-ba51-70fc77c99d76"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-3445d05d-4f56-4666-9026-f3b766ec4ec9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3445d05d-4f56-4666-9026-f3b766ec4ec9
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3445d05d-4f56-4666-9026-f3b766ec4ec9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3445d05d-4f56-4666-9026-f3b766ec4ec9"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-a30ec57e-7334-4cfc-a979-ddf1f55dad44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a30ec57e-7334-4cfc-a979-ddf1f55dad44
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a30ec57e-7334-4cfc-a979-ddf1f55dad44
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a30ec57e-7334-4cfc-a979-ddf1f55dad44"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-2cbc73a5-55ef-4e6d-860a-27068411fee3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cbc73a5-55ef-4e6d-860a-27068411fee3
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2cbc73a5-55ef-4e6d-860a-27068411fee3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2cbc73a5-55ef-4e6d-860a-27068411fee3"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-4e1da76e-db60-453a-9309-6a21deac9ef6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e1da76e-db60-453a-9309-6a21deac9ef6
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e1da76e-db60-453a-9309-6a21deac9ef6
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

{"id":"acc_a7111338-2516-46e8-8342-d2f8eaadd9c4","handle":"qa-9d80ccfeb468","displayName":"QA 9d80ccfeb468","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.722510699Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-80ab2f6b-f7c9-44b9-9c2d-644acd50971e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80ab2f6b-f7c9-44b9-9c2d-644acd50971e
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-80ab2f6b-f7c9-44b9-9c2d-644acd50971e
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
correlation: qa-c2acb5b8-fdc3-4417-99fb-718d78ae7171

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2acb5b8-fdc3-4417-99fb-718d78ae7171
Content-Type: application/json

--- request body ---
{"handle":"qa-9d80ccfeb468","password":"****"}

--- response: 401 in 2 ms ---
Date: Fri, 01 Jan 2027 09:55:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c2acb5b8-fdc3-4417-99fb-718d78ae7171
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c2acb5b8-fdc3-4417-99fb-718d78ae7171"}
```
