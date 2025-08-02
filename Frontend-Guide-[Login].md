## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Key Functionalities](#key-functionalities)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes the key user-facing changes to the Login feature based on the last three commits. Changes are listed in reverse chronological order, focusing on impacts to user experience such as new functionalities, UI modifications, bug fixes, or behavioral changes.

- **August 01, 2025**:
  - Bug fix to resolve potential login failures, ensuring the process works reliably in various scenarios.
  - In the application navigation, route names were updated (e.g., from "New Household" to "Create Household"), which may affect how users access related features after logging in.

- **July 28, 2025**:
  - **Breaking Change:** Updated the default redirect destination after a successful login from the account page to the profile page. Users who previously expected to land on the account page may need to navigate to it manually if available.
  - Added household information fetching in the app, which could improve the user experience by displaying household details sooner after login.

- **July 27, 2025**:
  - Bug fix to correct the login process, potentially resolving issues where login attempts failed unexpectedly.
  - In the application, the logout functionality was removed from the main component and may have been relocated, requiring users to find it in a different part of the interface if needed.

## Overview
The Login feature allows users to securely access their Neatly account using their username and password. This is essential for protecting personal data and enabling access to personalized features, such as managing tasks, households, and profiles. By logging in, users can enjoy a seamless experience across the application, with data persistence and customized interactions.

Prerequisites include having a registered account, which can be created via the registration process. After logging in, users are redirected to their profile or another intended page. This feature integrates with other parts of the app, such as the [Member Guide](Frontend-Guide-[Member].md) for profile management and household-related features.

## Key Functionalities
The Login feature provides a straightforward way to authenticate and access the application. Below is a detailed breakdown of its primary functionality.

### 1. Logging In
This functionality enables users to enter their credentials and gain access to their account.

- **Description**: Users can log in by providing their username and password on the login page. Upon successful authentication, they are redirected to their profile or the page they were attempting to access.
- **Step-by-Step Instructions**:
  1. Navigate to the login page by clicking the "Login" link in the navigation bar or from the home page.
  2. Enter your username in the designated field.
  3. Enter your password in the password field (input is masked for security).
  4. Click the "Login" button to submit the form.
- **Inputs Required**: 
  - Username: A text field for entering the account username.
  - Password: A password field for entering the account password.
- **Expected Outcomes**: If credentials are correct, the user is redirected to their profile page or the original intended page. If there is an error, a message is displayed, and the user remains on the login page.
- **Specific Requirements**: This process requires an active internet connection and a valid account. If the user does not have an account, they can register by following the link provided on the login page.

The login process involves a few key steps, visualized in the flowchart below.

**Flowchart: Login Process Overview**

```mermaid
graph LR
    A((Start)) --> B((Navigate to Login Page))
    B --> C((Enter Username and Password))
    C --> D((Submit Form))
    D --> E{{Login Successful?}}
    E -- Yes --> F((Redirect to Profile or Intended Page))
    E -- No --> G((Show Error Message))
    G --> C
    F --> H((End))
```

## Error Handling
Users may encounter errors during the login process due to various reasons. Below are common issues and troubleshooting steps:

- **Invalid Username or Password**: This occurs when the entered credentials do not match the account records.
  - **Troubleshooting**: Double-check the username and password for typos. If forgotten, use the "Forgot Password" option if available, or contact support to reset credentials.
  
- **Missing Required Fields**: An error may appear if either the username or password is not provided.
  - **Troubleshooting**: Ensure both fields are filled before submitting the form. The interface typically highlights required fields.

- **Connection Issues**: Login may fail if there is no internet connection or server problems.
  - **Troubleshooting**: Verify your internet connection and try again later. If the issue persists, check for any service announcements or contact support.

## Tips and Tricks
- Always use a strong, unique password for your account to enhance security.
- If you frequently access the app, consider bookmarking the login page for quicker navigation.
- After logging in, explore the navigation menu to familiarize yourself with available features, such as managing households or tasks.
- If you encounter repeated errors, clear your browser cache or try a different device to rule out local issues.