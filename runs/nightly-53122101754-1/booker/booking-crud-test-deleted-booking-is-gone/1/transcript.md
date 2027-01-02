# Transcript: A deleted booking is gone (404 on read)

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#deletedBookingIsGone` |
| Features | FEAT-BOOK-04 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 831 | `qa-9db75622-daf0-40bc-a53f-cf4142d88874` |
| 2 | `POST /auth` | 200 | 131 | `qa-fc19c957-ffc7-4db4-9852-f90b7216cf8f` |
| 3 | `DELETE /booking/{id}` | 201 | 128 | `qa-90d4c0e8-18d5-457c-b65d-cc609a69fd23` |
| 4 | `GET /booking/{id}` | 404 | 106 | `qa-c8bc3c2a-e2b3-4654-8d20-faffd36ab034` |
| 5 | `GET /booking/{id}` | 404 | 97 | `qa-f872f37f-d4d8-4b8f-a2ca-7d513fab59db` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-9db75622-daf0-40bc-a53f-cf4142d88874

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9db75622-daf0-40bc-a53f-cf4142d88874
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-48287ca3","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}

--- response: 200 in 831 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:04 GMT
Etag: W/"cd-sVz/TCACgPRokvY0kvAIgNbr19Y"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=wnSOGIyrCkWxMEbBMGxhTKKdkorazQgS4Rc%2B0TdggNc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797304"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=wnSOGIyrCkWxMEbBMGxhTKKdkorazQgS4Rc%2B0TdggNc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797304"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2129,"booking":{"firstname":"QA","lastname":"Guest-48287ca3","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}}
```

## 2. POST /auth

```text
#2 POST https://restful-booker.herokuapp.com/auth
correlation: qa-fc19c957-ffc7-4db4-9852-f90b7216cf8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc19c957-ffc7-4db4-9852-f90b7216cf8f
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 131 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:04 GMT
Etag: W/"1b-7qvi4yMYd6ZuBCea85xMLEdqPjs"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=wnSOGIyrCkWxMEbBMGxhTKKdkorazQgS4Rc%2B0TdggNc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797304"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=wnSOGIyrCkWxMEbBMGxhTKKdkorazQgS4Rc%2B0TdggNc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797304"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/2129
correlation: qa-90d4c0e8-18d5-457c-b65d-cc609a69fd23

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-90d4c0e8-18d5-457c-b65d-cc609a69fd23
Content-Type: application/json

--- response: 201 in 128 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:04 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=wnSOGIyrCkWxMEbBMGxhTKKdkorazQgS4Rc%2B0TdggNc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797304"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=wnSOGIyrCkWxMEbBMGxhTKKdkorazQgS4Rc%2B0TdggNc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797304"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/2129
correlation: qa-c8bc3c2a-e2b3-4654-8d20-faffd36ab034

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8bc3c2a-e2b3-4654-8d20-faffd36ab034
Content-Type: application/json

--- response: 404 in 106 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:05 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797305"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797305"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/2129
correlation: qa-f872f37f-d4d8-4b8f-a2ca-7d513fab59db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f872f37f-d4d8-4b8f-a2ca-7d513fab59db
Content-Type: application/json

--- response: 404 in 97 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:05 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797305"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797305"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
