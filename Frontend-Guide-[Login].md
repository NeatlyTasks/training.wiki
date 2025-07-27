## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Key Functionalities](#key-functionalities)
  - [1. Logging In](#1-logging-in)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes the key changes to the Login feature based on the last three commits that affected related files. Changes are presented in reverse chronological order, focusing on user experience impacts such as UI updates, new functionalities, bug fixes, or behavioral changes.

- **July 27, 2025**:
  - **Breaking Change:** The direct navigation link to the Account page has been removed from the app's navigation bar. Users should now access account-related features through alternative methods, such as the profile dropdown or other sections.
  - Added a new link to the Projects section in the navigation bar for logged-in users, providing easier access to project management features.
  - Minor updates to the login process, including backend endpoint changes, which may improve reliability but do not alter the user interface.

- **July 12, 2025**:
  - **Breaking Change:** The post-login redirection behavior has changed. Users are now redirected to the page they were originally trying to access (if applicable) instead of always being sent to a default page. This may require users to adjust their expectations when navigating protected areas.
  - Improved authentication handling, ensuring a smoother transition after successful login without visible changes to the login form.

- **July 1, 2025**:
  - Updated the way user data is stored after login, which enhances security and personalization but does not change how users interact with the login process.
  - Minor UI refinements, such as adjustments to form styling, to improve readability and consistency.

## Overview
The Login feature enables users to securely access their Neatly account, granting entry to personalized features and data. By authenticating with valid credentials, users can manage household tasks, projects, and other functionalities efficiently. This feature ensures a protected experience, safeguarding user data and providing a seamless transition to the main application.

Prerequisites include having a registered account, which can be created via the registration process. After logging in, users can interact with related features such as household management and member profiles. For more details, refer to the [Member Feature Guide](Frontend-Guide-Member.md).

## Key Functionalities
The Login feature provides essential tools for user authentication. Below are the main functionalities, described with step-by-step instructions for ease of use.

### 1. Logging In
This functionality allows users to enter their credentials and gain access to the application.

- **Description**: Users provide their username and password to authenticate and access protected areas of the app. Upon successful login, users are redirected to their intended destination or the default dashboard.
  
- **Step-by-Step Instructions**:
  1. Navigate to the login page, typically accessible via a "Login" link in the navigation bar or from the homepage.
  2. Locate the username and password input fields on the login form.
  3. Enter the username in the designated field.
  4. Enter the password in the password field (input is masked for security).
  5. Click the "Login" button to submit the form.
  
- **Inputs Required**:
  - Username: A text field for entering the user's registered username.
  - Password: A password field for entering the user's account password.
  
- **Expected Outcomes**: If credentials are valid, the user is automatically redirected to the page they were attempting to access or the dashboard. A loading indicator may appear during the authentication process. If there are issues, an error message is displayed.

The login process can be visualized in the following flowchart, which outlines the key steps involved:

```mermaid
graph LR
    A[Start] --> B[Navigate to Login Page]
    B --> C[Enter Username and Password]
    C --> D[Click Login Button]
    D --> E{Validate Credentials}
    E -->|Success| F[Redirect to Intended Page]
    F --> G[End]
    E -->|Failure| H[Display Error Message]
    H --> G
```

*Caption: This flowchart illustrates the basic login workflow, including credential validation and outcomes.*

## Error Handling
Users may encounter various errors when using the Login feature. Below is a list of common issues, along with troubleshooting steps:

- **Invalid Username or Password**: This error occurs when the provided credentials do not match the account records.
  - **Troubleshooting**: Double-check the username and password for typos. If forgotten, use the "Forgot Password" option if available, or contact support to reset credentials.
  
- **Missing Required Fields**: An error may appear if either the username or password is not entered.
  - **Troubleshooting**: Ensure both fields are filled before submitting the form. The input fields are marked as required and may highlight errors upon submission.
  
- **Connection Issues**: Login may fail due to network problems or server unavailability.
  - **Troubleshooting**: Verify internet connectivity and try refreshing the page. If the issue persists, check for any service outages or try accessing the app later.

## Tips and Tricks
To make the most of the Login feature, consider the following best practices:

- Always use a strong, unique password to enhance account security.
- If you frequently access the app, consider using browser features to save login credentials, but ensure this is done on trusted devices.
- For a smoother experience, complete the registration process accurately to avoid login issues later.
- If redirected unexpectedly after login, check the URL or navigation history to confirm the intended page was loaded.