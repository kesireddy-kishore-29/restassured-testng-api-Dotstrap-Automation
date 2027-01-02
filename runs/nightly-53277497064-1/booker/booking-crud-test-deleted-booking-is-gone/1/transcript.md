# Transcript: A deleted booking is gone (404 on read)

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#deletedBookingIsGone` |
| Features | FEAT-BOOK-04 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 18 | `qa-b3e10863-547c-4ad2-af83-34253a0c1c04` |
| 2 | `DELETE /booking/{id}` | 201 | 18 | `qa-2ad7eca5-3d34-4133-9554-6c270c180cfc` |
| 3 | `GET /booking/{id}` | 404 | 19 | `qa-154ba96a-d654-42cf-bc90-4571490f998a` |
| 4 | `GET /booking/{id}` | 404 | 19 | `qa-287f59a2-d389-4fd7-a45d-897b749fa869` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-b3e10863-547c-4ad2-af83-34253a0c1c04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3e10863-547c-4ad2-af83-34253a0c1c04
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-3815ee71","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Breakfast"}

--- response: 200 in 18 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:42 GMT
Etag: W/"cd-gIllA5QG47cTgbNg9XwD37hjcm8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881582"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881582"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4559,"booking":{"firstname":"QA","lastname":"Guest-3815ee71","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/4559
correlation: qa-2ad7eca5-3d34-4133-9554-6c270c180cfc

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-2ad7eca5-3d34-4133-9554-6c270c180cfc
Content-Type: application/json

--- response: 201 in 18 ms ---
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

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4559
correlation: qa-154ba96a-d654-42cf-bc90-4571490f998a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-154ba96a-d654-42cf-bc90-4571490f998a
Content-Type: application/json

--- response: 404 in 19 ms ---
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

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4559
correlation: qa-287f59a2-d389-4fd7-a45d-897b749fa869

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-287f59a2-d389-4fd7-a45d-897b749fa869
Content-Type: application/json

--- response: 404 in 19 ms ---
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
