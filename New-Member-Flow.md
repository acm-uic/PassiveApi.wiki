1. User fills a form. Server receives post request with form data.
2. User application gets sent to approval queue. Saved in a database.
3. An admin will accept / reject the application.
    1. On accept, trigger member creation process
    2. On reject, send failure message.