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
| 1 | `POST /booking` | 200 | 436 | `qa-e2585d24-ce83-4076-9bcc-e65efd268826` |
| 2 | `PUT /booking/{id}` | 403 | 27 | `qa-b8bdee33-8013-4556-b287-2e8fcbe71e22` |
| 3 | `GET /booking/{id}` | 200 | 35 | `qa-cc51a28d-d8c0-47c4-bafc-73251ddf4e17` |
| 4 | `POST /auth` | 200 | 26 | `qa-fdf294a8-99dd-4567-91a7-ea2e7d3745d2` |
| 5 | `DELETE /booking/{id}` | 201 | 22 | `qa-e4fe986b-4f47-4a7e-a09b-ccc7759f1e2f` |
| 6 | `GET /booking/{id}` | 404 | 23 | `qa-22e36eb1-9fb9-4605-8c79-aed1cddd1197` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-e2585d24-ce83-4076-9bcc-e65efd268826

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2585d24-ce83-4076-9bcc-e65efd268826
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-1d1d3353","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Breakfast"}

--- response: 200 in 436 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:41 GMT
Etag: W/"cf-0SO0c1qnzG+O67c8CPpHqnamdxA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=KyCQZ2pwLySaoFOYaaKXVVcAaFtHffFpxLbtP8QWZ4o%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881581"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=KyCQZ2pwLySaoFOYaaKXVVcAaFtHffFpxLbtP8QWZ4o%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881581"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4550,"booking":{"firstname":"Keep","lastname":"Guest-1d1d3353","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4550
correlation: qa-b8bdee33-8013-4556-b287-2e8fcbe71e22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8bdee33-8013-4556-b287-2e8fcbe71e22
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-ba493bd7","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Breakfast"}

--- response: 403 in 27 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:41 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=KyCQZ2pwLySaoFOYaaKXVVcAaFtHffFpxLbtP8QWZ4o%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881581"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=KyCQZ2pwLySaoFOYaaKXVVcAaFtHffFpxLbtP8QWZ4o%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881581"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4550
correlation: qa-cc51a28d-d8c0-47c4-bafc-73251ddf4e17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc51a28d-d8c0-47c4-bafc-73251ddf4e17
Content-Type: application/json

--- response: 200 in 35 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:41 GMT
Etag: W/"b2-FSWarfsKtP+igA/V59TxUAHdkyU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=KyCQZ2pwLySaoFOYaaKXVVcAaFtHffFpxLbtP8QWZ4o%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881581"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=KyCQZ2pwLySaoFOYaaKXVVcAaFtHffFpxLbtP8QWZ4o%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881581"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-1d1d3353","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-fdf294a8-99dd-4567-91a7-ea2e7d3745d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdf294a8-99dd-4567-91a7-ea2e7d3745d2
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 26 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:42 GMT
Etag: W/"1b-vOR8do0Ip1cy8B1bkxwZxkc7dJQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881582"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881582"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/4550
correlation: qa-e4fe986b-4f47-4a7e-a09b-ccc7759f1e2f

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-e4fe986b-4f47-4a7e-a09b-ccc7759f1e2f
Content-Type: application/json

--- response: 201 in 22 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:42 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881582"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881582"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/4550
correlation: qa-22e36eb1-9fb9-4605-8c79-aed1cddd1197

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22e36eb1-9fb9-4605-8c79-aed1cddd1197
Content-Type: application/json

--- response: 404 in 23 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:42 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881582"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881582"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
