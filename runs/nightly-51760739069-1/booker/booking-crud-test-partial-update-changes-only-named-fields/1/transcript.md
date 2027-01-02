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
| 1 | `POST /booking` | 200 | 114 | `qa-7ebaf053-93f9-4813-b022-712bd16f2666` |
| 2 | `PATCH /booking/{id}` | 200 | 98 | `qa-6318984c-6e9d-45cb-8592-01fd0049bb2d` |
| 3 | `DELETE /booking/{id}` | 201 | 96 | `qa-a4bd0152-c868-448f-9528-ea5d09f56c6b` |
| 4 | `GET /booking/{id}` | 404 | 98 | `qa-3d8c01c5-f738-492f-af11-844568ddabfa` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-7ebaf053-93f9-4813-b022-712bd16f2666

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ebaf053-93f9-4813-b022-712bd16f2666
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-54495d07","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}

--- response: 200 in 114 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:08 GMT
Etag: W/"cf-nKSHmFh/BwYuKpF6L7X2nsHcEVI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189868"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189868"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":102,"booking":{"firstname":"Linus","lastname":"Guest-54495d07","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/102
correlation: qa-6318984c-6e9d-45cb-8592-01fd0049bb2d

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-6318984c-6e9d-45cb-8592-01fd0049bb2d
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 98 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:08 GMT
Etag: W/"b3-1e7GZfyN6xwHviXTMaiIh3X75kQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189868"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189868"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-54495d07","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/102
correlation: qa-a4bd0152-c868-448f-9528-ea5d09f56c6b

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-a4bd0152-c868-448f-9528-ea5d09f56c6b
Content-Type: application/json

--- response: 201 in 96 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:08 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189868"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189868"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/102
correlation: qa-3d8c01c5-f738-492f-af11-844568ddabfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d8c01c5-f738-492f-af11-844568ddabfa
Content-Type: application/json

--- response: 404 in 98 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:08 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189868"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189868"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
