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
| 1 | `POST /booking` | 200 | 673 | `qa-5c3d37e0-2d37-4207-a00b-bef32d680785` |
| 2 | `PUT /booking/{id}` | 403 | 48 | `qa-804b0e70-395c-430e-a144-68ecfaabab71` |
| 3 | `GET /booking/{id}` | 200 | 59 | `qa-6b92571d-27b6-4689-90d8-31de81a09b74` |
| 4 | `POST /auth` | 200 | 42 | `qa-1c820a2d-a566-4837-bf95-09db61cf4d14` |
| 5 | `DELETE /booking/{id}` | 201 | 41 | `qa-9e076b46-1ec6-4685-8cf0-11e498ba1eff` |
| 6 | `GET /booking/{id}` | 404 | 57 | `qa-5456b2c4-0be1-4569-b61d-cc0962e647bb` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-5c3d37e0-2d37-4207-a00b-bef32d680785

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c3d37e0-2d37-4207-a00b-bef32d680785
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-291ca823","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Breakfast"}

--- response: 200 in 673 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:42 GMT
Etag: W/"cf-s6izGL5oZdLgVXv182RVE4n1RiU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=85ViJ4t3ez6qEUW53dW7MczVEuzK3MvWa3pzEgHXuQs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428082"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=85ViJ4t3ez6qEUW53dW7MczVEuzK3MvWa3pzEgHXuQs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428082"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2001,"booking":{"firstname":"Keep","lastname":"Guest-291ca823","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2001
correlation: qa-804b0e70-395c-430e-a144-68ecfaabab71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-804b0e70-395c-430e-a144-68ecfaabab71
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-d1c68584","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Breakfast"}

--- response: 403 in 48 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:42 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=85ViJ4t3ez6qEUW53dW7MczVEuzK3MvWa3pzEgHXuQs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428082"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=85ViJ4t3ez6qEUW53dW7MczVEuzK3MvWa3pzEgHXuQs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428082"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2001
correlation: qa-6b92571d-27b6-4689-90d8-31de81a09b74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b92571d-27b6-4689-90d8-31de81a09b74
Content-Type: application/json

--- response: 200 in 59 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:42 GMT
Etag: W/"b2-1QgMu/IZ2OO4gFiJG7GSpz8Vgxo"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=85ViJ4t3ez6qEUW53dW7MczVEuzK3MvWa3pzEgHXuQs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428082"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=85ViJ4t3ez6qEUW53dW7MczVEuzK3MvWa3pzEgHXuQs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428082"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-291ca823","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-1c820a2d-a566-4837-bf95-09db61cf4d14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c820a2d-a566-4837-bf95-09db61cf4d14
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 42 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:43 GMT
Etag: W/"1b-cjfa0c4h+Me1ROUR5drIoSHQzBM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428083"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428083"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/2001
correlation: qa-9e076b46-1ec6-4685-8cf0-11e498ba1eff

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-9e076b46-1ec6-4685-8cf0-11e498ba1eff
Content-Type: application/json

--- response: 201 in 41 ms ---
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

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/2001
correlation: qa-5456b2c4-0be1-4569-b61d-cc0962e647bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5456b2c4-0be1-4569-b61d-cc0962e647bb
Content-Type: application/json

--- response: 404 in 57 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:43 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428083"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428083"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
