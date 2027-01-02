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
| 1 | `POST /booking` | 200 | 228 | `qa-fa4a1d05-6d9d-45ea-90be-52152939fb6b` |
| 2 | `PUT /booking/{id}` | 200 | 228 | `qa-d4dc4ebc-62e4-4ed6-a3f6-00b9d2e943a4` |
| 3 | `DELETE /booking/{id}` | 201 | 219 | `qa-a018e944-c9e5-4ca3-a29f-7bcf77742b37` |
| 4 | `GET /booking/{id}` | 404 | 227 | `qa-09b3726e-867c-436a-803c-18c1d91cf7f9` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-fa4a1d05-6d9d-45ea-90be-52152939fb6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa4a1d05-6d9d-45ea-90be-52152939fb6b
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-cf3d648c","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}

--- response: 200 in 228 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:17 GMT
Etag: W/"cd-A+rgUx0QVB5vGxiXKARgkxPEjkk"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102757"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102757"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4435,"booking":{"firstname":"QA","lastname":"Guest-cf3d648c","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4435
correlation: qa-d4dc4ebc-62e4-4ed6-a3f6-00b9d2e943a4

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d4dc4ebc-62e4-4ed6-a3f6-00b9d2e943a4
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-30423d20","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}

--- response: 200 in 228 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:17 GMT
Etag: W/"b3-n341c6Rs8OM6jhMEU2wAIg1S+O0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102757"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102757"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-30423d20","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/4435
correlation: qa-a018e944-c9e5-4ca3-a29f-7bcf77742b37

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-a018e944-c9e5-4ca3-a29f-7bcf77742b37
Content-Type: application/json

--- response: 201 in 219 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:17 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102757"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102757"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4435
correlation: qa-09b3726e-867c-436a-803c-18c1d91cf7f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09b3726e-867c-436a-803c-18c1d91cf7f9
Content-Type: application/json

--- response: 404 in 227 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:17 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102757"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=XkTLynkg7M12LBEkzAx0pDWMdIBHDDVEB4K4%2BX1IZD0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102757"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
