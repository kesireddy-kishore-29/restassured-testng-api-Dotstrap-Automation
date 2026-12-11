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
| 1 | `POST /booking` | 200 | 728 | `qa-5b3434c3-f746-4f7e-b49d-c492655e81fd` |
| 2 | `PUT /booking/{id}` | 403 | 47 | `qa-265a1352-dfd7-4ea0-807b-6b3154d05aff` |
| 3 | `GET /booking/{id}` | 200 | 39 | `qa-b767d436-82e5-4395-a156-b9349905c44b` |
| 4 | `POST /auth` | 200 | 32 | `qa-f926b3b8-d606-4f69-a371-992b4e8c1fcb` |
| 5 | `DELETE /booking/{id}` | 201 | 35 | `qa-9bba5f6d-c7a7-4312-8a63-175816c965e9` |
| 6 | `GET /booking/{id}` | 404 | 30 | `qa-f75d8112-0550-4806-a666-2956324dfbbc` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-5b3434c3-f746-4f7e-b49d-c492655e81fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b3434c3-f746-4f7e-b49d-c492655e81fd
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-38b27e1d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}

--- response: 200 in 728 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:43 GMT
Etag: W/"cf-Gb2b4b2JfvtTKLjybCcDY7gXXyQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=NY8AlGaCF3wqkZDi%2BsO1GnakwUpOEwTHNdfJey49YpU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643883"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=NY8AlGaCF3wqkZDi%2BsO1GnakwUpOEwTHNdfJey49YpU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643883"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2314,"booking":{"firstname":"Keep","lastname":"Guest-38b27e1d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2314
correlation: qa-265a1352-dfd7-4ea0-807b-6b3154d05aff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-265a1352-dfd7-4ea0-807b-6b3154d05aff
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-df75a6a5","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}

--- response: 403 in 47 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:43 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=NY8AlGaCF3wqkZDi%2BsO1GnakwUpOEwTHNdfJey49YpU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643883"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=NY8AlGaCF3wqkZDi%2BsO1GnakwUpOEwTHNdfJey49YpU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643883"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2314
correlation: qa-b767d436-82e5-4395-a156-b9349905c44b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b767d436-82e5-4395-a156-b9349905c44b
Content-Type: application/json

--- response: 200 in 39 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:43 GMT
Etag: W/"b2-ciUvntwkI6DhE/jEox47hmWmlfg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=NY8AlGaCF3wqkZDi%2BsO1GnakwUpOEwTHNdfJey49YpU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643883"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=NY8AlGaCF3wqkZDi%2BsO1GnakwUpOEwTHNdfJey49YpU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643883"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-38b27e1d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-f926b3b8-d606-4f69-a371-992b4e8c1fcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f926b3b8-d606-4f69-a371-992b4e8c1fcb
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 32 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"1b-W7di84mZlBQzE5jOj/iEo/JXIDA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/2314
correlation: qa-9bba5f6d-c7a7-4312-8a63-175816c965e9

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-9bba5f6d-c7a7-4312-8a63-175816c965e9
Content-Type: application/json

--- response: 201 in 35 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/2314
correlation: qa-f75d8112-0550-4806-a666-2956324dfbbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f75d8112-0550-4806-a666-2956324dfbbc
Content-Type: application/json

--- response: 404 in 30 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
