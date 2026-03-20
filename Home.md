Updated Ver!

# CW1 Smart Library Management System (SLMS)

## Requirements

Functional Requirements
The system provides the following features:

- Users can log into the system.

- Members can borrow books if they are available.

- Members can return borrowed books.

- The system tracks the number of books borrowed (maximum of 5).

- Book status is updated automatically (Available or Borrowed).

- Book details (ID, title, author, status) can be displayed.

## Non-Functional Requirements

- The system should be simple and easy to use (console-based).

- The system must enforce borrowing limits (maximum 5 books).

- The system should be efficient in updating book status.

- Data should be securely encapsulated within classes.

## Relationships:

<img width="471" height="926" alt="Screenshot 2026-03-20 022103" src="https://github.com/user-attachments/assets/7e8bd25b-2af1-4802-92a1-8948411ee682" />


## Testing

<img width="524" height="240" alt="Screenshot 2026-03-20 025419" src="https://github.com/user-attachments/assets/eb99e64e-3620-4aeb-bb3a-41ec6767dff9" />



## Pseudocode

````
1. Main Program

START

CREATE Book objects
CREATE Member object

CALL member.login()

DISPLAY options to user: Borrow book, Return book, Display book

IF user selects Borrow book
    CALL member.borrow_book(selected_book)

IF user selects Return book
    CALL member.return_book(selected_book)

END


 2. Member.borrow_book(book)

IF books_checked_out >= 5 THEN
    DISPLAY "Borrow limit reached"
    STOP

IF book.status == "Available" THEN
    CALL book.borrow_book()
    INCREMENT books_checked_out
ELSE
    DISPLAY "Book already borrowed"


3. Member.return_book(book)

IF book.status == "Borrowed" THEN
    CALL book.return_book()
    DECREMENT books_checked_out
ELSE
    DISPLAY "Book was not borrowed"


4. Book.borrow_book()

IF status == "Available" THEN
    SET status = "Borrowed"
    DISPLAY "Book borrowed successfully"
ELSE
    DISPLAY "Book is not available"


5. Book.return_book()

IF status == "Borrowed" THEN
   
 SET status = "Available"
    DISPLAY "Book returned successfully"
ELSE
    DISPLAY "Book was not borrowed"````


