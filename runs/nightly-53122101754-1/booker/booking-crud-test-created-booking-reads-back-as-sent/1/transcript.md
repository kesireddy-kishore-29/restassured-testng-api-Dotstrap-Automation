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
| 1 | `POST /booking` | 200 | 829 | `qa-ed901eaa-3934-4836-8f4a-bbaa94c67f70` |
| 2 | `GET /booking/{id}` | 200 | 134 | `qa-c0e32d07-f121-487d-b9e2-d3d0ee9af430` |
| 3 | `POST /auth` | 200 | 102 | `qa-4e23a0bb-99d3-48c8-81e3-8b0d8712f47f` |
| 4 | `DELETE /booking/{id}` | 201 | 118 | `qa-b8ce0cd1-9d77-4e5e-9013-b0506b426adc` |
| 5 | `GET /booking/{id}` | 404 | 108 | `qa-604c7461-2e20-474a-a2c2-779c5209be22` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-ed901eaa-3934-4836-8f4a-bbaa94c67f70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed901eaa-3934-4836-8f4a-bbaa94c67f70
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-75ddbf8f","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Late check-in"}

--- response: 200 in 829 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:04 GMT
Etag: W/"d2-oK0OdWMQTonHSOoxhycdbDaDhzM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=wnSOGIyrCkWxMEbBMGxhTKKdkorazQgS4Rc%2B0TdggNc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797304"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=wnSOGIyrCkWxMEbBMGxhTKKdkorazQgS4Rc%2B0TdggNc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797304"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2130,"booking":{"firstname":"Ada","lastname":"Guest-75ddbf8f","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/2130
correlation: qa-c0e32d07-f121-487d-b9e2-d3d0ee9af430

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0e32d07-f121-487d-b9e2-d3d0ee9af430
Content-Type: application/json

--- response: 200 in 134 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:04 GMT
Etag: W/"b5-BZ9V149uBg8yiVKEbeHYrccLvHQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=wnSOGIyrCkWxMEbBMGxhTKKdkorazQgS4Rc%2B0TdggNc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797304"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=wnSOGIyrCkWxMEbBMGxhTKKdkorazQgS4Rc%2B0TdggNc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797304"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-75ddbf8f","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-4e23a0bb-99d3-48c8-81e3-8b0d8712f47f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e23a0bb-99d3-48c8-81e3-8b0d8712f47f
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 102 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:05 GMT
Etag: W/"1b-tzcsRVdrMiYWx8oL8VYCpL3b3WE"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797305"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797305"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/2130
correlation: qa-b8ce0cd1-9d77-4e5e-9013-b0506b426adc

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-b8ce0cd1-9d77-4e5e-9013-b0506b426adc
Content-Type: application/json

--- response: 201 in 118 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:05 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797305"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797305"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/2130
correlation: qa-604c7461-2e20-474a-a2c2-779c5209be22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-604c7461-2e20-474a-a2c2-779c5209be22
Content-Type: application/json

--- response: 404 in 108 ms ---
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
