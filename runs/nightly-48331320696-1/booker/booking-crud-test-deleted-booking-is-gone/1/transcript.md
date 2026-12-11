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
| 1 | `POST /booking` | 200 | 46 | `qa-6981622b-b337-42a6-beb5-b8cb9903f5ea` |
| 2 | `DELETE /booking/{id}` | 201 | 35 | `qa-d8a7deb0-dede-4826-b83a-8b767d96a333` |
| 3 | `GET /booking/{id}` | 404 | 36 | `qa-d5c1f745-85fb-4e91-9fed-069ddd518a70` |
| 4 | `GET /booking/{id}` | 404 | 39 | `qa-dcf6b078-079b-4547-a237-7cc8fbb9f6c6` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-6981622b-b337-42a6-beb5-b8cb9903f5ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6981622b-b337-42a6-beb5-b8cb9903f5ea
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-a483825e","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}

--- response: 200 in 46 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"cd-DBgkCeZu/BLyy6gXuX9jJKcuVGY"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1139,"booking":{"firstname":"QA","lastname":"Guest-a483825e","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/1139
correlation: qa-d8a7deb0-dede-4826-b83a-8b767d96a333

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d8a7deb0-dede-4826-b83a-8b767d96a333
Content-Type: application/json

--- response: 201 in 35 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/1139
correlation: qa-d5c1f745-85fb-4e91-9fed-069ddd518a70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5c1f745-85fb-4e91-9fed-069ddd518a70
Content-Type: application/json

--- response: 404 in 36 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/1139
correlation: qa-dcf6b078-079b-4547-a237-7cc8fbb9f6c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcf6b078-079b-4547-a237-7cc8fbb9f6c6
Content-Type: application/json

--- response: 404 in 39 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
