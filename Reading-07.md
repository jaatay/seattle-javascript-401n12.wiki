+Express Middleware

The topic covered middleware, and in particular express. Middleware exists in between the request and response cycle in the WRRC. The essential functions are to route requests from the user to the server, and handle the results of the request from the server back to the user, displaying whatever information is necessary.

Express is a routing and middleware framework. According to the readings the primary roles of middleware are:

-Execute any code.
-Make changes to the request and the response objects.
-End the request-response cycle.
-Call the next middleware function in the stack. 

Middleware can also help manage the synchronicity of calls, through the use of the next() function. Middleware is essentially like a switchboard operator, not responsible for initiating or receiving calls, but for managing the routing.