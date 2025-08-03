## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Key Functionalities](#key-functionalities)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes the key changes to the Login feature based on the last three commits, focusing on user experience impacts such as new functionalities, UI updates, bug fixes, or behavioral changes. Changes are listed in reverse chronological order.

- **August 03, 2025**:
  - Bug fix: Resolved an issue that could cause login failures due to an incorrect API endpoint, ensuring more reliable authentication.
  
- **August 01, 2025**:
  - Bug fix: Corrected a URL issue that may have prevented successful logins, improving the overall login process stability.
  
- **July 28, 2025**:
  - **Breaking Change:** Changed the default page users are redirected to after logging in from the account page to the profile page. Users who expected to land on the account page may need to manually navigate to it.
  - Updated the redirect behavior to handle cases where users are sent back to their intended page, enhancing navigation flow after authentication.

## Overview
The Login feature allows users to securely access their Neatly account, enabling them to utilize various application functionalities. By authenticating with their credentials, users gain access to personalized features, such as managing households and tasks. This feature ensures data privacy and restricts access to protected areas of the app.

Prerequisites include having a registered account. After logging in, users can interact with related features like household management or profile settings. For more details on related features, see the [Frontend Guide - Member](Frontend-Guide-Member.md) or [Endpoint Guide - Households](Endpoint-Guide-Households.md).

## Key Functionalities
This section outlines the primary ways to use the Login feature, with step-by-step instructions for each functionality.

### 1. Logging In
The logging in functionality allows users to authenticate and access their account. It involves entering credentials on the login page and being redirected to the appropriate section of the app.

- **Description**: Users provide their username and password to verify their identity. Upon successful login, they are redirected to their profile or the page they were attempting to access.
- **Step-by-step instructions**:
  1. Navigate to the login page by clicking the "Login" link in the navigation bar or from the homepage.
  2. Enter your username in the designated field.
  3. Enter your password in the password field (input is masked for security).
  4. Click the "Login" button to submit the form.
- **Inputs required**: 
  - Username: A text field for entering the account username.
  - Password: A password field for entering the account password.
- **Expected outcomes**: If credentials are correct, the user is redirected to their profile page or the intended destination. If there is an issue, an error message is displayed.
- **Specific requirements**: A stable internet connection is needed, and the user must have a valid account.

The following flowchart illustrates the login process:

**Flowchart: Visual representation of the login workflow**

```mermaid
graph LR
    A[Start: Access Login Page] --> B[Enter Username and Password]
    B --> C[Submit Login Form]
    C --> D{Valid Credentials?}
    D -- Yes --> E[Redirect to Profile or Intended Page]
    D -- No --> F[Display Error Message]
    E --> G[End]
    F --> G
```

## Error Handling
Users may encounter errors during the login process due to various reasons. Below is a list of common issues and troubleshooting steps:

- **Invalid username or password**: This occurs when the provided credentials do not match the account records.
  - **Troubleshooting**: Double-check the username and password for typos. If forgotten, use the "Forgot Password" option if available, or contact support to reset credentials.
  
- **Missing input fields**: An error may appear if either the username or password is not entered.
  - **Troubleshooting**: Ensure both fields are filled before submitting the form. The system requires complete information to proceed.
  
- **Network or server issues**: Login may fail due to connectivity problems or server errors.
  - **Troubleshooting**: Verify your internet connection and try again later. If the issue persists, check for any service announcements or contact support.

## Tips and Tricks
To make the most of the Login feature, consider the following best practices and advice:

- Use a strong, unique password to enhance account security and reduce the risk of unauthorized access.
- If you are new to the app, look for the registration link on the login page to create an account quickly.
- For frequent logins, ensure your browser is set to remember your username (if supported) to save time, but avoid saving passwords for security reasons.
- If redirected unexpectedly after login, use the navigation menu to access specific sections like your profile or household settings.