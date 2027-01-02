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
| 1 | `POST /booking` | 200 | 198 | `qa-42adb6ee-3929-4c98-9232-f1882cb0f363` |
| 2 | `DELETE /booking/{id}` | 201 | 189 | `qa-3802b237-199f-4a68-acf2-ff4aaa9b62b8` |
| 3 | `GET /booking/{id}` | 404 | 190 | `qa-c93693f1-cc8c-4872-8e21-eaab0c71c68e` |
| 4 | `GET /booking/{id}` | 404 | 188 | `qa-1a3261b5-25b1-47f6-9181-c4bd5ac3005d` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-42adb6ee-3929-4c98-9232-f1882cb0f363

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42adb6ee-3929-4c98-9232-f1882cb0f363
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-71c94d93","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}

--- response: 200 in 198 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:18 GMT
Etag: W/"cd-i/1B2EQn2BBm5gMfTiH461J4LZI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537458"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537458"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1760,"booking":{"firstname":"QA","lastname":"Guest-71c94d93","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/1760
correlation: qa-3802b237-199f-4a68-acf2-ff4aaa9b62b8

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-3802b237-199f-4a68-acf2-ff4aaa9b62b8
Content-Type: application/json

--- response: 201 in 189 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:18 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537458"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537458"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/1760
correlation: qa-c93693f1-cc8c-4872-8e21-eaab0c71c68e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c93693f1-cc8c-4872-8e21-eaab0c71c68e
Content-Type: application/json

--- response: 404 in 190 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:19 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537459"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537459"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/1760
correlation: qa-1a3261b5-25b1-47f6-9181-c4bd5ac3005d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a3261b5-25b1-47f6-9181-c4bd5ac3005d
Content-Type: application/json

--- response: 404 in 188 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:19 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537459"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537459"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
