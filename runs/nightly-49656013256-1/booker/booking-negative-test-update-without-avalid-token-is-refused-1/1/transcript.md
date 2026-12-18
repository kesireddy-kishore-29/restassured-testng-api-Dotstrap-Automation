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
| 1 | `POST /booking` | 200 | 192 | `qa-f93369c7-d421-4eed-87e7-c114e5956d1c` |
| 2 | `PUT /booking/{id}` | 403 | 198 | `qa-def89c27-2fa8-4c5f-9ac3-3e8c7072203f` |
| 3 | `GET /booking/{id}` | 200 | 199 | `qa-57a19da0-b92c-4c1b-96a7-2e47334405f5` |
| 4 | `DELETE /booking/{id}` | 201 | 192 | `qa-891d2ce2-39c8-4520-bfc2-78a8121260e7` |
| 5 | `GET /booking/{id}` | 404 | 191 | `qa-e3b76faf-846f-4d9a-8864-0494a461d8fd` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-f93369c7-d421-4eed-87e7-c114e5956d1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f93369c7-d421-4eed-87e7-c114e5956d1c
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-b942c0bf","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}

--- response: 200 in 192 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:29 GMT
Etag: W/"cf-rOqKypn6y8wdWQY7ftGEo56SR28"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371429"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371429"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4971,"booking":{"firstname":"Keep","lastname":"Guest-b942c0bf","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4971
correlation: qa-def89c27-2fa8-4c5f-9ac3-3e8c7072203f

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-def89c27-2fa8-4c5f-9ac3-3e8c7072203f
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-cb08d7e0","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}

--- response: 403 in 198 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:30 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371430"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371430"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4971
correlation: qa-57a19da0-b92c-4c1b-96a7-2e47334405f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57a19da0-b92c-4c1b-96a7-2e47334405f5
Content-Type: application/json

--- response: 200 in 199 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:30 GMT
Etag: W/"b2-LGrIZNMKgMs2u/w7mve8m2VdQoM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371430"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371430"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-b942c0bf","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/4971
correlation: qa-891d2ce2-39c8-4520-bfc2-78a8121260e7

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-891d2ce2-39c8-4520-bfc2-78a8121260e7
Content-Type: application/json

--- response: 201 in 192 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:30 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371430"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371430"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/4971
correlation: qa-e3b76faf-846f-4d9a-8864-0494a461d8fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3b76faf-846f-4d9a-8864-0494a461d8fd
Content-Type: application/json

--- response: 404 in 191 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:30 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371430"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371430"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
