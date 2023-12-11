## Mock Matching Approach

This is a short overview on the approach taken to perform the mock response matching in this library.

Upon receiving a request, the library will attempt to match the inbound request with a response using the following steps:

1. Inspect all of the requests in the mocked collection and filter based on the inbound request method and path.
2. Iterate through all of the matched requests and perform the following steps:
  2.1. If no responses - skip.
  2.2. Check to see if one of the `x-postman` headers is used. If so, return.
  2.3. Check to see if the `x-postman` header to match payload is used and the request is POST, PUT, or PATCH. Iterate the responses and if we find a match, return.
  2.4. Iterate the responses and give a point to each response if the path matches, if the query parameters match and if the headers match.
  2.5. Return the response with the highest score.
3. Replace any variables (faker.js or from the request data) in the best matched response.
4. Send the response back to the client.

In the event no response is found, return a 404 not found. 

## Potential Improvements

### Use Postman's Mock Matching Algorithm

The mock matching algorithm could be improved to use Postman's supplied approach - https://learning.postman.com/docs/designing-and-developing-your-api/mocking-data/matching-algorithm/

This would make the local mock server behavior align exactly to how Postman works, providing an all round better experience.

### Reduce duplication of loops

There are several places in the tool that iterate the same data set multiple times. For smaller collections this doesn't matter so much but as the collection gets larger this could impact performance.

Removing duplication of loops will help ensure that the application remains performant.