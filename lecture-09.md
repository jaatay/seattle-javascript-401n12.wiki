+Unit testing clarification:
Input -> Unit to test(black box) -> Output

Unit: every unique path that a code can take

-if statements
-return statements
-break/continue
-goto
-asynchronous processing (callbacks, promises, await)

+API unit testing
Black box -> API -> Unit -> Output
Http Requests (Method, route, body) -> API -> Expected output (http response(status code, body))

+Database unit testing
Input -> object  -> Output (object keys)

save{} -> Model -> saved object
-is the saved object value equal to the input value

+Code review:
