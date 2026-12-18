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
| 1 | `POST /booking` | 200 | 194 | `qa-45655b0d-7ad9-452d-a568-97c38cf3259a` |
| 2 | `PATCH /booking/{id}` | 200 | 194 | `qa-62b262fe-5882-4458-93c8-83aad183ceca` |
| 3 | `DELETE /booking/{id}` | 201 | 189 | `qa-744f4609-83f4-4093-aa16-88141bc156f2` |
| 4 | `GET /booking/{id}` | 404 | 188 | `qa-24ffee09-f3da-4121-bf54-acdb5ae18de0` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-45655b0d-7ad9-452d-a568-97c38cf3259a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45655b0d-7ad9-452d-a568-97c38cf3259a
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-94a6b86b","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}

--- response: 200 in 194 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:37 GMT
Etag: W/"d0-nyhG/rZ4r6yc7NUJ9E746h+nsR0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270037"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270037"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":5129,"booking":{"firstname":"Linus","lastname":"Guest-94a6b86b","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/5129
correlation: qa-62b262fe-5882-4458-93c8-83aad183ceca

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-62b262fe-5882-4458-93c8-83aad183ceca
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 194 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:37 GMT
Etag: W/"b3-rsReCs/W2CaiXaiW/WcrjMvl/zs"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270037"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270037"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-94a6b86b","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/5129
correlation: qa-744f4609-83f4-4093-aa16-88141bc156f2

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-744f4609-83f4-4093-aa16-88141bc156f2
Content-Type: application/json

--- response: 201 in 189 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:37 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270037"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270037"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/5129
correlation: qa-24ffee09-f3da-4121-bf54-acdb5ae18de0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24ffee09-f3da-4121-bf54-acdb5ae18de0
Content-Type: application/json

--- response: 404 in 188 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:37 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270037"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270037"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
