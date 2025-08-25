# Usage
## 1. Add New Book

Actors: Librarian

Preconditions: Librarian is authenticated and has access to the book management module.

Postconditions: New book is added to the library database.

Description: Librarian enters book details (title, author, ISBN, category), and the system saves it to the catalog.

##  2. Update Book Information

Actors: Librarian

Preconditions: Book exists in the system. Librarian is logged in.

Postconditions: Book record is updated with new information.

Description: Librarian modifies existing book details such as category or title.

## 3. Delete Book Record

Actors: Librarian

Preconditions: Book exists and is not currently borrowed.

Postconditions: Book is removed from the system catalog.

Description: Librarian deletes book entry from the library database.

## 4. Search for Book

Actors: Student, Librarian

Preconditions: User is logged in.

Postconditions: List of matching books is displayed.

Description: User searches using title, author, or genre; system shows results with availability status.

## 5. Register User

Actors: Librarian, Admin

Preconditions: User is not yet registered in the system.

Postconditions: New user account is created with appropriate role.

Description: Librarian or Admin inputs personal details, and the system assigns a student, librarian, or admin role.

## 6. Update or Deactivate User

Actors: Admin

Preconditions: User exists in the system.

Postconditions: User data is updated or account is deactivated.

Description: Admin can edit user information or deactivate inactive users.

## 7. Assign User Roles

Actors: Admin

Preconditions: User account must already exist.

Postconditions: Role is assigned and access control updated.

Description: Admin assigns roles like student, librarian, or admin to control access rights.

## 8. Issue Book

Actors: Librarian

Preconditions: Book is available; user has not exceeded borrow limit.

Postconditions: Book is marked as issued and due date is set.

Description: Librarian issues book to a student and updates system records.

## 9. Return Book

Actors: Librarian, Student

Preconditions: Book was issued previously.

Postconditions: Book status is updated to available. Fines (if any) are calculated.

Description: Librarian accepts returned book and updates borrowing history and fine records.

## 10. Calculate Overdue Fine

Actors: System (automated), Librarian

Preconditions: Book is returned after due date.

Postconditions: Fine amount is added to user account.

Description: System calculates fine based on number of overdue days and notifies librarian/user.

## 11. Notify Due Date

Actors: System (automated)

Preconditions: Due date is approaching.

Postconditions: Notification is sent to user.

Description: System automatically alerts students before due dates via email/notification.

## 12. Generate Reports

Actors: Librarian, Admin

Preconditions: System has sufficient transaction data.

Postconditions: Report is displayed/downloaded.

Description: User selects report type (e.g., most borrowed books, late returns), and system generates report.

## 13. Authenticate User

Actors: All (Student, Librarian, Admin)

Preconditions: User has login credentials.

Postconditions: Access is granted based on user role.

Description: Users log in with ID and password; system authenticates and redirects them accordingly.

## 14. Access Control

Actors: System

Preconditions: User is authenticated.

Postconditions: Access is limited to role-based features.

Description: System ensures students can only view/search, librarians can manage books, admins can manage users.

## 15. View Borrowing History

Actors: Student, Librarian

Preconditions: User is authenticated.

Postconditions: List of past and current borrowings is shown.

Description: System shows borrowing history for students and allows librarians to access global borrowing records.

## 16. Backup and Recovery

Actors: System, Admin

Preconditions: System is running; backup policy is defined.

Postconditions: Data is backed up or restored successfully.

Description: System performs automated or manual backups; admins can trigger recovery when needed.

## 17. Monitor System Logs

Actors: Admin

Preconditions: Admin is logged in.

Postconditions: Log information is displayed.

Description: Admin views logs of system activity (e.g., login attempts, system errors).