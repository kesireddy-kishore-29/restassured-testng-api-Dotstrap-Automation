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
| 1 | `POST /booking` | 200 | 69 | `qa-048db3be-c5d8-4ea6-ba04-9ca809243cc2` |
| 2 | `PATCH /booking/{id}` | 200 | 61 | `qa-9c61d6bf-b02f-4fa0-a474-e08b085be553` |
| 3 | `DELETE /booking/{id}` | 201 | 63 | `qa-ee8f0fa9-8fd9-4f35-8a83-f7a415ca99f4` |
| 4 | `GET /booking/{id}` | 404 | 62 | `qa-48c8e4f2-56ab-4c0b-846e-a0c5f64cedcc` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-048db3be-c5d8-4ea6-ba04-9ca809243cc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-048db3be-c5d8-4ea6-ba04-9ca809243cc2
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-0e90799c","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}

--- response: 200 in 69 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:36 GMT
Etag: W/"d0-rN/CcQVJ7pVBpBF22F/IGJ+xCgI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274856"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274856"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3499,"booking":{"firstname":"Linus","lastname":"Guest-0e90799c","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/3499
correlation: qa-9c61d6bf-b02f-4fa0-a474-e08b085be553

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-9c61d6bf-b02f-4fa0-a474-e08b085be553
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 61 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:36 GMT
Etag: W/"b3-NZAGqbmxwmHz8dQKx41NbfyJG4k"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274856"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274856"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-0e90799c","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/3499
correlation: qa-ee8f0fa9-8fd9-4f35-8a83-f7a415ca99f4

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-ee8f0fa9-8fd9-4f35-8a83-f7a415ca99f4
Content-Type: application/json

--- response: 201 in 63 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:36 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274856"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274856"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/3499
correlation: qa-48c8e4f2-56ab-4c0b-846e-a0c5f64cedcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48c8e4f2-56ab-4c0b-846e-a0c5f64cedcc
Content-Type: application/json

--- response: 404 in 62 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:36 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274856"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274856"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
