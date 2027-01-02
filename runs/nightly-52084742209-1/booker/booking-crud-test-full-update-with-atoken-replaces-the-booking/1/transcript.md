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
| 1 | `POST /booking` | 200 | 174 | `qa-3150ad53-18f0-409b-9381-0944a6923853` |
| 2 | `PUT /booking/{id}` | 200 | 176 | `qa-d76e764a-1183-4516-a08e-2a82e40b4571` |
| 3 | `DELETE /booking/{id}` | 201 | 176 | `qa-eb2e7a17-fe29-4587-8dac-b5b4734e41cd` |
| 4 | `GET /booking/{id}` | 404 | 178 | `qa-2e9af61b-ab8e-4492-8027-19aa7a23bf30` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-3150ad53-18f0-409b-9381-0944a6923853

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3150ad53-18f0-409b-9381-0944a6923853
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-5f57e359","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}

--- response: 200 in 174 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:08 GMT
Etag: W/"cd-U4kVBtWW+0AtELvn15kECXvmg7E"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361948"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361948"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4215,"booking":{"firstname":"QA","lastname":"Guest-5f57e359","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4215
correlation: qa-d76e764a-1183-4516-a08e-2a82e40b4571

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d76e764a-1183-4516-a08e-2a82e40b4571
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-d1e67420","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}

--- response: 200 in 176 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:08 GMT
Etag: W/"b3-CiV2rfOq7NePoHgnRO5Hgal02E0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361948"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361948"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-d1e67420","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/4215
correlation: qa-eb2e7a17-fe29-4587-8dac-b5b4734e41cd

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-eb2e7a17-fe29-4587-8dac-b5b4734e41cd
Content-Type: application/json

--- response: 201 in 176 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:08 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361948"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361948"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4215
correlation: qa-2e9af61b-ab8e-4492-8027-19aa7a23bf30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e9af61b-ab8e-4492-8027-19aa7a23bf30
Content-Type: application/json

--- response: 404 in 178 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:08 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361948"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=apwDvrEPjOjvpEbxMoNIguEeesAm0XkDGWdA7XB1N%2Bs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361948"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
