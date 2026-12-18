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
| 1 | `POST /booking` | 200 | 41 | `qa-44b53479-1062-4005-b818-373d3a41b12d` |
| 2 | `PATCH /booking/{id}` | 200 | 38 | `qa-09c740da-0276-4258-bcbc-1f7ff45b72d0` |
| 3 | `DELETE /booking/{id}` | 201 | 36 | `qa-b056f564-f563-4603-9e70-1bedaf1d0ec2` |
| 4 | `GET /booking/{id}` | 404 | 34 | `qa-342a477a-8dc9-4619-a778-6f89d6806c14` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-44b53479-1062-4005-b818-373d3a41b12d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44b53479-1062-4005-b818-373d3a41b12d
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-6d16e26b","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}

--- response: 200 in 41 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"d0-HmR6P/CommhKydASL9M5DlGBhd8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1142,"booking":{"firstname":"Linus","lastname":"Guest-6d16e26b","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/1142
correlation: qa-09c740da-0276-4258-bcbc-1f7ff45b72d0

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-09c740da-0276-4258-bcbc-1f7ff45b72d0
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 38 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"b3-pPR8dPinzVBzHHyhR+osMLR0uro"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-6d16e26b","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/1142
correlation: qa-b056f564-f563-4603-9e70-1bedaf1d0ec2

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-b056f564-f563-4603-9e70-1bedaf1d0ec2
Content-Type: application/json

--- response: 201 in 36 ms ---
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
#4 GET https://restful-booker.herokuapp.com/booking/1142
correlation: qa-342a477a-8dc9-4619-a778-6f89d6806c14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-342a477a-8dc9-4619-a778-6f89d6806c14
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
