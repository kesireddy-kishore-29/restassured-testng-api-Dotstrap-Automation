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
| 1 | `POST /booking` | 200 | 67 | `qa-942e7a1c-b50a-4aa4-b5c3-9e68be5b1358` |
| 2 | `PUT /booking/{id}` | 403 | 68 | `qa-d94c5898-415e-4519-b178-0811a95e83b6` |
| 3 | `GET /booking/{id}` | 200 | 65 | `qa-3d02ce99-f48e-4800-9fb9-6e04f1a069a7` |
| 4 | `DELETE /booking/{id}` | 201 | 66 | `qa-29d951e2-3384-4383-ac98-741992292fad` |
| 5 | `GET /booking/{id}` | 404 | 62 | `qa-9da7e4a9-2c9b-42e9-92e6-6a4f144f42bb` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-942e7a1c-b50a-4aa4-b5c3-9e68be5b1358

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-942e7a1c-b50a-4aa4-b5c3-9e68be5b1358
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-df4ddc9c","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}

--- response: 200 in 67 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"cf-AjcZ0HZGkwYiMLE81jK4tDNY+g0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3493,"booking":{"firstname":"Keep","lastname":"Guest-df4ddc9c","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/3493
correlation: qa-d94c5898-415e-4519-b178-0811a95e83b6

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d94c5898-415e-4519-b178-0811a95e83b6
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-e97f1572","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}

--- response: 403 in 68 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/3493
correlation: qa-3d02ce99-f48e-4800-9fb9-6e04f1a069a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d02ce99-f48e-4800-9fb9-6e04f1a069a7
Content-Type: application/json

--- response: 200 in 65 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"b2-vN1Ies2cBU3aUXo7RK1y7gkYQEs"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-df4ddc9c","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/3493
correlation: qa-29d951e2-3384-4383-ac98-741992292fad

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-29d951e2-3384-4383-ac98-741992292fad
Content-Type: application/json

--- response: 201 in 66 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/3493
correlation: qa-9da7e4a9-2c9b-42e9-92e6-6a4f144f42bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9da7e4a9-2c9b-42e9-92e6-6a4f144f42bb
Content-Type: application/json

--- response: 404 in 62 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
