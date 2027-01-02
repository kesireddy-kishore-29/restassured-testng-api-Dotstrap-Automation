# Transcript: An update without a valid token is refused and changes nothing [Optional[not-a-real-token]]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[1]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 178 | `qa-e90d882f-647f-460c-98be-0fa70861056f` |
| 2 | `PUT /booking/{id}` | 403 | 177 | `qa-1a3456ee-b72c-49cc-a84c-a913a350ab61` |
| 3 | `GET /booking/{id}` | 200 | 177 | `qa-837aa0d8-2e87-427b-9ba5-139cb661b15c` |
| 4 | `DELETE /booking/{id}` | 201 | 177 | `qa-d8c41e93-54f8-45bd-acd2-7746a67f45c6` |
| 5 | `GET /booking/{id}` | 404 | 177 | `qa-a7bbfd54-99fe-47d4-b627-cc9c478af589` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-e90d882f-647f-460c-98be-0fa70861056f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e90d882f-647f-460c-98be-0fa70861056f
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-341e57c6","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}

--- response: 200 in 178 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:07 GMT
Etag: W/"cf-qdevgmkceIqQ/41GF0w719yz1yE"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361947"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361947"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4203,"booking":{"firstname":"Keep","lastname":"Guest-341e57c6","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4203
correlation: qa-1a3456ee-b72c-49cc-a84c-a913a350ab61

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1a3456ee-b72c-49cc-a84c-a913a350ab61
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-5d4b1e60","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}

--- response: 403 in 177 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:07 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361947"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361947"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4203
correlation: qa-837aa0d8-2e87-427b-9ba5-139cb661b15c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-837aa0d8-2e87-427b-9ba5-139cb661b15c
Content-Type: application/json

--- response: 200 in 177 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:07 GMT
Etag: W/"b2-NgsECkxxlaV9D7GZfTKgXfaTk1E"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361947"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361947"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-341e57c6","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/4203
correlation: qa-d8c41e93-54f8-45bd-acd2-7746a67f45c6

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d8c41e93-54f8-45bd-acd2-7746a67f45c6
Content-Type: application/json

--- response: 201 in 177 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:07 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361947"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361947"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/4203
correlation: qa-a7bbfd54-99fe-47d4-b627-cc9c478af589

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7bbfd54-99fe-47d4-b627-cc9c478af589
Content-Type: application/json

--- response: 404 in 177 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:07 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361947"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=s%2FtenOwwZVjZ0yb6oDR88pen56TS9rUx%2Bd6R495d7xA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361947"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
