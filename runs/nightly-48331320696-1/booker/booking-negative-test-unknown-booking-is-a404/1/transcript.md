# Transcript: An unknown booking is a 404

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#unknownBookingIsA404` |
| Features | FEAT-NEG-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `GET /booking/{id}` | 404 | 689 | `qa-a6e8537a-e1f3-4f19-a715-d25e9a160cca` |

## 1. GET /booking/{id}

```text
#1 GET https://restful-booker.herokuapp.com/booking/999999999
correlation: qa-a6e8537a-e1f3-4f19-a715-d25e9a160cca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6e8537a-e1f3-4f19-a715-d25e9a160cca
Content-Type: application/json

--- response: 404 in 689 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:29 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=SVupgJZt5lVnKQVqjKmNaa9ednFquY69b1BPaCRtGGg%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828609"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=SVupgJZt5lVnKQVqjKmNaa9ednFquY69b1BPaCRtGGg%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828609"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
