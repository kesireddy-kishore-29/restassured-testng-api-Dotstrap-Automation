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
| 1 | `POST /booking` | 200 | 24 | `qa-299938ce-a99c-4d2f-a06b-bcb9d69e6166` |
| 2 | `PUT /booking/{id}` | 200 | 27 | `qa-074767d0-67fd-43ad-88a6-ae940eafa4ec` |
| 3 | `DELETE /booking/{id}` | 201 | 34 | `qa-56beca97-214f-4cfd-b182-216ee87c15a6` |
| 4 | `GET /booking/{id}` | 404 | 26 | `qa-ce7b36d5-f50c-46bf-ae6b-017103bba90f` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-299938ce-a99c-4d2f-a06b-bcb9d69e6166

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-299938ce-a99c-4d2f-a06b-bcb9d69e6166
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-33c6219b","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}

--- response: 200 in 24 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"cd-3JvA2P9pnTgJIHjp/MkRnTwyluo"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2334,"booking":{"firstname":"QA","lastname":"Guest-33c6219b","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2334
correlation: qa-074767d0-67fd-43ad-88a6-ae940eafa4ec

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-074767d0-67fd-43ad-88a6-ae940eafa4ec
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-26938e98","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}

--- response: 200 in 27 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"b3-tl4o7rlIf4RYblu4FDwl87giVg4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-26938e98","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/2334
correlation: qa-56beca97-214f-4cfd-b182-216ee87c15a6

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-56beca97-214f-4cfd-b182-216ee87c15a6
Content-Type: application/json

--- response: 201 in 34 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:45 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=hLiGHOXNwwAg2374qGj003SEw3TeQ%2BLjM6FUjALATWk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643885"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=hLiGHOXNwwAg2374qGj003SEw3TeQ%2BLjM6FUjALATWk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643885"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/2334
correlation: qa-ce7b36d5-f50c-46bf-ae6b-017103bba90f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce7b36d5-f50c-46bf-ae6b-017103bba90f
Content-Type: application/json

--- response: 404 in 26 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:45 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=hLiGHOXNwwAg2374qGj003SEw3TeQ%2BLjM6FUjALATWk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643885"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=hLiGHOXNwwAg2374qGj003SEw3TeQ%2BLjM6FUjALATWk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643885"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
