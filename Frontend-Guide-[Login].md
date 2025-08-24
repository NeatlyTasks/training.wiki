## Table of Contents

- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Key Functionalities](#key-functionalities)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes

The following summarizes the last 3 commits that modified files related to the Login feature, focusing on changes that impact user experience. Changes are presented in reverse chronological order.

- **August 03, 2025**:
  - Fixed an issue that could cause login failures, improving reliability when entering credentials.
  - Resolved a potential error in household data fetching after login, ensuring a smoother transition to the main application.

- **August 01, 2025**:
  - Corrected an API endpoint issue that may have prevented successful logins in certain cases.
  - Updated navigation and component names in the app, which could affect how users access features after logging in, such as household management.

- **July 28, 2025**:
  - **Breaking Change:** Changed the default redirect destination after a successful login from the account page to the profile page. Users may need to adjust their expectations or navigate manually to access previously default locations.
  - Note: This summary focuses on user-facing impacts; no recent changes directly affected core login inputs or error messages beyond these updates.

## Overview

The Login feature enables users to securely access their Neatly account by providing their username and password. This ensures that personal data and household information are protected, allowing for a personalized experience within the application. By logging in, users can access various features tailored to their account, such as managing tasks and profiles.

Prerequisites include having a registered account; new users can create one via the registration link on the login page. This feature integrates with other parts of the app, such as the [Member Feature Guide](Frontend-Guide-[Member]) for profile management and household-related functionalities.

## Key Functionalities

### 1. Logging In

This functionality allows users to authenticate and gain access to their account. It involves entering credentials and submitting them for verification.

- **Description**: Users provide their username and password to log in. Upon successful authentication, they are redirected to a default or previously intended page.
- **Step-by-step instructions**:
  1. Navigate to the login page, typically accessible via a "Login" link in the navigation bar or directly at the /login URL.
  2. Enter your username in the provided text field.
  3. Enter your password in the password field (input is masked for security).
  4. Click the "Login" button to submit the form.
- **Inputs required**: Username (text) and password (text, hidden).
- **Expected outcomes**: If credentials are correct, users are redirected to their profile or the page they were attempting to access. A loading indicator appears during the authentication process.
- **Specific requirements**: An active internet connection is needed, and users must have a valid account.

**Caption: Flowchart illustrating the login process.**

```mermaid
graph LR
    A[Start: Access Login Page] --> B{Enter Username?}
    B -- Yes --> C{Enter Password?}
    C -- Yes --> D[Submit Form]
    D --> E{Authentication Successful?}
    E -- Yes --> F[Redirect to Profile or Intended Page]
    E -- No --> G[Display Error Message]
    F --> H[End]
    G --> H[End]
    B -- No --> G
    C -- No --> G
```

## Error Handling

Users may encounter errors during the login process due to various issues. Below are common errors and troubleshooting steps:

- **Invalid username or password**: This occurs when the provided credentials do not match the account records.
  - **Troubleshooting**: Double-check the username and password for typos. If forgotten, use the "Forgot Password" option if available, or contact support to reset credentials.
  
- **Missing required fields**: An error may appear if either the username or password is not entered.
  - **Troubleshooting**: Ensure both fields are filled before submitting. The form includes required attributes to indicate mandatory inputs.
  
- **Login failed due to connection issues**: This can happen if there is a network problem or server unavailability.
  - **Troubleshooting**: Verify your internet connection and try again later. If the issue persists, check for any service announcements or try accessing the app from a different device.

## Tips and Tricks

- Use a strong, unique password for your account to enhance security and reduce the risk of unauthorized access.
- If you frequently access the app, consider bookmarking the login page for quicker navigation.
- New users should utilize the registration link on the login page to create an account, ensuring they can start using all features immediately after setup.
- For forgotten credentials, refer to any password recovery options or contact the support team through the app's help section.