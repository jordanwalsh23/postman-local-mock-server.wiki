Below are some metrics gained through executing simple performance tests to validate how this project handles load.

## Test Setup

### Load Profile

* 500 Virtual Users
* 60s Ramp Period
* 5 minute test duration

### Collection Under Test

Simple collection with 2 requests:
1. A GET request with a JSON response, and
2. A POST request with a JSON response

### Server Specs

This test was run on an Amazon t2.2xlarge server (8 CPU, 32 Gb RAM). 

## v2.0.0 Results (executed 07-2024)

Overall the system exceeded expectations with an average of 2,177 transactions per/second for each endpoint.

<img width="1444" alt="image" src="https://github.com/jordanwalsh23/postman-local-mock-server/assets/1388936/0445c016-d9d6-4571-acff-61142795a677">

### Transactions Per Second

<img width="1443" alt="image" src="https://github.com/jordanwalsh23/postman-local-mock-server/assets/1388936/674832a8-f1e6-4954-b872-28b6a4d2b73d">

### Response Times Breakdown

<img width="1441" alt="image" src="https://github.com/jordanwalsh23/postman-local-mock-server/assets/1388936/8af19ee8-7007-41ff-8b2e-438052b8431f">

### Response Time vs Threads

<img width="1439" alt="image" src="https://github.com/jordanwalsh23/postman-local-mock-server/assets/1388936/d8d7ebef-086f-4955-acfc-612ff171b5f5">

## Performance Insights

V2.0.0 has significantly better performance than v1.0.0 with more than 10x improvement in TPS.

This was due to major changes in the response matching approach implemented in PR#21 and PR#23 to better match the approach in the actual Postman application.

There is now also a caching system in the tool based on apicache, however for this test approach with only 1 response per endpoint, the usage of the apicache actually decreased performance (down from 2,177 to 2,023 TPS). The caching layer will be more effective with larger numbers of responses.

## v1.0.0 Results (archive - executed in 2023)

Overall the system performed well with an average of 232 transactions per/second for each endpoint.

<img width="1523" alt="image" src="https://github.com/jordanwalsh23/postman-local-mock-server/assets/1388936/ceee8721-772b-419f-a66f-33999abc70ca">

### Transactions Per Second

<img width="1530" alt="image" src="https://github.com/jordanwalsh23/postman-local-mock-server/assets/1388936/ca88d1d0-1fe7-4c3d-bd26-191b09b134fe">

### Response Times Breakdown

<img width="1531" alt="image" src="https://github.com/jordanwalsh23/postman-local-mock-server/assets/1388936/8b2582d8-8b10-4fe2-824f-a1579e0d957c">

### Response Time vs Threads

<img width="1527" alt="image" src="https://github.com/jordanwalsh23/postman-local-mock-server/assets/1388936/666c359e-7730-46df-b30d-1d32e0aac53f">

## Insights

The Post Request uses an `x-mock-match` header that skips a large part of the request matching logic. This is clearly visible in the response-time vs threads result.

The Get request iterates through the response options to find the result. This could benefit from some kind of caching layer to improve performance, however an average of ~232 tps is acceptable from a single server.

In the event we want to get this into the 1000s of tps we would need to optimise the code to cache similar responses and return these immediately.


