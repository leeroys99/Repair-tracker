# Repair Tracker - Final Capstone Sprint

**Sprint completion date:** December 18, 2026

## Sprint Goal

The goal of this sprint was to complete and verify the DevOps pipeline for Repair Tracker while making sure the application continued to function correctly.

## Sprint Planning

I used GitHub Projects to organize tasks into Todo, In Progress, and Done. I prioritized the final capstone requirements over additional application features.

## Completed Work

- Verified that the Repair Tracker application runs successfully.
- Ran all 33 automated tests successfully.
- Updated GitHub Actions to run continuous integration on every push.
- Verified Docker and Docker Compose.
- Created and tested a temporary staging environment.
- Created a separate capstone branch and pull request.
- Completed a security threat model and OWASP review.
- Updated the GitHub project board.

## Challenges and Solutions

One challenge was a missing Redis dependency that prevented the automated tests from running locally. Installing the required dependencies resolved this issue.

Another challenge was incorrect indentation in the GitHub Actions workflow. After correcting the indentation, the pipeline was able to recognize the staging job.

The staging environment also experienced a connection reset during startup. Updating the retry settings allowed the application additional time to start, and the pipeline completed successfully.

## Sprint Retrospective

Reusing my existing application and previous labs helped me focus on improving the DevOps process rather than rebuilding the application. Automated testing and GitHub Actions made it easier to identify problems and verify changes.

In future projects, I would configure continuous integration and security requirements earlier in development.

## Future Improvements

- Improve password storage and secret management.
- Add stronger file upload validation.
- Implement database backups.
- Improve the mobile layout.
- Configure a permanently hosted staging environment.

## Final Release Tasks

The remaining release tasks are to merge the capstone pull request, verify image publishing, and complete the written project summary.