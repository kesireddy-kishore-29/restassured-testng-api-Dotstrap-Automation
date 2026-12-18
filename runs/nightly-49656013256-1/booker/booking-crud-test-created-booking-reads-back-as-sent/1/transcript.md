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
| 1 | `POST /booking` | 200 | 206 | `qa-c2bcbf92-4e64-4ff2-84ab-b7f91de7177e` |
| 2 | `GET /booking/{id}` | 200 | 204 | `qa-1cf24f3c-e38d-49ee-a5e9-60f5a387eee7` |
| 3 | `POST /auth` | 200 | 197 | `qa-9f565d16-d5f4-4467-957d-fc9c0440da72` |
| 4 | `DELETE /booking/{id}` | 201 | 193 | `qa-b7df4e25-bab9-441e-9145-13c739d453d9` |
| 5 | `GET /booking/{id}` | 404 | 196 | `qa-87e5f5d8-4d57-4a84-9112-0c7dde9e916f` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-c2bcbf92-4e64-4ff2-84ab-b7f91de7177e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2bcbf92-4e64-4ff2-84ab-b7f91de7177e
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-9306aba4","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Late check-in"}

--- response: 200 in 206 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:29 GMT
Etag: W/"d2-A/bWVJjznQjTZ95rPEgYYflORG8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371429"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371429"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4965,"booking":{"firstname":"Ada","lastname":"Guest-9306aba4","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/4965
correlation: qa-1cf24f3c-e38d-49ee-a5e9-60f5a387eee7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cf24f3c-e38d-49ee-a5e9-60f5a387eee7
Content-Type: application/json

--- response: 200 in 204 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:29 GMT
Etag: W/"b5-mSdXtgDycsv0v0JXJk07PW6oXPo"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371429"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371429"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-9306aba4","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-9f565d16-d5f4-4467-957d-fc9c0440da72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f565d16-d5f4-4467-957d-fc9c0440da72
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 197 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:29 GMT
Etag: W/"1b-3XJ8F8STeZig/tl9oKd+grLHhlg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371429"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371429"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/4965
correlation: qa-b7df4e25-bab9-441e-9145-13c739d453d9

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-b7df4e25-bab9-441e-9145-13c739d453d9
Content-Type: application/json

--- response: 201 in 193 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:29 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371429"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371429"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/4965
correlation: qa-87e5f5d8-4d57-4a84-9112-0c7dde9e916f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87e5f5d8-4d57-4a84-9112-0c7dde9e916f
Content-Type: application/json

--- response: 404 in 196 ms ---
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
