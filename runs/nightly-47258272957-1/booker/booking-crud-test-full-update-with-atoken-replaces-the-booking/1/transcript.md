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
| 1 | `POST /booking` | 200 | 113 | `qa-00eed38b-f9e9-4335-9f25-e86baf9f6921` |
| 2 | `PUT /booking/{id}` | 200 | 113 | `qa-8d6d89ba-c1cc-46bd-9415-70f57b9ce724` |
| 3 | `DELETE /booking/{id}` | 201 | 112 | `qa-6f268aea-1fdb-4748-a3e5-6c5f1879946d` |
| 4 | `GET /booking/{id}` | 404 | 114 | `qa-5cdcfab6-13eb-4d3b-b538-0dc407708ac5` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-00eed38b-f9e9-4335-9f25-e86baf9f6921

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00eed38b-f9e9-4335-9f25-e86baf9f6921
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-a559793d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Breakfast"}

--- response: 200 in 113 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:48 GMT
Etag: W/"cd-TfuxLxC92wCC2ZdBa5w91D/iT2g"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354388"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354388"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4621,"booking":{"firstname":"QA","lastname":"Guest-a559793d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4621
correlation: qa-8d6d89ba-c1cc-46bd-9415-70f57b9ce724

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-8d6d89ba-c1cc-46bd-9415-70f57b9ce724
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-08af2a67","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Breakfast"}

--- response: 200 in 113 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:48 GMT
Etag: W/"b3-NLF2X0P5VJbY9Z5jfOzYBH1Xolg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354388"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354388"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-08af2a67","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/4621
correlation: qa-6f268aea-1fdb-4748-a3e5-6c5f1879946d

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-6f268aea-1fdb-4748-a3e5-6c5f1879946d
Content-Type: application/json

--- response: 201 in 112 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:49 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=uIiPy5erAv%2FfWMD1fKo4509nB%2FitKtfkNj%2FHIDoVtJI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354389"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=uIiPy5erAv%2FfWMD1fKo4509nB%2FitKtfkNj%2FHIDoVtJI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354389"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4621
correlation: qa-5cdcfab6-13eb-4d3b-b538-0dc407708ac5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cdcfab6-13eb-4d3b-b538-0dc407708ac5
Content-Type: application/json

--- response: 404 in 114 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:49 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=uIiPy5erAv%2FfWMD1fKo4509nB%2FitKtfkNj%2FHIDoVtJI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354389"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=uIiPy5erAv%2FfWMD1fKo4509nB%2FitKtfkNj%2FHIDoVtJI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354389"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
