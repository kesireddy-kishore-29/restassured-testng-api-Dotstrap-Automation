# Transcript: A created booking reads back exactly as sent

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#createdBookingReadsBackAsSent` |
| Features | FEAT-BOOK-01, FEAT-BOOK-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 255 | `qa-2f5e3cd2-b621-4abf-841d-f8eff3dca647` |
| 2 | `GET /booking/{id}` | 200 | 259 | `qa-f4e439cb-afcd-4c03-97be-4d235c0dfaf1` |
| 3 | `POST /auth` | 200 | 266 | `qa-565b9bb4-c334-404e-bea8-18c30e546220` |
| 4 | `DELETE /booking/{id}` | 201 | 266 | `qa-b938b57b-755a-4ac1-b193-e2b405605e70` |
| 5 | `GET /booking/{id}` | 404 | 260 | `qa-cba53e54-5a27-471c-8cdd-acb832ce1201` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-2f5e3cd2-b621-4abf-841d-f8eff3dca647

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f5e3cd2-b621-4abf-841d-f8eff3dca647
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-2b76fc6d","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Late check-in"}

--- response: 200 in 255 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:11 GMT
Etag: W/"d0-WU/cMw8lFkcTwz/NP4ROX2F9QGI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=AwlwdhUHXyT0bv42AMaRazCeDFTYSdpNeEH5Ry1ng1M%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623071"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=AwlwdhUHXyT0bv42AMaRazCeDFTYSdpNeEH5Ry1ng1M%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623071"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":58,"booking":{"firstname":"Ada","lastname":"Guest-2b76fc6d","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/58
correlation: qa-f4e439cb-afcd-4c03-97be-4d235c0dfaf1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4e439cb-afcd-4c03-97be-4d235c0dfaf1
Content-Type: application/json

--- response: 200 in 259 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:11 GMT
Etag: W/"b5-Kr8u37UaGLZcNEjtELiNL9smURs"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=AwlwdhUHXyT0bv42AMaRazCeDFTYSdpNeEH5Ry1ng1M%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623071"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=AwlwdhUHXyT0bv42AMaRazCeDFTYSdpNeEH5Ry1ng1M%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623071"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-2b76fc6d","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-565b9bb4-c334-404e-bea8-18c30e546220

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-565b9bb4-c334-404e-bea8-18c30e546220
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 266 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:12 GMT
Etag: W/"1b-3pY438+RTILYZI1wI9x2Oc/iG80"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623072"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623072"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/58
correlation: qa-b938b57b-755a-4ac1-b193-e2b405605e70

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-b938b57b-755a-4ac1-b193-e2b405605e70
Content-Type: application/json

--- response: 201 in 266 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:12 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623072"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623072"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/58
correlation: qa-cba53e54-5a27-471c-8cdd-acb832ce1201

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cba53e54-5a27-471c-8cdd-acb832ce1201
Content-Type: application/json

--- response: 404 in 260 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:12 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623072"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623072"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
