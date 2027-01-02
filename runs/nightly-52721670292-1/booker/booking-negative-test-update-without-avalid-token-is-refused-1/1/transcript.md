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
| 1 | `POST /booking` | 200 | 256 | `qa-0ff37298-4333-4e14-b342-33be847add31` |
| 2 | `PUT /booking/{id}` | 403 | 268 | `qa-8fa29508-3315-4860-852d-98db241bc48c` |
| 3 | `GET /booking/{id}` | 200 | 237 | `qa-29438efc-2004-4fb6-9c30-b1b640c81cf3` |
| 4 | `DELETE /booking/{id}` | 201 | 217 | `qa-ed0b5e9e-10b6-47d6-922e-b7039ecebc5e` |
| 5 | `GET /booking/{id}` | 404 | 257 | `qa-5bf781de-9cf9-4e2c-8f1f-cd7f7c10150d` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-0ff37298-4333-4e14-b342-33be847add31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ff37298-4333-4e14-b342-33be847add31
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-9f801020","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}

--- response: 200 in 256 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:12 GMT
Etag: W/"cd-/HtUmDL++8nXrLgNL/veIaYbPGg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623072"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623072"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":61,"booking":{"firstname":"Keep","lastname":"Guest-9f801020","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/61
correlation: qa-8fa29508-3315-4860-852d-98db241bc48c

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-8fa29508-3315-4860-852d-98db241bc48c
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-fe634cb7","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}

--- response: 403 in 268 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:12 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623072"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623072"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/61
correlation: qa-29438efc-2004-4fb6-9c30-b1b640c81cf3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29438efc-2004-4fb6-9c30-b1b640c81cf3
Content-Type: application/json

--- response: 200 in 237 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:12 GMT
Etag: W/"b2-SuV9FVjxMC2PqjkDlbZD0BhJlsU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623072"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623072"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-9f801020","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/61
correlation: qa-ed0b5e9e-10b6-47d6-922e-b7039ecebc5e

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-ed0b5e9e-10b6-47d6-922e-b7039ecebc5e
Content-Type: application/json

--- response: 201 in 217 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:13 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623073"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623073"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/61
correlation: qa-5bf781de-9cf9-4e2c-8f1f-cd7f7c10150d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bf781de-9cf9-4e2c-8f1f-cd7f7c10150d
Content-Type: application/json

--- response: 404 in 257 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:13 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623073"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623073"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
