# Transcript: A full update with a token replaces the booking

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#fullUpdateWithATokenReplacesTheBooking` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 18 | `qa-8c9e0d6d-4cfb-498e-8f77-ece526972bbe` |
| 2 | `PUT /booking/{id}` | 200 | 19 | `qa-b303da41-ce8a-4fa9-aafa-d3a49ed8ce98` |
| 3 | `DELETE /booking/{id}` | 201 | 20 | `qa-1554994b-bcfe-43f4-b4ba-7ab6d7db685a` |
| 4 | `GET /booking/{id}` | 404 | 22 | `qa-08afd3c0-77cf-49ba-8756-a1ab5a72d5e5` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-8c9e0d6d-4cfb-498e-8f77-ece526972bbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c9e0d6d-4cfb-498e-8f77-ece526972bbe
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-6b4d5735","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Breakfast"}

--- response: 200 in 18 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:42 GMT
Etag: W/"cd-W/Ss5eJiS9qr50KdCmxkA+x4BZ0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881582"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881582"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4560,"booking":{"firstname":"QA","lastname":"Guest-6b4d5735","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4560
correlation: qa-b303da41-ce8a-4fa9-aafa-d3a49ed8ce98

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-b303da41-ce8a-4fa9-aafa-d3a49ed8ce98
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-581b0bef","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Breakfast"}

--- response: 200 in 19 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:42 GMT
Etag: W/"b3-rb/wE2NBQUt2c0D8YRoCawrdPVU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881582"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881582"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-581b0bef","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/4560
correlation: qa-1554994b-bcfe-43f4-b4ba-7ab6d7db685a

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1554994b-bcfe-43f4-b4ba-7ab6d7db685a
Content-Type: application/json

--- response: 201 in 20 ms ---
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

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4560
correlation: qa-08afd3c0-77cf-49ba-8756-a1ab5a72d5e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08afd3c0-77cf-49ba-8756-a1ab5a72d5e5
Content-Type: application/json

--- response: 404 in 22 ms ---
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
