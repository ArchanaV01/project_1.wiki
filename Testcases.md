## Search
Test cases:

Positive Cases:
* ISBN and selecting ISBN in the drop-down - Single book with given ISBN should be provided
* Author name and selecting author in the drop-down - All the books having the given name as part of their author name should be displayed.
* Title of the book and selecting a title in the drop-down - All the books which have the given name as part of the title should be displayed
* Year and selecting year in drop down - All the books published in that year should be displayed.
* A word and no the drop-down option selected - All the books which have this word in any Attribute should be displayed.

Negative Cases:
* Search button without providing any word in the form - Alert message saying that the field shouldn't be empty
* Providing an attribute name and selecting another attribute in the drop-down - searching only that given in the drop-down

## Book-Page
* To check if the ISBN number we got from the link is a valid one or not.
* If yes, displays the book to the user.
* If not, say to the user that no book is available with that number.

## Review Submission
* Checking whether a person has already given review to a particular book.
* If he had already submitted a review then tell him that he had already provided a review for that particular book.
* If he is submitting the review for the first time then add his review to the data base and display the updated review page with his review at the top.
* If a user does not give any rating then the rating is displayed as 0 or else on the scale of 1 to 5 a number is selected and given as rating score.
* If a user does not give any review and click on the submit button, then he is asked to enter text in order to submit the review.