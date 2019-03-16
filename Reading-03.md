+ Async

- Asynchronous programming is the management of information and event loops in a non-linear manner.

- What this means is that when making a simple app that is compiled and run, it is possible to just execute the code in order. Complexity gets added when an app has to make http requests to third party APIs, or certain information must be obtained before the app can continue.

- An example of async gone wrong was the initial MVP for a project team I was on, using the yelp API to find restaurants. The calls were not made async, in that there was no awaiting or promise management, resulting in the app sometimes working and sometimes not. The issue that was identified was that the app was working when the API calls just "happened" to execute in order, and breaking when they got out of sync.

- JS gives us the ability to handle cases like this through asynchronous programming, which boils down to a series of syntax commands with built in information management. Things like callback functions, promises, chaining .next() to manage the order function calls are made, etc.