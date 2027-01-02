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
| 1 | `POST /booking` | 200 | 18 | `qa-a20839c5-2458-4292-95a4-f84501aad270` |
| 2 | `PATCH /booking/{id}` | 200 | 16 | `qa-ede5d2b4-7008-4b2e-94b9-ad13188d5ab5` |
| 3 | `DELETE /booking/{id}` | 201 | 21 | `qa-1c07fb97-49fc-4540-97f5-eaf33d637a2d` |
| 4 | `GET /booking/{id}` | 404 | 17 | `qa-80dd208f-d99a-4a91-ac9d-c95eab6c0bf8` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-a20839c5-2458-4292-95a4-f84501aad270

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a20839c5-2458-4292-95a4-f84501aad270
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-cc6a1763","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Breakfast"}

--- response: 200 in 18 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:42 GMT
Etag: W/"d0-cTjUtIetzw2RhPPYEYhntAtyjyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881582"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881582"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4561,"booking":{"firstname":"Linus","lastname":"Guest-cc6a1763","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/4561
correlation: qa-ede5d2b4-7008-4b2e-94b9-ad13188d5ab5

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-ede5d2b4-7008-4b2e-94b9-ad13188d5ab5
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 16 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:42 GMT
Etag: W/"b3-chfENrpDceQ1Cxo0t++qXfd9uJc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881582"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881582"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-cc6a1763","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/4561
correlation: qa-1c07fb97-49fc-4540-97f5-eaf33d637a2d

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1c07fb97-49fc-4540-97f5-eaf33d637a2d
Content-Type: application/json

--- response: 201 in 21 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:42 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881582"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881582"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4561
correlation: qa-80dd208f-d99a-4a91-ac9d-c95eab6c0bf8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80dd208f-d99a-4a91-ac9d-c95eab6c0bf8
Content-Type: application/json

--- response: 404 in 17 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:42 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881582"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881582"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
