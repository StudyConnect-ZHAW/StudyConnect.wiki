# Scrum Calendar

As of 04.04.2025

![Calendar](https://github.com/StudyConnect-ZHAW/StudyConnect/blob/90fe867e9405d36dcac9f5c8f8e67497e05b1631/image/Sprint%20Schedule.png)

# Definition of Done

The Definition of Done is a shared quality standard used by the team to determine whether a user story or task is truly complete. It must be defined by the Scrum team while involving the product owner before every sprint and adapted sprint by sprint.

This Definition of Done checklist is defined as a PR template in both the frontend and backend repositories, ensuring it is reviewed and verified with every pull request.

## Checklist on PR-Opening

- All related issue acceptance criteria are fulfilled
- New code has been sufficiently tested
- All old and new tests pass successfully
- Build Process up to date and working
- Coding standards are followed
- Code has been sufficiently documented with comments
- Code has been reviewed for clarity, readability, and maintainability
- Refactoring is done (if needed)
- Related Documentation (README/API/UX/ARC42) updated
- Related non-linked issues are updated
- Related issue is properly Linked (Resolves #IssueNumber)
- PR Tags & Project Information is filled out

### Backend PR-Opening specific
- Unit tests written and passing (80%+ coverage)
- Negative test cases included
- API changes are properly communicated to frontend team & documented

### Frontend PR-Opening specific
- Manual Testing was done

## Checklist for PR reviewer
- Is the new Code valid and properly documented?
- Are there valid tests for the new code?
- Does the app build & run?
- Does the Docker Container still build? (docker-compose)
- Do all Test cases pass successfully?
- Are there no major SonarQube / SonarLint warnings?
- Manual Testing was done?