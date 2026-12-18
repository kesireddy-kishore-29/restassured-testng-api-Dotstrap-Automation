# Transcript: A full update with a token replaces the booking

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#fullUpdateWithATokenReplacesTheBooking` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 188 | `qa-8b70a9b0-c00a-4334-948c-418428d61fd4` |
| 2 | `PUT /booking/{id}` | 200 | 198 | `qa-ea56da65-161d-4dc3-84ce-9b9c8f9c790d` |
| 3 | `DELETE /booking/{id}` | 201 | 198 | `qa-408b6975-874e-4dc8-9e72-5af369efa7f0` |
| 4 | `GET /booking/{id}` | 404 | 201 | `qa-98609e44-6397-411f-a2d4-c5c58dc2e24f` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-8b70a9b0-c00a-4334-948c-418428d61fd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b70a9b0-c00a-4334-948c-418428d61fd4
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-7629d5b0","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}

--- response: 200 in 188 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:30 GMT
Etag: W/"cd-+7RgLbozZrYf/DGQJwgwQ1bte/o"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371430"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371430"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4981,"booking":{"firstname":"QA","lastname":"Guest-7629d5b0","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4981
correlation: qa-ea56da65-161d-4dc3-84ce-9b9c8f9c790d

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-ea56da65-161d-4dc3-84ce-9b9c8f9c790d
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-f4027db6","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}

--- response: 200 in 198 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:31 GMT
Etag: W/"b3-TdO8IREqg/ya8fntXIX50qYLnx4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=%2FVYX8W81pwcsOgqm7RUEnHHsUpBKV0CB96NSL8jEqhk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371431"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=%2FVYX8W81pwcsOgqm7RUEnHHsUpBKV0CB96NSL8jEqhk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371431"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-f4027db6","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/4981
correlation: qa-408b6975-874e-4dc8-9e72-5af369efa7f0

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-408b6975-874e-4dc8-9e72-5af369efa7f0
Content-Type: application/json

--- response: 201 in 198 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:31 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=%2FVYX8W81pwcsOgqm7RUEnHHsUpBKV0CB96NSL8jEqhk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371431"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=%2FVYX8W81pwcsOgqm7RUEnHHsUpBKV0CB96NSL8jEqhk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371431"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4981
correlation: qa-98609e44-6397-411f-a2d4-c5c58dc2e24f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98609e44-6397-411f-a2d4-c5c58dc2e24f
Content-Type: application/json

--- response: 404 in 201 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:31 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=%2FVYX8W81pwcsOgqm7RUEnHHsUpBKV0CB96NSL8jEqhk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371431"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=%2FVYX8W81pwcsOgqm7RUEnHHsUpBKV0CB96NSL8jEqhk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371431"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
