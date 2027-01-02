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
| 1 | `POST /booking` | 200 | 189 | `qa-7ae184ca-88fe-4529-afe8-1af4c7e76ddc` |
| 2 | `PUT /booking/{id}` | 200 | 195 | `qa-8fc69939-0f2c-46c7-8e1b-5d44f67961a4` |
| 3 | `DELETE /booking/{id}` | 201 | 190 | `qa-a773f2ba-5e57-4bc0-93b0-7095346d2481` |
| 4 | `GET /booking/{id}` | 404 | 194 | `qa-97737446-b638-42ec-bc14-817632caa210` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-7ae184ca-88fe-4529-afe8-1af4c7e76ddc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ae184ca-88fe-4529-afe8-1af4c7e76ddc
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-7246facd","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}

--- response: 200 in 189 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:19 GMT
Etag: W/"cd-r66cTnpm5aBZQtwisMm2xtC/Z30"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537459"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537459"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1764,"booking":{"firstname":"QA","lastname":"Guest-7246facd","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/1764
correlation: qa-8fc69939-0f2c-46c7-8e1b-5d44f67961a4

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-8fc69939-0f2c-46c7-8e1b-5d44f67961a4
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-1eebec27","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}

--- response: 200 in 195 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:19 GMT
Etag: W/"b3-Ux3VkbDWQzou51RXMuK1owGut6c"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537459"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537459"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-1eebec27","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/1764
correlation: qa-a773f2ba-5e57-4bc0-93b0-7095346d2481

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-a773f2ba-5e57-4bc0-93b0-7095346d2481
Content-Type: application/json

--- response: 201 in 190 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:19 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537459"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=zG6vjyEOvSma%2Bf22YanbW5%2B7hotl2HNsb08aBbJ7a3k%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537459"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/1764
correlation: qa-97737446-b638-42ec-bc14-817632caa210

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97737446-b638-42ec-bc14-817632caa210
Content-Type: application/json

--- response: 404 in 194 ms ---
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
