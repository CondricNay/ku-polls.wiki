## Goal
Develop an enhanced web application that introduces features such as setting end dates for polls, improving navigation, and implementing robust code quality measures through unit testing and code coverage analysis.

## Milestone
1. The application should incorporate poll end dates, preventing voting after the end date.
2. Enhanced navigation capabilities should be implemented, allowing visitors to easily return to the polls list or view results without voting.
3. Formatting improvements should be made to both the poll detail and poll results pages.
4. Unit tests should be automated and executed regularly to ensure code reliability.
5. Code coverage metrics should be automatically generated and tracked to evaluate test coverage.

## Features
1. Polls will now have end dates, preventing voting once the end date has passed.
2 Poll questions will include methods for checking if they are published and if voting is allowed, accompanied by unit tests.
3. Navigation within the application will be improved to facilitate easy access to the polls list and results pages.
4. The polls index page should provide direct links to the poll results.
5. Formatting enhancements will be applied to the poll detail and results pages for better user experience.
6. Unpublished poll URLs will redirect visitors to the polls list page to maintain security.
7. Sensitive configuration data will be separated from the codebase.
8. Automated unit tests will be set up to run regularly, ensuring the reliability of the application.
9. Automatic code coverage analysis will be implemented to measure the effectiveness of unit test coverage.

## Acceptance Criteria
Visitors can no longer vote on polls once the end date has passed.
Poll questions correctly display their publication status and whether voting is permitted, verified through unit tests.
Improved navigation allows visitors to easily navigate to the polls list and results pages from any screen.
The polls index page provides direct links to view poll results.
The formatting of poll detail and results pages is noticeably improved for better readability.
Visitors entering the URL of an unpublished poll are redirected to the polls list.
Sensitive configuration data is securely separated from the code.
Unit tests are automated and run automatically.
Code coverage reports are generated and used to assess test coverage.