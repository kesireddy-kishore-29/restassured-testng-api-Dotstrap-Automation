# Transcript: An update without a valid token is refused and changes nothing [Optional.empty]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[0]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 670 | `qa-1d671612-93a3-48a2-8bb4-d9f42f46f890` |
| 2 | `PUT /booking/{id}` | 403 | 181 | `qa-e2b5557b-3a49-4489-8faa-5ea3b413e1e0` |
| 3 | `GET /booking/{id}` | 200 | 185 | `qa-5cc21f4c-8abb-4922-9a5b-4d40a5059015` |
| 4 | `POST /auth` | 200 | 184 | `qa-a3587214-6b70-4656-9a95-0e2e14becedd` |
| 5 | `DELETE /booking/{id}` | 201 | 182 | `qa-a196c8df-1be1-48ab-bc60-b5ba9a620f92` |
| 6 | `GET /booking/{id}` | 404 | 180 | `qa-c28425b5-a2bb-4f07-9a97-9ad2f036057c` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-1d671612-93a3-48a2-8bb4-d9f42f46f890

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d671612-93a3-48a2-8bb4-d9f42f46f890
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-7b058c09","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}

--- response: 200 in 670 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:05 GMT
Etag: W/"cf-thd5UKmSmDWplh9OpPQ2E6pxgF4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=PndsA0VfpJIi6bOCyhFEmvNHO7IbX0%2FPhV4gTp6Loko%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361945"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=PndsA0VfpJIi6bOCyhFEmvNHO7IbX0%2FPhV4gTp6Loko%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361945"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4185,"booking":{"firstname":"Keep","lastname":"Guest-7b058c09","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4185
correlation: qa-e2b5557b-3a49-4489-8faa-5ea3b413e1e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2b5557b-3a49-4489-8faa-5ea3b413e1e0
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-e58d170d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}

--- response: 403 in 181 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:05 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=PndsA0VfpJIi6bOCyhFEmvNHO7IbX0%2FPhV4gTp6Loko%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361945"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=PndsA0VfpJIi6bOCyhFEmvNHO7IbX0%2FPhV4gTp6Loko%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361945"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4185
correlation: qa-5cc21f4c-8abb-4922-9a5b-4d40a5059015

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cc21f4c-8abb-4922-9a5b-4d40a5059015
Content-Type: application/json

--- response: 200 in 185 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:06 GMT
Etag: W/"b2-ormI9N32gtsGlZ6d1kDjnQd2Iqw"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=LzWuMRnfuBunl18kLCJdnzka0yeTNv8k6qxmW9Y7zyo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361946"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=LzWuMRnfuBunl18kLCJdnzka0yeTNv8k6qxmW9Y7zyo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361946"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-7b058c09","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-26","checkout":"2027-01-29"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-a3587214-6b70-4656-9a95-0e2e14becedd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3587214-6b70-4656-9a95-0e2e14becedd
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 184 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:06 GMT
Etag: W/"1b-aGBl4+YGFCDeGZHCd9rxTWF5Sz8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=LzWuMRnfuBunl18kLCJdnzka0yeTNv8k6qxmW9Y7zyo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361946"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=LzWuMRnfuBunl18kLCJdnzka0yeTNv8k6qxmW9Y7zyo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361946"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/4185
correlation: qa-a196c8df-1be1-48ab-bc60-b5ba9a620f92

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-a196c8df-1be1-48ab-bc60-b5ba9a620f92
Content-Type: application/json

--- response: 201 in 182 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sun, 27 Dec 2026 08:59:06 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=LzWuMRnfuBunl18kLCJdnzka0yeTNv8k6qxmW9Y7zyo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798361946"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=LzWuMRnfuBunl18kLCJdnzka0yeTNv8k6qxmW9Y7zyo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798361946"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/4185
correlation: qa-c28425b5-a2bb-4f07-9a97-9ad2f036057c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c28425b5-a2bb-4f07-9a97-9ad2f036057c
Content-Type: application/json

--- response: 404 in 180 ms ---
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
