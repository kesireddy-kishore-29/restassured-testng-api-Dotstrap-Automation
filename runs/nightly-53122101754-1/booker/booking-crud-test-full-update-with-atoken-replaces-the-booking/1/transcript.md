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
| 1 | `POST /booking` | 200 | 100 | `qa-09f98f3d-4f60-4c90-880a-62e34c88e9a0` |
| 2 | `PUT /booking/{id}` | 200 | 114 | `qa-3badcc08-36b0-4b0f-89c9-e6ff04997be5` |
| 3 | `DELETE /booking/{id}` | 201 | 106 | `qa-d21c442b-1605-468b-be98-4c5693f25e28` |
| 4 | `GET /booking/{id}` | 404 | 95 | `qa-b1046f2a-a51e-49a6-bacf-394f30489862` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-09f98f3d-4f60-4c90-880a-62e34c88e9a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09f98f3d-4f60-4c90-880a-62e34c88e9a0
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-d16a341f","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}

--- response: 200 in 100 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:05 GMT
Etag: W/"cd-+lVXhWtB5T1fbTY1O2tTgm5kdKE"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797305"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797305"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2141,"booking":{"firstname":"QA","lastname":"Guest-d16a341f","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2141
correlation: qa-3badcc08-36b0-4b0f-89c9-e6ff04997be5

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-3badcc08-36b0-4b0f-89c9-e6ff04997be5
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-f22e06ca","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}

--- response: 200 in 114 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:05 GMT
Etag: W/"b3-GaIL7Ml8Q5qdfItZOjuvOGOGMPk"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797305"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797305"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-f22e06ca","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/2141
correlation: qa-d21c442b-1605-468b-be98-4c5693f25e28

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d21c442b-1605-468b-be98-4c5693f25e28
Content-Type: application/json

--- response: 201 in 106 ms ---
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

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/2141
correlation: qa-b1046f2a-a51e-49a6-bacf-394f30489862

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1046f2a-a51e-49a6-bacf-394f30489862
Content-Type: application/json

--- response: 404 in 95 ms ---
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
