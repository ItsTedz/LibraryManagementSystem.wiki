Issues Encountered

1. Git Repository Setup

During the initial Git setup, a repository ownership warning appeared because the project was stored on a university network drive.

This was resolved by adding the project directory to Git's safe directory configuration.

2. GitHub Wiki Access

The Wiki tab was initially unavailable because Wikis were not enabled in the repository settings.

This was resolved by enabling Wikis through the GitHub repository settings.

3. Preserving Borrowing History

The system does not allow a book with existing borrowing records to be deleted.

This is because the database uses a foreign key relationship between books and loans. Preserving these records helps maintain the borrowing history and data integrity.

4. Binary Search Integration

Binary Search was implemented and tested separately but was not connected to the graphical interface. The system uses Linear Search for its normal title and author searches.