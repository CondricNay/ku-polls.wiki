## Goal:

Achieve an enhanced web application that builds upon the functionalities from Iteration 1.

## Milestone:
The application should incorporate poll end dates, preventing voting after the end date.
Enhanced navigation capabilities should be implemented, allowing visitors to easily return to the polls list or view results without voting.
Formatting improvements should be made to both the poll detail and poll results pages.
Unit tests should be automated and executed regularly to ensure code reliability.
Code coverage metrics should be automatically generated and tracked to evaluate test coverage.

## Features:
Polls will now have end dates, preventing voting once the end date has passed.
Poll questions will include methods for checking if they are published and if voting is allowed, accompanied by unit tests.
Navigation within the application will be improved to facilitate easy access to the polls list and results pages.
The polls index page should provide direct links to the poll results.
Formatting enhancements will be applied to the poll detail and results pages for better user experience.
Unpublished poll URLs will redirect visitors to the polls list page to maintain security.
Sensitive configuration data will be separated from the codebase.
Automated unit tests will be set up to run regularly, ensuring the reliability of the application.
Automatic code coverage analysis will be implemented to measure the effectiveness of unit test coverage.

## Acceptance Criteria:
Visitors can no longer vote on polls once the end date has passed.
Poll questions correctly display their publication status and whether voting is permitted, verified through unit tests.
Improved navigation allows visitors to easily navigate to the polls list and results pages from any screen.
The polls index page provides direct links to view poll results.
The formatting of poll detail and results pages is noticeably improved for better readability.
Visitors entering the URL of an unpublished poll are redirected to the polls list.
Sensitive configuration data is securely separated from the code.
Unit tests are automated and run automatically.
Code coverage reports are generated and used to assess test coverage.