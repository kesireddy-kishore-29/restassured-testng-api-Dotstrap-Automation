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
| 1 | `POST /booking` | 200 | 175 | `qa-e6268de6-1097-48b8-95f7-c1fa1b5c8c60` |
| 2 | `PUT /booking/{id}` | 200 | 175 | `qa-911759e1-618f-45d0-a19c-009870312390` |
| 3 | `DELETE /booking/{id}` | 201 | 178 | `qa-c7d32845-f136-4114-8f27-207267b6605f` |
| 4 | `GET /booking/{id}` | 404 | 189 | `qa-e2c3b65c-ce5e-4e38-ae3b-b63b91ec76bf` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-e6268de6-1097-48b8-95f7-c1fa1b5c8c60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6268de6-1097-48b8-95f7-c1fa1b5c8c60
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-94f7d919","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}

--- response: 200 in 175 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:18 GMT
Etag: W/"cd-M6oOADaMOxXD9E/IrVCFj0eZxNg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736318"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736318"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2271,"booking":{"firstname":"QA","lastname":"Guest-94f7d919","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2271
correlation: qa-911759e1-618f-45d0-a19c-009870312390

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-911759e1-618f-45d0-a19c-009870312390
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-37b6ced2","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}

--- response: 200 in 175 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:18 GMT
Etag: W/"b3-E+JLKrhZLg2pn3/OjdNOvdOSxtI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736318"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736318"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-37b6ced2","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/2271
correlation: qa-c7d32845-f136-4114-8f27-207267b6605f

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-c7d32845-f136-4114-8f27-207267b6605f
Content-Type: application/json

--- response: 201 in 178 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:18 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736318"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736318"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/2271
correlation: qa-e2c3b65c-ce5e-4e38-ae3b-b63b91ec76bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2c3b65c-ce5e-4e38-ae3b-b63b91ec76bf
Content-Type: application/json

--- response: 404 in 189 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:19 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=%2BjPBT6MdvhxYckRfxlTYGAxlq10bSWv%2FbilNVUBWQW4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736319"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=%2BjPBT6MdvhxYckRfxlTYGAxlq10bSWv%2FbilNVUBWQW4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736319"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
