+ Authorization:

- Using HTTP requests to verify that the user requesting the info is who they say they are. This can control what parts of a site or what functionality a user is allowed to access. Such as a website difference between users and admins.

- We commonly use authorization all the time, such as logging into Slack and Canvas, using an email/username and password.

- With things like OAUTH, we can incorporate third party logins in our application. For example, instead of a user needing to create a unique identity and password, we can allow creation of a user account on an application we build by letting them provide credentials from their Facebook, Google, Microsoft, whatever account.

- JSON web tokens are a streamlined way to handle authorization, being more compact and hence lightweight vis-a-vis other methods.

- Various methods are used for persistent authorization credential storage. One of the most widely used is hashing algorithms and salting. This is the process where a username, password, or both, are filtered through various algorithms into a complex string. The idea is that if a hacker was to get ahold of the information in the database, they would need to try billions or trillions of guess combinations to successfully match a username and password. 