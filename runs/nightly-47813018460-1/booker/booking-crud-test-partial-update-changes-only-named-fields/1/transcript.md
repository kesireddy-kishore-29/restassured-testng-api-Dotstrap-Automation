# Transcript: A partial update changes only the named fields

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#partialUpdateChangesOnlyNamedFields` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 25 | `qa-2fac99b7-8b14-423f-9f1e-e12863dc409b` |
| 2 | `PATCH /booking/{id}` | 200 | 27 | `qa-3f878221-2181-4caa-8ff9-9047329e1d9f` |
| 3 | `DELETE /booking/{id}` | 201 | 23 | `qa-6027d884-826b-4d47-ab32-612f540c785b` |
| 4 | `GET /booking/{id}` | 404 | 20 | `qa-3fb76737-cda9-4967-9708-7fccc5f9531f` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-2fac99b7-8b14-423f-9f1e-e12863dc409b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fac99b7-8b14-423f-9f1e-e12863dc409b
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-643f0e6a","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}

--- response: 200 in 25 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"d0-g72wllB+WtVlJ3iFBY2ycnEbEZ8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2336,"booking":{"firstname":"Linus","lastname":"Guest-643f0e6a","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/2336
correlation: qa-3f878221-2181-4caa-8ff9-9047329e1d9f

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-3f878221-2181-4caa-8ff9-9047329e1d9f
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 27 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:45 GMT
Etag: W/"b3-QJZ/BzMWe7XY2PF49uw9RLFS3V0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=hLiGHOXNwwAg2374qGj003SEw3TeQ%2BLjM6FUjALATWk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643885"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=hLiGHOXNwwAg2374qGj003SEw3TeQ%2BLjM6FUjALATWk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643885"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-643f0e6a","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/2336
correlation: qa-6027d884-826b-4d47-ab32-612f540c785b

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-6027d884-826b-4d47-ab32-612f540c785b
Content-Type: application/json

--- response: 201 in 23 ms ---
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
#4 GET https://restful-booker.herokuapp.com/booking/2336
correlation: qa-3fb76737-cda9-4967-9708-7fccc5f9531f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fb76737-cda9-4967-9708-7fccc5f9531f
Content-Type: application/json

--- response: 404 in 20 ms ---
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
