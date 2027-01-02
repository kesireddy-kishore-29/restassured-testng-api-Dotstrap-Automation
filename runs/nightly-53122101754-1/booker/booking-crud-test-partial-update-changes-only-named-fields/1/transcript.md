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
| 1 | `POST /booking` | 200 | 107 | `qa-876fe725-40ab-4568-a7ab-73b781ec4365` |
| 2 | `PATCH /booking/{id}` | 200 | 118 | `qa-efd81fc0-a9c8-4fc3-964e-841b0ec84180` |
| 3 | `DELETE /booking/{id}` | 201 | 121 | `qa-f1dd78e6-9256-429b-9f9a-100ebe7add48` |
| 4 | `GET /booking/{id}` | 404 | 98 | `qa-074a8c37-74dd-46d5-9ee8-9b7af646dd1d` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-876fe725-40ab-4568-a7ab-73b781ec4365

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-876fe725-40ab-4568-a7ab-73b781ec4365
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-b1a9150b","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}

--- response: 200 in 107 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:05 GMT
Etag: W/"d0-xmg8KcbqeIDww5qq+GYcFt69AQY"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797305"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797305"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2142,"booking":{"firstname":"Linus","lastname":"Guest-b1a9150b","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/2142
correlation: qa-efd81fc0-a9c8-4fc3-964e-841b0ec84180

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-efd81fc0-a9c8-4fc3-964e-841b0ec84180
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 118 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:05 GMT
Etag: W/"b3-tNzlfyv2jfHiPAfmuICsHInK1hU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797305"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797305"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-b1a9150b","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/2142
correlation: qa-f1dd78e6-9256-429b-9f9a-100ebe7add48

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-f1dd78e6-9256-429b-9f9a-100ebe7add48
Content-Type: application/json

--- response: 201 in 121 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:05 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797305"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797305"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/2142
correlation: qa-074a8c37-74dd-46d5-9ee8-9b7af646dd1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-074a8c37-74dd-46d5-9ee8-9b7af646dd1d
Content-Type: application/json

--- response: 404 in 98 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:05 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797305"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797305"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
