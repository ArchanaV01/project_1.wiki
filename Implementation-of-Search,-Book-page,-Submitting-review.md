## Search:
## Book page:
When the user clicks on the link (book) that has been displayed on the search results page, it directs (routes) to the **/book_page** @app.route and then the book_page method executes. The tasks to be done as part of that are:
1. Fetch the ISBN number from the link clicked (book).
1. Search for that book details from the database by issuing a query (ISBN) .
1. Display the book_page.html by rendering it with the details from above.
## Submitting review:
