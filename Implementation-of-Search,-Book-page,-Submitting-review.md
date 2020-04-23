## **Search**:
As part of the search functionality the following are implemented.

_Home page:_
* Search text box
* Drop-down for mentioning the attribute to be searched for(optional)
* Search button to begin the search

_Searching:_
If an attribute is selected in the drop-down, that particular attribute is searched. Else, all the attributes are fetched based on string matching.

_Search Results:_
All the matching records are displayed in a table format with href links. On clicking the required link, user can navigate to the Book Page.

## **Book page:**
When the user clicks on the link (book) that has been displayed on the search results page, it directs (routes) to the **/book_page** @app.route and then the book_page method executes. The tasks to be done as part of that are:
1. Fetch the ISBN number from the link clicked (book).
1. Search for that book details from the database by issuing a query (ISBN) .
1. Display the book_page.html by rendering it with the details from above.
## **Submitting review:**
When the user clicks on the submit button of the review he is redirected to the same **/book_page** @app.route with his review on the top of all the reviews list. Each review consists of:
* Rating score.
* Written review if any.

As soon as a review is submitted, it is stored in a data base which consists of ISBN number of the book along with the user name of the user as the primary key. This helps us in avoiding multiple reviews from same person for one particular book.
* If a user does not give any rating then the rating is displayed as 0 or else on the scale of 1 to 5 a number is selected and given as rating score.
* If a user does not give any review and click on the submit button, then he is asked to enter text in order to submit the review.