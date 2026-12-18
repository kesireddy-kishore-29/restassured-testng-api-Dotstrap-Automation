# Transcript: A full update with a token replaces the booking

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#fullUpdateWithATokenReplacesTheBooking` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 37 | `qa-c3254b2e-2e31-4a01-8c20-f7f6d0ec9cc6` |
| 2 | `PUT /booking/{id}` | 200 | 35 | `qa-f26e04d2-14c0-44d6-a393-fa0a26ff9f04` |
| 3 | `DELETE /booking/{id}` | 201 | 37 | `qa-12c3251f-20cb-4cbc-aafd-3547bfe4c00d` |
| 4 | `GET /booking/{id}` | 404 | 34 | `qa-99baf297-1d21-4c2d-8bd2-839c5307d70b` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-c3254b2e-2e31-4a01-8c20-f7f6d0ec9cc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3254b2e-2e31-4a01-8c20-f7f6d0ec9cc6
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-50a35d87","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}

--- response: 200 in 37 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"cd-mJ/7ovCHtAvJPe1Bpc9NPkJs8DQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1141,"booking":{"firstname":"QA","lastname":"Guest-50a35d87","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/1141
correlation: qa-f26e04d2-14c0-44d6-a393-fa0a26ff9f04

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-f26e04d2-14c0-44d6-a393-fa0a26ff9f04
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-19532e68","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}

--- response: 200 in 35 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"b3-OfojGyJqfUUkCfXJ+/XyjhxXA0E"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-19532e68","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/1141
correlation: qa-12c3251f-20cb-4cbc-aafd-3547bfe4c00d

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-12c3251f-20cb-4cbc-aafd-3547bfe4c00d
Content-Type: application/json

--- response: 201 in 37 ms ---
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

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/1141
correlation: qa-99baf297-1d21-4c2d-8bd2-839c5307d70b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99baf297-1d21-4c2d-8bd2-839c5307d70b
Content-Type: application/json

--- response: 404 in 34 ms ---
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
