[**Libr-1**](https://github.com/isd-soft/libr/issues/22) As a person,I want to register as a user ,so that I could use the system.
1.  The form of registration should ask:
* Email
* First name
* Last name 
* Age
* Phone number
* Password
* Confirmation of password

2. After a successful registration the user is redirected to the main page.
3. All the registered users belong to the 'User' group

[**Libr-2**](https://github.com/isd-soft/libr/issues/21) As a person ,I want to login ,so that I could use the system.
1.  I can login by providing my email and password.

[**Libr-3**](https://github.com/isd-soft/libr/issues/20) As a user, I want to request a book. Status - SUBMITTED
 1. There should be a form that would allow register/request a book.
 2. The form should ask for the following information: 
*   Book's title;
 *With Google APIs should fetch the book information and provide a dropdown containing info:title, authors, publisher, published date, description, industry identifiers, pages, categories, average rating, ratings count, maturity rating, image  links, language, preview link.
 *   Optionally: Book's author;
c. If google could not fetch it provides a way to enter all the information manually.

[**Libr-4**](https://github.com/isd-soft/libr/issues/19) As an admin, I should be able to review a requested book (Status - SUBMITTED) and decide on the next status : REJECTED or APPROVED

[**Libr-5**](https://github.com/isd-soft/libr/issues/18) As an admin, I should be able to put an approved book (Status - SUBMITTED) in ORDERED status if that is the case and the book is being ordered online.

[**Libr-6**](https://github.com/isd-soft/libr/issues/17) As an admin, I should be able to put an ordered book (Status - ORDERED) in IN_LIBRARY status if the book is ready to be used in the company.

[**Libr-7**](https://github.com/isd-soft/libr/issues/16) As an admin, after putting an ordered book( Status - ORDERED) in IN_LIBRARY status an email should be sent to all the upvoters and the person that proposed the book.

[**Libr-8**](https://github.com/isd-soft/libr/issues/15) User should be able to request a book from the library to be read by user,book will get to status REQUESTED

[**Libr-9**](https://github.com/isd-soft/libr/issues/14) As an admin, I want to have some notifications in the application as well via the email about a requested book to be borrowed by someone.

[**Libr-10**](https://github.com/isd-soft/libr/issues/13) As an admin, I want to have a small view with requested books similar to Libr-15

[**Libr-11**](https://github.com/isd-soft/libr/issues/12) As an admin, I should be able to approve a request of user’s book from the library book will get to status IN_USE.

[**Libr-12** ](https://github.com/isd-soft/libr/issues/11)As an user, I want  to be able to share my thoughts about a book and view other’s comments, so I want to be able to comment.

[**Libr-13**](https://github.com/isd-soft/libr/issues/10) As a user, I want to see my profile and all requested books. 
1. The overview that displays the books has a filter (search bar) that allows filtering them by status and all the other descriptive fields.
2. When opening a book< I can see all its details and the feedback/comments.
3. The section that displays the feedback/comments , shows the name of the person who has left the feedback/comments.

[**Libr-14**](https://github.com/isd-soft/libr/issues/9) As a user, I want to change my password, so that I could use another one.
 
[**Libr-15**](https://github.com/isd-soft/libr/issues/8) As a user, I want to be able to see the full list of books in the company.
1. There should be a list of all books with a detailed description.
2. The list should be accompanied by statuses.
3. There may be a "number of free books" beside the list, so that the user knows beforehand how many books are free for him to borrow.

[**Libr-16**](https://github.com/isd-soft/libr/issues/23) As a user, I want to have a nice formatted line feed with all the recent books ordered by the number of votes.
1. There should be a filter option by the category.
2. There should be a sorting option by the number of votes/date modified/status and other options asc/desc.
3. Clicking on a book will provide detailed information.

[**Libr-17**](https://github.com/isd-soft/libr/issues/24) As a user, I want to be able to upvote/downvote a book (see reddit posts for an example).
1.  Optionally ability to react to a book in a Facebook-style would be a plus.

[**Libr-18**](https://github.com/isd-soft/libr/issues/25) As a user, I should be notified via email when the book that I borrowed stayed with me for more than 1 month.

[**Libr-19**](https://github.com/isd-soft/libr/issues/26) As an admin, I should be notified via email when a user is keeping a book for more than 1 month.

[**Libr-20**](https://github.com/isd-soft/libr/issues/27) As an admin, I should be able to trigger the alert notifications manually from the users' overview.

[**Libr-21**](https://github.com/isd-soft/libr/issues/28) As a system administrator, I want CRUD operations on users, so that I could manage them.
1. I can view users.
2. I can add a user.
3. I can edit a user.
4. I can delete a user.
5. I can change the group a user belongs to: 'User' or 'Administrator'.

[**Libr-22**](https://github.com/isd-soft/libr/issues/29) As an admin, I want CRUD operations on books, so that I could manage them.
1. I can view/filter/categorize books.
2. I can view the date when a book has been submitted/rejected/approved/requested/ordered/in_library/in_use.
3. I can add a book.
4. I can edit any book.
5. I can delete any book.

[**Libr-23**](https://github.com/isd-soft/libr/issues/30) As an admin, I want to have a dashboard with statistics about books. The number of books requested per month, most read books by category, statistics per day, per category, per votes, etc.
Feel free to add as many graphs as you wish, the more the better.








