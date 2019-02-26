- review Kth from end solutions
- Big O - ignore input space for space consideration
- Intro to Big Theta
- Intro to middleware functions
- writing code that happens before .get/CRUD functions
- 3 different types of middleware: 
+globals - applied to every route. called before middleware function
+route-specific - define which route will use middleware function
+error - exception handling

- normal route = (request, response) => {}

- express route = (request, response, next) => {}

- npm i express

- using JSDoc

- concept of currying: a function that returns another function.

- testing API code: uses superagent to test API without needing API running.

- shallow copy concept

- unit testing vs integration testing: unit testing involves fake version, integration uses live


