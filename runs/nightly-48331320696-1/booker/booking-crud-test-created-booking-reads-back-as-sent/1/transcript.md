# Transcript: A created booking reads back exactly as sent

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#createdBookingReadsBackAsSent` |
| Features | FEAT-BOOK-01, FEAT-BOOK-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 51 | `qa-a913db12-b2ef-4354-bc22-90eb27122404` |
| 2 | `GET /booking/{id}` | 200 | 49 | `qa-b0f350aa-9fb2-4e63-99c3-18dd06784e9e` |
| 3 | `POST /auth` | 200 | 38 | `qa-4fad5eb3-9877-4925-bd9a-563fbfe2372a` |
| 4 | `DELETE /booking/{id}` | 201 | 42 | `qa-8c55625f-e605-4ad6-84bd-b32bcc28b89a` |
| 5 | `GET /booking/{id}` | 404 | 37 | `qa-19325e14-5347-4763-a333-974bcd6c8321` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-a913db12-b2ef-4354-bc22-90eb27122404

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a913db12-b2ef-4354-bc22-90eb27122404
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-71944986","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Late check-in"}

--- response: 200 in 51 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:30 GMT
Etag: W/"d2-hFj1EV2vi8R7TQEZHJD6od8nKCc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=t3E2H8OhCJD7vaScbk95fWOJtY0EkqZdCGqjBXce3jE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828610"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=t3E2H8OhCJD7vaScbk95fWOJtY0EkqZdCGqjBXce3jE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828610"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1134,"booking":{"firstname":"Ada","lastname":"Guest-71944986","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/1134
correlation: qa-b0f350aa-9fb2-4e63-99c3-18dd06784e9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0f350aa-9fb2-4e63-99c3-18dd06784e9e
Content-Type: application/json

--- response: 200 in 49 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"b5-8xGhNGOIcU1ID5ljhqhIU8A7J/I"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-71944986","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-4fad5eb3-9877-4925-bd9a-563fbfe2372a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fad5eb3-9877-4925-bd9a-563fbfe2372a
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 38 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"1b-m6YCrXmD4W4Z0J1hSJt5q3sTRfQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/1134
correlation: qa-8c55625f-e605-4ad6-84bd-b32bcc28b89a

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-8c55625f-e605-4ad6-84bd-b32bcc28b89a
Content-Type: application/json

--- response: 201 in 42 ms ---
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

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/1134
correlation: qa-19325e14-5347-4763-a333-974bcd6c8321

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19325e14-5347-4763-a333-974bcd6c8321
Content-Type: application/json

--- response: 404 in 37 ms ---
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
