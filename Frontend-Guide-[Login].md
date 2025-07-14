## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Key Functionalities](#key-functionalities)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
The following summarizes user-facing changes to the Login feature from the last 5 commits, based on modifications to related files. Changes are presented in reverse chronological order, focusing on impacts to user experience such as new functionalities, UI updates, bug fixes, or behavioral changes. Timestamps are formatted as MMMM dd, yyyy.

- **July 12, 2025**:
  - Added intelligent redirect after successful login, ensuring users are taken to the page they were attempting to access instead of a default page. This improves navigation flow and user convenience.
  - Updated authentication handling to use a context-based system, resulting in a smoother experience when accessing protected areas of the application.

- **July 01, 2025**:
  - Updated API endpoint configuration to support different environments, fixing potential issues where login might fail in certain setups. This ensures more reliable access across devices.
  - Changed cookie storage to include the username, which may enhance user identification and resolve minor login persistence issues.

- **June 29, 2025**:
  - Modified authentication cookie name, which could have addressed problems with session persistence. **Breaking Change:** Users might need to log in again if they experienced issues with staying logged in after this update.
  - Introduced cookie-based authentication, improving security for login sessions and potentially fixing bugs related to token handling.
  - Changed how authentication tokens are managed, enhancing the reliability of the login process and reducing errors in certain scenarios.

## Overview
The Login feature provides a secure way for users to access their Neatly account using their credentials. It enables personalized access to features like task management and household organization, ensuring data privacy and a seamless user experience. Benefits include quick authentication and integration with other parts of the application, such as protected routes for account details and household settings. Prerequisites include having a registered account; users without an account can create one via the registration process. This feature interacts with other guides, such as the [Account Feature Guide](Feature-Guide-Account) and [Households Feature Guide](Feature-Guide-Households), which require users to be logged in.

## Key Functionalities
### 1. Logging In
Description: The Logging In functionality allows users to authenticate with their credentials and gain access to their personalized account features.

Step-by-step instructions:
1. Navigate to the login page by selecting the "Login" option from the navigation bar or by directly accessing the /login URL.
2. Enter your username in the username field.
3. Enter your password in the password field.
4. Click the "Login" button to submit the form.

Inputs required: A valid username and password are needed for authentication.

Expected outcomes: Upon successful login, you will be redirected to the page you were trying to access or a default dashboard. If authentication fails, an error message will be displayed, and you remain on the login page.

**Flowchart illustrating the login process:**

```mermaid
graph LR
    A(Start) --> B[Enter username and password]
    B --> C[Click Login button]
    C --> D{Credentials valid?}
    D -- Yes --> E[Redirect to intended page]
    D -- No --> F[Display error message]
    E --> G(End)
    F --> G(End)
```

## Error Handling
Common errors that may occur during login include:

- **Invalid username or password**: This happens when the entered credentials do not match the system records. Troubleshooting: Verify your username and password for accuracy. If you have forgotten your password, use any available password recovery options in the application.
  
- **Missing input fields**: If either the username or password is not provided, the system will prevent submission and display an error. Troubleshooting: Ensure all required fields are completed before attempting to log in.
  
- **Network or server issues**: Login may fail due to connectivity problems or server errors. Troubleshooting: Check your internet connection, refresh the page, and try again. If the issue persists, contact support for assistance.

## Tips and Tricks
- Use a strong and unique password to protect your account and enhance security.
- If you frequently access the application, enable browser-based password saving for quicker logins, if supported by your browser.
- After logging in, explore the account and households sections to fully utilize the application's features, such as customizing your dashboard or managing tasks efficiently.