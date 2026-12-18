# Transcript: Past the limit: 429 with Retry-After, then recovery

| | |
|---|---|
| Test | `com.qaautomation.tests.security.RateLimitTest#exceedingTheLimitIs429ThenRecovers` |
| Features | FEAT-RATE-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 84 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 360 | `qa-35e41667-d881-4ad0-a480-2e8468cc7eab` |
| 2 | `POST /v1/auth/token` | 200 | 49 | `qa-92c60b63-6d97-4d9c-b67d-cae998e9e8d3` |
| 3 | `GET /v1/accounts/me` | 200 | 53 | `qa-bbdd1ae9-bd0d-4efe-881c-885de219b5cc` |
| 4 | `GET /v1/accounts/me` | 200 | 11 | `qa-8e1b27c4-4850-40d7-91b0-76819227fb52` |
| 5 | `GET /v1/accounts/me` | 200 | 11 | `qa-f21777c4-f8b2-4711-b95e-6655f28f0274` |
| 6 | `GET /v1/accounts/me` | 200 | 10 | `qa-1de65fcf-fc7f-4105-a44b-5639d3b64cdf` |
| 7 | `GET /v1/accounts/me` | 200 | 5 | `qa-a397c90b-39fd-4a47-9d8a-6dc03c641d4e` |
| 8 | `GET /v1/accounts/me` | 200 | 8 | `qa-d3d56b5d-9322-4945-b4ae-fa2e0e825730` |
| 9 | `GET /v1/accounts/me` | 200 | 5 | `qa-b5db0b7d-7aae-438f-9acd-980dc9170b13` |
| 10 | `GET /v1/accounts/me` | 200 | 4 | `qa-1882d00b-b901-4855-9631-459d1a5c0e57` |
| 11 | `GET /v1/accounts/me` | 200 | 5 | `qa-6d64605b-aa0c-43a4-a82a-8a5e0ed98b98` |
| 12 | `GET /v1/accounts/me` | 200 | 5 | `qa-0f203a3d-7c40-43cd-aa29-282c89da32a6` |
| 13 | `GET /v1/accounts/me` | 200 | 6 | `qa-84c77a70-8857-46ee-8721-6b89f6f6f4bd` |
| 14 | `GET /v1/accounts/me` | 200 | 4 | `qa-faeaae35-fd8e-4928-9d7c-86b534c7b5df` |
| 15 | `GET /v1/accounts/me` | 200 | 4 | `qa-f27b7329-1c5b-456a-a93e-def65ce5222f` |
| 16 | `GET /v1/accounts/me` | 200 | 6 | `qa-8bd1484e-46f0-4490-9c40-3f5f7c28783f` |
| 17 | `GET /v1/accounts/me` | 200 | 14 | `qa-18bc7875-914f-4816-b17e-34e670041f1e` |
| 18 | `GET /v1/accounts/me` | 200 | 9 | `qa-283f759d-64a8-4ffc-8aee-efcac7e39c17` |
| 19 | `GET /v1/accounts/me` | 200 | 10 | `qa-a5098a75-3e6c-4e10-a37c-c8b348b0d94e` |
| 20 | `GET /v1/accounts/me` | 200 | 5 | `qa-fcb04739-b22c-4e79-b938-7646e725dfd6` |
| 21 | `GET /v1/accounts/me` | 200 | 4 | `qa-79ca9265-a3d4-408e-8550-68777cf602d3` |
| 22 | `GET /v1/accounts/me` | 200 | 4 | `qa-d76bd3a4-0a4e-4fd8-bd91-a2041797eeae` |
| 23 | `GET /v1/accounts/me` | 200 | 4 | `qa-82dfaf07-6cbe-4d39-93a0-c42e441d28bc` |
| 24 | `GET /v1/accounts/me` | 200 | 4 | `qa-11f84530-0ca3-4632-9391-efe0c2e4c242` |
| 25 | `GET /v1/accounts/me` | 200 | 3 | `qa-987a37d5-2dc6-486f-989a-69f053ddcb06` |
| 26 | `GET /v1/accounts/me` | 200 | 4 | `qa-bca8b778-1746-4275-894c-8a3bf082f1aa` |
| 27 | `GET /v1/accounts/me` | 200 | 3 | `qa-2e3e2d59-3abf-4863-a03f-b72a9089d7ed` |
| 28 | `GET /v1/accounts/me` | 200 | 4 | `qa-b3ec711f-84bc-4c95-9978-affe9dbca05e` |
| 29 | `GET /v1/accounts/me` | 200 | 7 | `qa-99419e39-a25a-4c89-bbe7-9330b7c911d7` |
| 30 | `GET /v1/accounts/me` | 200 | 4 | `qa-fbd0d052-64b8-4f6e-ac6f-9447ebca22e9` |
| 31 | `GET /v1/accounts/me` | 200 | 3 | `qa-5c237e52-7b49-41a8-bdd0-be7e506e83a9` |
| 32 | `GET /v1/accounts/me` | 200 | 4 | `qa-96e08f97-5460-4e9c-bcce-6f5a0f3cceaf` |
| 33 | `GET /v1/accounts/me` | 200 | 7 | `qa-a2d4cc1c-aeff-415d-8ba1-14e5f86ad6d5` |
| 34 | `GET /v1/accounts/me` | 200 | 10 | `qa-27634471-9c6c-4afe-a9fd-d661b6c4abc7` |
| 35 | `GET /v1/accounts/me` | 200 | 4 | `qa-a46cb40b-527b-4285-a47f-f84a3313b5e5` |
| 36 | `GET /v1/accounts/me` | 200 | 5 | `qa-e1adeb7a-f323-4ddb-981c-83b0c37a9cec` |
| 37 | `GET /v1/accounts/me` | 200 | 6 | `qa-633cbee2-6f13-4e33-89dd-6530ab84879f` |
| 38 | `GET /v1/accounts/me` | 200 | 3 | `qa-e97964fa-714f-41cc-aa38-432f946742c2` |
| 39 | `GET /v1/accounts/me` | 200 | 8 | `qa-a4bb854e-a853-4852-b24e-4af30c953fe6` |
| 40 | `GET /v1/accounts/me` | 200 | 8 | `qa-48e9aed9-3f44-4311-ba49-5367bed7312e` |
| 41 | `GET /v1/accounts/me` | 200 | 4 | `qa-1d1bbfe8-8d37-4eda-b4fb-775ffcd82112` |
| 42 | `GET /v1/accounts/me` | 200 | 4 | `qa-accb430f-ac31-4cfb-a8f4-6e148912a54c` |
| 43 | `GET /v1/accounts/me` | 200 | 4 | `qa-6409778d-32e8-48af-9d0c-f99f7c2a5945` |
| 44 | `GET /v1/accounts/me` | 200 | 3 | `qa-9990ad8f-aa73-4b66-8d08-ee7fa8d10704` |
| 45 | `GET /v1/accounts/me` | 200 | 3 | `qa-b7647a1a-fe31-4a2c-a9e2-3ff28f28ce67` |
| 46 | `GET /v1/accounts/me` | 200 | 3 | `qa-d0bb457d-1886-433e-8c45-47c9f01490ce` |
| 47 | `GET /v1/accounts/me` | 200 | 5 | `qa-d940dcca-285d-483f-9f0b-4071638da326` |
| 48 | `GET /v1/accounts/me` | 200 | 3 | `qa-9f6c473b-4afa-43a6-93b9-d9e759362eb2` |
| 49 | `GET /v1/accounts/me` | 200 | 5 | `qa-0ce88db7-d85a-49ef-8f68-c5724e6e7f65` |
| 50 | `GET /v1/accounts/me` | 200 | 3 | `qa-a1891989-1134-49de-bf69-81624979c7e8` |
| 51 | `GET /v1/accounts/me` | 200 | 3 | `qa-b5f37c19-c1fd-4475-b485-8181a7b2e9e0` |
| 52 | `GET /v1/accounts/me` | 200 | 5 | `qa-fd460ab8-3686-4820-9f6c-8e00b6bb4c95` |
| 53 | `GET /v1/accounts/me` | 200 | 7 | `qa-e9af76be-8b1e-4f66-a3ae-0a5c304555ec` |
| 54 | `GET /v1/accounts/me` | 200 | 5 | `qa-06fdf941-7e0c-4bdb-b4c6-edc9be921e6d` |
| 55 | `GET /v1/accounts/me` | 200 | 5 | `qa-885a0318-e327-45d0-81c3-72cf0e356b24` |
| 56 | `GET /v1/accounts/me` | 200 | 12 | `qa-f792f939-c544-4223-b54f-9ab85f399772` |
| 57 | `GET /v1/accounts/me` | 200 | 6 | `qa-f144a0a5-704e-4578-8262-574d7758f4fa` |
| 58 | `GET /v1/accounts/me` | 200 | 4 | `qa-8888e115-f153-4ee1-9548-a21c80c03f98` |
| 59 | `GET /v1/accounts/me` | 200 | 6 | `qa-cfb5600d-4a6c-4b3a-b45e-9b9a9b694d54` |
| 60 | `GET /v1/accounts/me` | 200 | 4 | `qa-2a905088-5df4-4c27-9bcc-1c2cd2e5d23d` |
| 61 | `GET /v1/accounts/me` | 200 | 11 | `qa-7e8082ca-db0e-4c6f-b10a-bbb6fd1dd0af` |
| 62 | `GET /v1/accounts/me` | 200 | 6 | `qa-aa8625d1-6f64-4ca3-bb92-f34d8cdb5fd8` |
| 63 | `GET /v1/accounts/me` | 429 | 5 | `qa-f2e7ff05-4f3d-41a6-bb93-81e1b5ab2018` |
| 64 | `GET /v1/accounts/me` | 429 | 4 | `qa-3e7ca648-9c20-4ed0-ac54-d03250e7525c` |
| 65 | `GET /v1/accounts/me` | 429 | 5 | `qa-e7934740-addf-4a6f-a6eb-5425269dc3af` |
| 66 | `GET /v1/accounts/me` | 429 | 4 | `qa-ad3ee1fe-c829-4c02-8b34-e8e34576b4d0` |
| 67 | `GET /v1/accounts/me` | 429 | 5 | `qa-269dd217-c7ac-4939-8588-cc53015bfe64` |
| 68 | `GET /v1/accounts/me` | 429 | 4 | `qa-ee402585-e865-43e2-ae1d-bae68d05a53a` |
| 69 | `GET /v1/accounts/me` | 429 | 4 | `qa-87b399eb-0a93-4da6-aabb-98c77496c7e4` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-ff98f4a4-8c39-4d9a-bd02-7792f4af49fc` |
| 71 | `GET /v1/accounts/me` | 429 | 5 | `qa-b4712a18-6461-4fac-86b9-bade801d20b8` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-b39ec40c-cbf1-45ab-ad2b-fba6fb1d8a62` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-90f5aa07-0123-477c-8bb5-02b45fe454d3` |
| 74 | `GET /v1/accounts/me` | 429 | 5 | `qa-2f384d79-7dfa-4f5b-afa1-c929a89fa170` |
| 75 | `GET /v1/accounts/me` | 429 | 4 | `qa-3c1e10ae-f5af-4e76-81da-30cbacc26920` |
| 76 | `GET /v1/accounts/me` | 429 | 4 | `qa-1d9798c7-ddc1-4e6b-b843-f525ec640ac6` |
| 77 | `GET /v1/accounts/me` | 429 | 4 | `qa-84eec4c3-2a19-42f1-b3ed-7f3b6eacde13` |
| 78 | `GET /v1/accounts/me` | 429 | 5 | `qa-8003a48b-ac04-4e08-b4a1-01d2512d4981` |
| 79 | `GET /v1/accounts/me` | 429 | 5 | `qa-4e4db949-3eba-4f91-9b02-0266e50c405d` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-92be9c19-99d2-42ca-9bd4-1822d5b0cd28` |
| 81 | `GET /v1/accounts/me` | 429 | 4 | `qa-62341145-322d-4a93-9105-b612acae58ea` |
| 82 | `GET /v1/accounts/me` | 200 | 4 | `qa-6956719b-d0a3-40bd-b891-dce68a43c9b1` |
| 83 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-c62fcab3-9bfa-4bd0-b7b0-e19fb21bfb21` |
| 84 | `POST /v1/auth/token` | 401 | 5 | `qa-cab8c800-cd21-48fd-be71-c2bc2e88b854` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-35e41667-d881-4ad0-a480-2e8468cc7eab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35e41667-d881-4ad0-a480-2e8468cc7eab
Content-Type: application/json

--- request body ---
{"handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","password":"****","region":"eu"}

--- response: 201 in 360 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-35e41667-d881-4ad0-a480-2e8468cc7eab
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
Location: /v1/accounts/qa-d19f2fd8688b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-92c60b63-6d97-4d9c-b67d-cae998e9e8d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92c60b63-6d97-4d9c-b67d-cae998e9e8d3
Content-Type: application/json

--- request body ---
{"handle":"qa-d19f2fd8688b","password":"****"}

--- response: 200 in 49 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-92c60b63-6d97-4d9c-b67d-cae998e9e8d3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-bbdd1ae9-bd0d-4efe-881c-885de219b5cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbdd1ae9-bd0d-4efe-881c-885de219b5cc
Content-Type: application/json

--- response: 200 in 53 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbdd1ae9-bd0d-4efe-881c-885de219b5cc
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-8e1b27c4-4850-40d7-91b0-76819227fb52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e1b27c4-4850-40d7-91b0-76819227fb52
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e1b27c4-4850-40d7-91b0-76819227fb52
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-f21777c4-f8b2-4711-b95e-6655f28f0274

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f21777c4-f8b2-4711-b95e-6655f28f0274
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-f21777c4-f8b2-4711-b95e-6655f28f0274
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-1de65fcf-fc7f-4105-a44b-5639d3b64cdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1de65fcf-fc7f-4105-a44b-5639d3b64cdf
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-1de65fcf-fc7f-4105-a44b-5639d3b64cdf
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-a397c90b-39fd-4a47-9d8a-6dc03c641d4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a397c90b-39fd-4a47-9d8a-6dc03c641d4e
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-a397c90b-39fd-4a47-9d8a-6dc03c641d4e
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-d3d56b5d-9322-4945-b4ae-fa2e0e825730

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3d56b5d-9322-4945-b4ae-fa2e0e825730
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3d56b5d-9322-4945-b4ae-fa2e0e825730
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-b5db0b7d-7aae-438f-9acd-980dc9170b13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5db0b7d-7aae-438f-9acd-980dc9170b13
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5db0b7d-7aae-438f-9acd-980dc9170b13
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-1882d00b-b901-4855-9631-459d1a5c0e57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1882d00b-b901-4855-9631-459d1a5c0e57
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-1882d00b-b901-4855-9631-459d1a5c0e57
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-6d64605b-aa0c-43a4-a82a-8a5e0ed98b98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d64605b-aa0c-43a4-a82a-8a5e0ed98b98
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d64605b-aa0c-43a4-a82a-8a5e0ed98b98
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f203a3d-7c40-43cd-aa29-282c89da32a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f203a3d-7c40-43cd-aa29-282c89da32a6
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f203a3d-7c40-43cd-aa29-282c89da32a6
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-84c77a70-8857-46ee-8721-6b89f6f6f4bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84c77a70-8857-46ee-8721-6b89f6f6f4bd
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-84c77a70-8857-46ee-8721-6b89f6f6f4bd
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-faeaae35-fd8e-4928-9d7c-86b534c7b5df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-faeaae35-fd8e-4928-9d7c-86b534c7b5df
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-faeaae35-fd8e-4928-9d7c-86b534c7b5df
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-f27b7329-1c5b-456a-a93e-def65ce5222f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f27b7329-1c5b-456a-a93e-def65ce5222f
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-f27b7329-1c5b-456a-a93e-def65ce5222f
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-8bd1484e-46f0-4490-9c40-3f5f7c28783f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bd1484e-46f0-4490-9c40-3f5f7c28783f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bd1484e-46f0-4490-9c40-3f5f7c28783f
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-18bc7875-914f-4816-b17e-34e670041f1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18bc7875-914f-4816-b17e-34e670041f1e
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-18bc7875-914f-4816-b17e-34e670041f1e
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-283f759d-64a8-4ffc-8aee-efcac7e39c17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-283f759d-64a8-4ffc-8aee-efcac7e39c17
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-283f759d-64a8-4ffc-8aee-efcac7e39c17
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-a5098a75-3e6c-4e10-a37c-c8b348b0d94e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5098a75-3e6c-4e10-a37c-c8b348b0d94e
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5098a75-3e6c-4e10-a37c-c8b348b0d94e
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-fcb04739-b22c-4e79-b938-7646e725dfd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcb04739-b22c-4e79-b938-7646e725dfd6
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcb04739-b22c-4e79-b938-7646e725dfd6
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-79ca9265-a3d4-408e-8550-68777cf602d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79ca9265-a3d4-408e-8550-68777cf602d3
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-79ca9265-a3d4-408e-8550-68777cf602d3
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-d76bd3a4-0a4e-4fd8-bd91-a2041797eeae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d76bd3a4-0a4e-4fd8-bd91-a2041797eeae
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-d76bd3a4-0a4e-4fd8-bd91-a2041797eeae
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-82dfaf07-6cbe-4d39-93a0-c42e441d28bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82dfaf07-6cbe-4d39-93a0-c42e441d28bc
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-82dfaf07-6cbe-4d39-93a0-c42e441d28bc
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-11f84530-0ca3-4632-9391-efe0c2e4c242

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11f84530-0ca3-4632-9391-efe0c2e4c242
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-11f84530-0ca3-4632-9391-efe0c2e4c242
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-987a37d5-2dc6-486f-989a-69f053ddcb06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-987a37d5-2dc6-486f-989a-69f053ddcb06
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-987a37d5-2dc6-486f-989a-69f053ddcb06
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-bca8b778-1746-4275-894c-8a3bf082f1aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bca8b778-1746-4275-894c-8a3bf082f1aa
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-bca8b778-1746-4275-894c-8a3bf082f1aa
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-2e3e2d59-3abf-4863-a03f-b72a9089d7ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e3e2d59-3abf-4863-a03f-b72a9089d7ed
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e3e2d59-3abf-4863-a03f-b72a9089d7ed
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-b3ec711f-84bc-4c95-9978-affe9dbca05e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3ec711f-84bc-4c95-9978-affe9dbca05e
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3ec711f-84bc-4c95-9978-affe9dbca05e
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-99419e39-a25a-4c89-bbe7-9330b7c911d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99419e39-a25a-4c89-bbe7-9330b7c911d7
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-99419e39-a25a-4c89-bbe7-9330b7c911d7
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-fbd0d052-64b8-4f6e-ac6f-9447ebca22e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbd0d052-64b8-4f6e-ac6f-9447ebca22e9
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbd0d052-64b8-4f6e-ac6f-9447ebca22e9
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-5c237e52-7b49-41a8-bdd0-be7e506e83a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c237e52-7b49-41a8-bdd0-be7e506e83a9
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c237e52-7b49-41a8-bdd0-be7e506e83a9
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-96e08f97-5460-4e9c-bcce-6f5a0f3cceaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96e08f97-5460-4e9c-bcce-6f5a0f3cceaf
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-96e08f97-5460-4e9c-bcce-6f5a0f3cceaf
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-a2d4cc1c-aeff-415d-8ba1-14e5f86ad6d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2d4cc1c-aeff-415d-8ba1-14e5f86ad6d5
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2d4cc1c-aeff-415d-8ba1-14e5f86ad6d5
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-27634471-9c6c-4afe-a9fd-d661b6c4abc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27634471-9c6c-4afe-a9fd-d661b6c4abc7
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-27634471-9c6c-4afe-a9fd-d661b6c4abc7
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-a46cb40b-527b-4285-a47f-f84a3313b5e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a46cb40b-527b-4285-a47f-f84a3313b5e5
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-a46cb40b-527b-4285-a47f-f84a3313b5e5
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-e1adeb7a-f323-4ddb-981c-83b0c37a9cec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1adeb7a-f323-4ddb-981c-83b0c37a9cec
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1adeb7a-f323-4ddb-981c-83b0c37a9cec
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-633cbee2-6f13-4e33-89dd-6530ab84879f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-633cbee2-6f13-4e33-89dd-6530ab84879f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-633cbee2-6f13-4e33-89dd-6530ab84879f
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-e97964fa-714f-41cc-aa38-432f946742c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e97964fa-714f-41cc-aa38-432f946742c2
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-e97964fa-714f-41cc-aa38-432f946742c2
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-a4bb854e-a853-4852-b24e-4af30c953fe6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4bb854e-a853-4852-b24e-4af30c953fe6
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4bb854e-a853-4852-b24e-4af30c953fe6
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-48e9aed9-3f44-4311-ba49-5367bed7312e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48e9aed9-3f44-4311-ba49-5367bed7312e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-48e9aed9-3f44-4311-ba49-5367bed7312e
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d1bbfe8-8d37-4eda-b4fb-775ffcd82112

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d1bbfe8-8d37-4eda-b4fb-775ffcd82112
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d1bbfe8-8d37-4eda-b4fb-775ffcd82112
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-accb430f-ac31-4cfb-a8f4-6e148912a54c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-accb430f-ac31-4cfb-a8f4-6e148912a54c
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-accb430f-ac31-4cfb-a8f4-6e148912a54c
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-6409778d-32e8-48af-9d0c-f99f7c2a5945

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6409778d-32e8-48af-9d0c-f99f7c2a5945
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-6409778d-32e8-48af-9d0c-f99f7c2a5945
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-9990ad8f-aa73-4b66-8d08-ee7fa8d10704

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9990ad8f-aa73-4b66-8d08-ee7fa8d10704
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-9990ad8f-aa73-4b66-8d08-ee7fa8d10704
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-b7647a1a-fe31-4a2c-a9e2-3ff28f28ce67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7647a1a-fe31-4a2c-a9e2-3ff28f28ce67
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7647a1a-fe31-4a2c-a9e2-3ff28f28ce67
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-d0bb457d-1886-433e-8c45-47c9f01490ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0bb457d-1886-433e-8c45-47c9f01490ce
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0bb457d-1886-433e-8c45-47c9f01490ce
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-d940dcca-285d-483f-9f0b-4071638da326

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d940dcca-285d-483f-9f0b-4071638da326
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-d940dcca-285d-483f-9f0b-4071638da326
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-9f6c473b-4afa-43a6-93b9-d9e759362eb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f6c473b-4afa-43a6-93b9-d9e759362eb2
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f6c473b-4afa-43a6-93b9-d9e759362eb2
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-0ce88db7-d85a-49ef-8f68-c5724e6e7f65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ce88db7-d85a-49ef-8f68-c5724e6e7f65
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ce88db7-d85a-49ef-8f68-c5724e6e7f65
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-a1891989-1134-49de-bf69-81624979c7e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1891989-1134-49de-bf69-81624979c7e8
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1891989-1134-49de-bf69-81624979c7e8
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-b5f37c19-c1fd-4475-b485-8181a7b2e9e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5f37c19-c1fd-4475-b485-8181a7b2e9e0
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5f37c19-c1fd-4475-b485-8181a7b2e9e0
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-fd460ab8-3686-4820-9f6c-8e00b6bb4c95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd460ab8-3686-4820-9f6c-8e00b6bb4c95
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd460ab8-3686-4820-9f6c-8e00b6bb4c95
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-e9af76be-8b1e-4f66-a3ae-0a5c304555ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9af76be-8b1e-4f66-a3ae-0a5c304555ec
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9af76be-8b1e-4f66-a3ae-0a5c304555ec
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-06fdf941-7e0c-4bdb-b4c6-edc9be921e6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06fdf941-7e0c-4bdb-b4c6-edc9be921e6d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-06fdf941-7e0c-4bdb-b4c6-edc9be921e6d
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-885a0318-e327-45d0-81c3-72cf0e356b24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-885a0318-e327-45d0-81c3-72cf0e356b24
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-885a0318-e327-45d0-81c3-72cf0e356b24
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-f792f939-c544-4223-b54f-9ab85f399772

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f792f939-c544-4223-b54f-9ab85f399772
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-f792f939-c544-4223-b54f-9ab85f399772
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-f144a0a5-704e-4578-8262-574d7758f4fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f144a0a5-704e-4578-8262-574d7758f4fa
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-f144a0a5-704e-4578-8262-574d7758f4fa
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-8888e115-f153-4ee1-9548-a21c80c03f98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8888e115-f153-4ee1-9548-a21c80c03f98
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-8888e115-f153-4ee1-9548-a21c80c03f98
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-cfb5600d-4a6c-4b3a-b45e-9b9a9b694d54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfb5600d-4a6c-4b3a-b45e-9b9a9b694d54
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfb5600d-4a6c-4b3a-b45e-9b9a9b694d54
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-2a905088-5df4-4c27-9bcc-1c2cd2e5d23d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a905088-5df4-4c27-9bcc-1c2cd2e5d23d
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a905088-5df4-4c27-9bcc-1c2cd2e5d23d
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-7e8082ca-db0e-4c6f-b10a-bbb6fd1dd0af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e8082ca-db0e-4c6f-b10a-bbb6fd1dd0af
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e8082ca-db0e-4c6f-b10a-bbb6fd1dd0af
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa8625d1-6f64-4ca3-bb92-f34d8cdb5fd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa8625d1-6f64-4ca3-bb92-f34d8cdb5fd8
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa8625d1-6f64-4ca3-bb92-f34d8cdb5fd8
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-f2e7ff05-4f3d-41a6-bb93-81e1b5ab2018

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2e7ff05-4f3d-41a6-bb93-81e1b5ab2018
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f2e7ff05-4f3d-41a6-bb93-81e1b5ab2018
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 10 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f2e7ff05-4f3d-41a6-bb93-81e1b5ab2018"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-3e7ca648-9c20-4ed0-ac54-d03250e7525c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e7ca648-9c20-4ed0-ac54-d03250e7525c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3e7ca648-9c20-4ed0-ac54-d03250e7525c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3e7ca648-9c20-4ed0-ac54-d03250e7525c"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-e7934740-addf-4a6f-a6eb-5425269dc3af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7934740-addf-4a6f-a6eb-5425269dc3af
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7934740-addf-4a6f-a6eb-5425269dc3af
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e7934740-addf-4a6f-a6eb-5425269dc3af"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-ad3ee1fe-c829-4c02-8b34-e8e34576b4d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad3ee1fe-c829-4c02-8b34-e8e34576b4d0
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad3ee1fe-c829-4c02-8b34-e8e34576b4d0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ad3ee1fe-c829-4c02-8b34-e8e34576b4d0"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-269dd217-c7ac-4939-8588-cc53015bfe64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-269dd217-c7ac-4939-8588-cc53015bfe64
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-269dd217-c7ac-4939-8588-cc53015bfe64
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-269dd217-c7ac-4939-8588-cc53015bfe64"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-ee402585-e865-43e2-ae1d-bae68d05a53a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee402585-e865-43e2-ae1d-bae68d05a53a
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ee402585-e865-43e2-ae1d-bae68d05a53a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ee402585-e865-43e2-ae1d-bae68d05a53a"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-87b399eb-0a93-4da6-aabb-98c77496c7e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87b399eb-0a93-4da6-aabb-98c77496c7e4
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87b399eb-0a93-4da6-aabb-98c77496c7e4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-87b399eb-0a93-4da6-aabb-98c77496c7e4"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-ff98f4a4-8c39-4d9a-bd02-7792f4af49fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff98f4a4-8c39-4d9a-bd02-7792f4af49fc
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff98f4a4-8c39-4d9a-bd02-7792f4af49fc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ff98f4a4-8c39-4d9a-bd02-7792f4af49fc"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-b4712a18-6461-4fac-86b9-bade801d20b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4712a18-6461-4fac-86b9-bade801d20b8
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4712a18-6461-4fac-86b9-bade801d20b8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b4712a18-6461-4fac-86b9-bade801d20b8"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-b39ec40c-cbf1-45ab-ad2b-fba6fb1d8a62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b39ec40c-cbf1-45ab-ad2b-fba6fb1d8a62
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b39ec40c-cbf1-45ab-ad2b-fba6fb1d8a62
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b39ec40c-cbf1-45ab-ad2b-fba6fb1d8a62"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-90f5aa07-0123-477c-8bb5-02b45fe454d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90f5aa07-0123-477c-8bb5-02b45fe454d3
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90f5aa07-0123-477c-8bb5-02b45fe454d3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-90f5aa07-0123-477c-8bb5-02b45fe454d3"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-2f384d79-7dfa-4f5b-afa1-c929a89fa170

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f384d79-7dfa-4f5b-afa1-c929a89fa170
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2f384d79-7dfa-4f5b-afa1-c929a89fa170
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2f384d79-7dfa-4f5b-afa1-c929a89fa170"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-3c1e10ae-f5af-4e76-81da-30cbacc26920

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c1e10ae-f5af-4e76-81da-30cbacc26920
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c1e10ae-f5af-4e76-81da-30cbacc26920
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3c1e10ae-f5af-4e76-81da-30cbacc26920"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d9798c7-ddc1-4e6b-b843-f525ec640ac6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d9798c7-ddc1-4e6b-b843-f525ec640ac6
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d9798c7-ddc1-4e6b-b843-f525ec640ac6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1d9798c7-ddc1-4e6b-b843-f525ec640ac6"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-84eec4c3-2a19-42f1-b3ed-7f3b6eacde13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84eec4c3-2a19-42f1-b3ed-7f3b6eacde13
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-84eec4c3-2a19-42f1-b3ed-7f3b6eacde13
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-84eec4c3-2a19-42f1-b3ed-7f3b6eacde13"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-8003a48b-ac04-4e08-b4a1-01d2512d4981

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8003a48b-ac04-4e08-b4a1-01d2512d4981
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8003a48b-ac04-4e08-b4a1-01d2512d4981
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8003a48b-ac04-4e08-b4a1-01d2512d4981"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-4e4db949-3eba-4f91-9b02-0266e50c405d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e4db949-3eba-4f91-9b02-0266e50c405d
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e4db949-3eba-4f91-9b02-0266e50c405d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4e4db949-3eba-4f91-9b02-0266e50c405d"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-92be9c19-99d2-42ca-9bd4-1822d5b0cd28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92be9c19-99d2-42ca-9bd4-1822d5b0cd28
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-92be9c19-99d2-42ca-9bd4-1822d5b0cd28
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-92be9c19-99d2-42ca-9bd4-1822d5b0cd28"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-62341145-322d-4a93-9105-b612acae58ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62341145-322d-4a93-9105-b612acae58ea
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-62341145-322d-4a93-9105-b612acae58ea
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-62341145-322d-4a93-9105-b612acae58ea"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-6956719b-d0a3-40bd-b891-dce68a43c9b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6956719b-d0a3-40bd-b891-dce68a43c9b1
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-6956719b-d0a3-40bd-b891-dce68a43c9b1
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

{"id":"acc_d6b97bef-ef43-4e98-99da-b0e934d319d0","handle":"qa-d19f2fd8688b","displayName":"QA d19f2fd8688b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.327738308Z"}
```

## 83. DELETE /v1/accounts/me

```text
#83 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c62fcab3-9bfa-4bd0-b7b0-e19fb21bfb21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c62fcab3-9bfa-4bd0-b7b0-e19fb21bfb21
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Wed, 16 Dec 2026 13:34:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c62fcab3-9bfa-4bd0-b7b0-e19fb21bfb21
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

## 84. POST /v1/auth/token

```text
#84 POST http://localhost:7070/v1/auth/token
correlation: qa-cab8c800-cd21-48fd-be71-c2bc2e88b854

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cab8c800-cd21-48fd-be71-c2bc2e88b854
Content-Type: application/json

--- request body ---
{"handle":"qa-d19f2fd8688b","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cab8c800-cd21-48fd-be71-c2bc2e88b854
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cab8c800-cd21-48fd-be71-c2bc2e88b854"}
```
