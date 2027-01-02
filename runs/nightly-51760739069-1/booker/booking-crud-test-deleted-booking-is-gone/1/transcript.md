# Transcript: A deleted booking is gone (404 on read)

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#deletedBookingIsGone` |
| Features | FEAT-BOOK-04 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 89 | `qa-4096dcb8-f18a-4154-b19c-05d684ccb751` |
| 2 | `DELETE /booking/{id}` | 201 | 107 | `qa-74dd7edd-0727-4481-aa61-99a7bf66f578` |
| 3 | `GET /booking/{id}` | 404 | 117 | `qa-d9ab4c0e-e736-4aed-8030-cf60ac9326f1` |
| 4 | `GET /booking/{id}` | 404 | 109 | `qa-9e701a90-8a39-4024-91ed-304ba206c34e` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-4096dcb8-f18a-4154-b19c-05d684ccb751

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4096dcb8-f18a-4154-b19c-05d684ccb751
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-b3da8629","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}

--- response: 200 in 89 ms ---
Content-Length: 203
Content-Type: application/json; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:07 GMT
Etag: W/"cb-CtOqdNzegIOgX+ydi6d0nrtiwwU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189867"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189867"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":92,"booking":{"firstname":"QA","lastname":"Guest-b3da8629","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/92
correlation: qa-74dd7edd-0727-4481-aa61-99a7bf66f578

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-74dd7edd-0727-4481-aa61-99a7bf66f578
Content-Type: application/json

--- response: 201 in 107 ms ---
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

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/92
correlation: qa-d9ab4c0e-e736-4aed-8030-cf60ac9326f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9ab4c0e-e736-4aed-8030-cf60ac9326f1
Content-Type: application/json

--- response: 404 in 117 ms ---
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

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/92
correlation: qa-9e701a90-8a39-4024-91ed-304ba206c34e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e701a90-8a39-4024-91ed-304ba206c34e
Content-Type: application/json

--- response: 404 in 109 ms ---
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
