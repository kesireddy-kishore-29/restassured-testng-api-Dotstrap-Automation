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
| 1 | `POST /booking` | 200 | 175 | `qa-17b4bf74-039c-4b15-8da5-594929fd1715` |
| 2 | `PATCH /booking/{id}` | 200 | 178 | `qa-1cea60a5-e7ba-4456-a001-b21199c63777` |
| 3 | `DELETE /booking/{id}` | 201 | 186 | `qa-7bf2e170-c286-4d60-92d2-5d680a9d1a55` |
| 4 | `GET /booking/{id}` | 404 | 178 | `qa-366739e3-0523-4c4c-b97e-d15963d20b39` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-17b4bf74-039c-4b15-8da5-594929fd1715

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17b4bf74-039c-4b15-8da5-594929fd1715
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-aef54015","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}

--- response: 200 in 175 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:18 GMT
Etag: W/"d0-U750WRh8oCiam+1zGpeA4YdBftY"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736318"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736318"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2274,"booking":{"firstname":"Linus","lastname":"Guest-aef54015","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/2274
correlation: qa-1cea60a5-e7ba-4456-a001-b21199c63777

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1cea60a5-e7ba-4456-a001-b21199c63777
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 178 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:18 GMT
Etag: W/"b3-hi2/rekxHBwaDOIhXPzCzXScMFo"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736318"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fxNIZy2lgDyChbaaAVNO79LaWSmgukw2z5yHtU5s%2FEc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736318"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-aef54015","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/2274
correlation: qa-7bf2e170-c286-4d60-92d2-5d680a9d1a55

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-7bf2e170-c286-4d60-92d2-5d680a9d1a55
Content-Type: application/json

--- response: 201 in 186 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:19 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=%2BjPBT6MdvhxYckRfxlTYGAxlq10bSWv%2FbilNVUBWQW4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736319"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=%2BjPBT6MdvhxYckRfxlTYGAxlq10bSWv%2FbilNVUBWQW4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736319"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/2274
correlation: qa-366739e3-0523-4c4c-b97e-d15963d20b39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-366739e3-0523-4c4c-b97e-d15963d20b39
Content-Type: application/json

--- response: 404 in 178 ms ---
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
