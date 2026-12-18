# Transcript: An update without a valid token is refused and changes nothing [Optional[not-a-real-token]]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[1]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 39 | `qa-bbea6429-3bb9-4afd-a4f4-7dda9881cded` |
| 2 | `PUT /booking/{id}` | 403 | 41 | `qa-ecf3d1b1-f820-4f0f-95cb-115fb1c31547` |
| 3 | `GET /booking/{id}` | 200 | 37 | `qa-0dd9a8e5-4eac-433c-aff6-89ed6391a3f7` |
| 4 | `DELETE /booking/{id}` | 201 | 36 | `qa-b4e1e018-e482-4014-95a6-890f553ba779` |
| 5 | `GET /booking/{id}` | 404 | 39 | `qa-7273b94d-a31e-4ea7-9ce0-29d070ea1407` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-bbea6429-3bb9-4afd-a4f4-7dda9881cded

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbea6429-3bb9-4afd-a4f4-7dda9881cded
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-5d550512","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Breakfast"}

--- response: 200 in 39 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:43 GMT
Etag: W/"cf-WTxbIg0tFGosFAMzXJKGj0xgFTo"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428083"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428083"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2016,"booking":{"firstname":"Keep","lastname":"Guest-5d550512","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2016
correlation: qa-ecf3d1b1-f820-4f0f-95cb-115fb1c31547

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-ecf3d1b1-f820-4f0f-95cb-115fb1c31547
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-9b595941","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Breakfast"}

--- response: 403 in 41 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:43 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428083"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428083"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2016
correlation: qa-0dd9a8e5-4eac-433c-aff6-89ed6391a3f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dd9a8e5-4eac-433c-aff6-89ed6391a3f7
Content-Type: application/json

--- response: 200 in 37 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:43 GMT
Etag: W/"b2-W1mKl8xsqvFJa/QgA6fc2osen0g"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428083"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428083"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-5d550512","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/2016
correlation: qa-b4e1e018-e482-4014-95a6-890f553ba779

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-b4e1e018-e482-4014-95a6-890f553ba779
Content-Type: application/json

--- response: 201 in 36 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:43 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428083"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428083"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/2016
correlation: qa-7273b94d-a31e-4ea7-9ce0-29d070ea1407

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7273b94d-a31e-4ea7-9ce0-29d070ea1407
Content-Type: application/json

--- response: 404 in 39 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:44 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=nuBAATNgWtX%2BWaczX2BCdscGVY%2BoKDsxRWVQO9mDC5E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428084"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=nuBAATNgWtX%2BWaczX2BCdscGVY%2BoKDsxRWVQO9mDC5E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428084"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
