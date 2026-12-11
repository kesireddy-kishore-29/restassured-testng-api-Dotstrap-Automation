# Transcript: An update without a valid token is refused and changes nothing [Optional.empty]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[0]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 658 | `qa-685114e9-6492-449e-8fde-b6c03c17e14c` |
| 2 | `PUT /booking/{id}` | 403 | 184 | `qa-3c479859-ebdc-41af-bbb7-acc0a4d1de58` |
| 3 | `GET /booking/{id}` | 200 | 188 | `qa-f328694c-5963-403f-a1d7-3a2523f86869` |
| 4 | `POST /auth` | 200 | 182 | `qa-530eb013-843e-41fb-8c05-0da16c604fbc` |
| 5 | `DELETE /booking/{id}` | 201 | 210 | `qa-425555bf-15f4-455d-bf38-44e414f30508` |
| 6 | `GET /booking/{id}` | 404 | 186 | `qa-f05e490a-bb3c-424c-98a8-b5d266529d95` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-685114e9-6492-449e-8fde-b6c03c17e14c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-685114e9-6492-449e-8fde-b6c03c17e14c
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-8f285d28","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}

--- response: 200 in 658 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:15 GMT
Etag: W/"cf-A3NGVbJoRUYpTFY9AAYVi2mSPxg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ZN4HfR4CJ5gI0JLXBMmEBV8GmD0okH3Tx%2FLHFLqzFCg%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736315"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ZN4HfR4CJ5gI0JLXBMmEBV8GmD0okH3Tx%2FLHFLqzFCg%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736315"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2243,"booking":{"firstname":"Keep","lastname":"Guest-8f285d28","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2243
correlation: qa-3c479859-ebdc-41af-bbb7-acc0a4d1de58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c479859-ebdc-41af-bbb7-acc0a4d1de58
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-4ced8f49","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}

--- response: 403 in 184 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:16 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=a3OMsYUP698rbp38DDPz2%2F0SYNBrMfVsWpbSC3hFckg%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736316"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=a3OMsYUP698rbp38DDPz2%2F0SYNBrMfVsWpbSC3hFckg%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736316"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2243
correlation: qa-f328694c-5963-403f-a1d7-3a2523f86869

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f328694c-5963-403f-a1d7-3a2523f86869
Content-Type: application/json

--- response: 200 in 188 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:16 GMT
Etag: W/"b2-ZD+CPZkhBdBxGLLzGlqczimHhgA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=a3OMsYUP698rbp38DDPz2%2F0SYNBrMfVsWpbSC3hFckg%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736316"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=a3OMsYUP698rbp38DDPz2%2F0SYNBrMfVsWpbSC3hFckg%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736316"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-8f285d28","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-530eb013-843e-41fb-8c05-0da16c604fbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-530eb013-843e-41fb-8c05-0da16c604fbc
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 182 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:17 GMT
Etag: W/"1b-9nbFfw5B0k4hcewDskL3XZfzOVU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736317"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736317"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/2243
correlation: qa-425555bf-15f4-455d-bf38-44e414f30508

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-425555bf-15f4-455d-bf38-44e414f30508
Content-Type: application/json

--- response: 201 in 210 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:17 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736317"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736317"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/2243
correlation: qa-f05e490a-bb3c-424c-98a8-b5d266529d95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f05e490a-bb3c-424c-98a8-b5d266529d95
Content-Type: application/json

--- response: 404 in 186 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:17 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736317"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736317"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
