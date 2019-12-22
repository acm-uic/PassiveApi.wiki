1. User fills a form. Server receives post request with form data.
2. User application gets sent to approval queue. Saved in a database.
3. An admin will accept / reject the application.
  a. On accept, trigger member creation process
  b. On reject, send failure message.