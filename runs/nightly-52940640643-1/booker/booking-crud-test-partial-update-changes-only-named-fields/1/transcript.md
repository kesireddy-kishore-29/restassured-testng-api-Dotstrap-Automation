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
| 1 | `POST /booking` | 200 | 254 | `qa-24466d07-6431-42b9-ab38-98ce6b1ff6bc` |
| 2 | `PATCH /booking/{id}` | 200 | 256 | `qa-7cde5c67-e770-4bec-9e5d-3e696fa2cf5d` |
| 3 | `DELETE /booking/{id}` | 201 | 234 | `qa-ee3da180-2a43-4ff9-9a43-92e5e593820b` |
| 4 | `GET /booking/{id}` | 404 | 252 | `qa-0b09b8c0-b147-4368-ba12-16bff942d769` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-24466d07-6431-42b9-ab38-98ce6b1ff6bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24466d07-6431-42b9-ab38-98ce6b1ff6bc
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-a190ebcf","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}

--- response: 200 in 254 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:29 GMT
Etag: W/"d0-oFOue+dvzPaY8+Gli8+y82LsSHQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709729"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709729"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2400,"booking":{"firstname":"Linus","lastname":"Guest-a190ebcf","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/2400
correlation: qa-7cde5c67-e770-4bec-9e5d-3e696fa2cf5d

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-7cde5c67-e770-4bec-9e5d-3e696fa2cf5d
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 256 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:30 GMT
Etag: W/"b3-w2H9SZ09kLWNZiFFDxGO5Dhx/uo"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=lP5pN2Ke6ga8A1T4aUZ2p2n1YiMVlHjyREvWCTCvSzI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709730"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=lP5pN2Ke6ga8A1T4aUZ2p2n1YiMVlHjyREvWCTCvSzI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709730"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-a190ebcf","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/2400
correlation: qa-ee3da180-2a43-4ff9-9a43-92e5e593820b

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-ee3da180-2a43-4ff9-9a43-92e5e593820b
Content-Type: application/json

--- response: 201 in 234 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:30 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=lP5pN2Ke6ga8A1T4aUZ2p2n1YiMVlHjyREvWCTCvSzI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709730"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=lP5pN2Ke6ga8A1T4aUZ2p2n1YiMVlHjyREvWCTCvSzI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709730"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/2400
correlation: qa-0b09b8c0-b147-4368-ba12-16bff942d769

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b09b8c0-b147-4368-ba12-16bff942d769
Content-Type: application/json

--- response: 404 in 252 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:30 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=lP5pN2Ke6ga8A1T4aUZ2p2n1YiMVlHjyREvWCTCvSzI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709730"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=lP5pN2Ke6ga8A1T4aUZ2p2n1YiMVlHjyREvWCTCvSzI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709730"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
