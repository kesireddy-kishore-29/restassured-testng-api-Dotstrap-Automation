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
| 1 | `POST /booking` | 200 | 198 | `qa-0c3bf888-5aea-493f-ad3a-28a753cb1f10` |
| 2 | `PUT /booking/{id}` | 403 | 199 | `qa-747f43bf-1b44-4e40-a5f0-2307a6973b17` |
| 3 | `GET /booking/{id}` | 200 | 203 | `qa-73ea0976-edb1-4f5f-a9ba-b96bc6067cc5` |
| 4 | `DELETE /booking/{id}` | 201 | 190 | `qa-ef667fde-7056-48e1-b91d-7232f109d512` |
| 5 | `GET /booking/{id}` | 404 | 195 | `qa-82413144-9010-4773-814a-139e9aa121db` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-0c3bf888-5aea-493f-ad3a-28a753cb1f10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c3bf888-5aea-493f-ad3a-28a753cb1f10
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-118db3fa","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}

--- response: 200 in 198 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:18 GMT
Etag: W/"cf-qVSNZ3iBmye5VrJFjJ1Mv/hUka0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537458"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537458"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1755,"booking":{"firstname":"Keep","lastname":"Guest-118db3fa","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/1755
correlation: qa-747f43bf-1b44-4e40-a5f0-2307a6973b17

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-747f43bf-1b44-4e40-a5f0-2307a6973b17
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-c4436a44","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}

--- response: 403 in 199 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:18 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537458"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537458"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/1755
correlation: qa-73ea0976-edb1-4f5f-a9ba-b96bc6067cc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73ea0976-edb1-4f5f-a9ba-b96bc6067cc5
Content-Type: application/json

--- response: 200 in 203 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:18 GMT
Etag: W/"b2-BTDRj3COcH6RL6WSn2jCgsp1RWs"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537458"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537458"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-118db3fa","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/1755
correlation: qa-ef667fde-7056-48e1-b91d-7232f109d512

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-ef667fde-7056-48e1-b91d-7232f109d512
Content-Type: application/json

--- response: 201 in 190 ms ---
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

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/1755
correlation: qa-82413144-9010-4773-814a-139e9aa121db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82413144-9010-4773-814a-139e9aa121db
Content-Type: application/json

--- response: 404 in 195 ms ---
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
