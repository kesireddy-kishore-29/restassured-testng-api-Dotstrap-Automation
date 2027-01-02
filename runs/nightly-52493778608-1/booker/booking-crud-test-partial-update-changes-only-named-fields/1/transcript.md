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
| 1 | `POST /booking` | 200 | 192 | `qa-a8bdd100-5f91-4ca7-93bf-6c8bfa34cf58` |
| 2 | `PATCH /booking/{id}` | 200 | 190 | `qa-5bc71721-55a3-418e-b22f-5a8603e7ec47` |
| 3 | `DELETE /booking/{id}` | 201 | 195 | `qa-d7a3a685-80a2-441e-8d17-80e150834e37` |
| 4 | `GET /booking/{id}` | 404 | 204 | `qa-c4dff6c3-4cf0-416c-ab90-5c9cd52bd80a` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-a8bdd100-5f91-4ca7-93bf-6c8bfa34cf58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8bdd100-5f91-4ca7-93bf-6c8bfa34cf58
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-e1b2aef6","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}

--- response: 200 in 192 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:19 GMT
Etag: W/"d0-PkCNc0HMUNrTpkfbZyDCA3g4oaQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537459"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537459"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1766,"booking":{"firstname":"Linus","lastname":"Guest-e1b2aef6","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/1766
correlation: qa-5bc71721-55a3-418e-b22f-5a8603e7ec47

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-5bc71721-55a3-418e-b22f-5a8603e7ec47
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 190 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:19 GMT
Etag: W/"b3-xzKBBu7T2o7cq6791iVvXKToTpA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537459"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537459"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-e1b2aef6","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/1766
correlation: qa-d7a3a685-80a2-441e-8d17-80e150834e37

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d7a3a685-80a2-441e-8d17-80e150834e37
Content-Type: application/json

--- response: 201 in 195 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:19 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537459"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537459"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/1766
correlation: qa-c4dff6c3-4cf0-416c-ab90-5c9cd52bd80a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4dff6c3-4cf0-416c-ab90-5c9cd52bd80a
Content-Type: application/json

--- response: 404 in 204 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:20 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3s2NYsUoMLxeUrud9HjV%2FsyP1yDGSmzELqUZswDz1ao%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537460"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3s2NYsUoMLxeUrud9HjV%2FsyP1yDGSmzELqUZswDz1ao%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537460"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
