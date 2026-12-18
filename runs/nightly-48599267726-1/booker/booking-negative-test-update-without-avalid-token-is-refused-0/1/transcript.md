# Transcript: An update without a valid token is refused and changes nothing [Optional.empty]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[0]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 22 | `qa-163842fc-9356-4971-a854-d82f0fe9b041` |
| 2 | `PUT /booking/{id}` | 403 | 22 | `qa-3d9b70b6-fef4-47db-8b51-5c3146c36d68` |
| 3 | `GET /booking/{id}` | 200 | 19 | `qa-f490a412-fe75-4d72-b69d-d6b9bbee2c86` |
| 4 | `DELETE /booking/{id}` | 201 | 26 | `qa-15f7c4d9-05e7-4aa3-ad7d-117e56bdb0ef` |
| 5 | `GET /booking/{id}` | 404 | 17 | `qa-07dca932-fbc2-4fae-848e-14f8f12aaaac` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-163842fc-9356-4971-a854-d82f0fe9b041

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-163842fc-9356-4971-a854-d82f0fe9b041
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-d14a278d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Breakfast"}

--- response: 200 in 22 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"cf-X+7MT1+VD+WwvPXlgtjlM3q9wDg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3840,"booking":{"firstname":"Keep","lastname":"Guest-d14a278d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/3840
correlation: qa-3d9b70b6-fef4-47db-8b51-5c3146c36d68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d9b70b6-fef4-47db-8b51-5c3146c36d68
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-2ec1366f","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Breakfast"}

--- response: 403 in 22 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/3840
correlation: qa-f490a412-fe75-4d72-b69d-d6b9bbee2c86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f490a412-fe75-4d72-b69d-d6b9bbee2c86
Content-Type: application/json

--- response: 200 in 19 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"b2-5eShbz2s3685lubRHcHvaRwaL48"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-d14a278d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/3840
correlation: qa-15f7c4d9-05e7-4aa3-ad7d-117e56bdb0ef

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-15f7c4d9-05e7-4aa3-ad7d-117e56bdb0ef
Content-Type: application/json

--- response: 201 in 26 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/3840
correlation: qa-07dca932-fbc2-4fae-848e-14f8f12aaaac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07dca932-fbc2-4fae-848e-14f8f12aaaac
Content-Type: application/json

--- response: 404 in 17 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
