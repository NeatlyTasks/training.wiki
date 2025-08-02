## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Key Functionalities](#key-functionalities)
  - [1. Creating a New Account](#1-creating-a-new-account)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes the key changes to the Createmember feature based on the last three commits, focusing on aspects that affect user experience such as new features, UI updates, or bug fixes. Changes are listed in reverse chronological order.

- **August 01, 2025**: 
  - Bug fix to ensure correct API communication, resolving potential errors during account creation.
- **July 08, 2025**: 
  - New functionality added to automatically log in the user after successful account creation, improving the signup process by redirecting directly to the account page.
- **July 01, 2025**: 
  - No user-facing changes; internal updates to configuration settings.

## Overview
The Createmember feature allows users to create a new account for the Neatly application. This process enables individuals to join the platform, access personalized features, and participate in household or community activities. Benefits include a straightforward registration process that provides immediate access to the app, enhancing user onboarding and engagement.

Prerequisites include an internet connection and ensuring that the username and email are not already in use. This feature interacts with the login system, so for more details on authentication, refer to the [Login Feature Guide](Frontend-Guide-Login.md).

## Key Functionalities
The Createmember feature provides a simple interface for registering a new user account. Below are the main functionalities, described with step-by-step instructions for ease of use.

### 1. Creating a New Account
This functionality guides users through the process of signing up with the required details. It involves filling out a form and submitting it to create an account.

- **Description**: Users enter their personal information to create a new account, which is then verified and activated. Upon success, the user is automatically logged in and redirected.
- **Step-by-Step Instructions**:
  1. Navigate to the account creation page, typically accessed via a "Sign Up" or "Create Account" link on the login page.
  2. Fill in the required fields in the form: first name, last name, username, email, and password.
  3. Review the entered information for accuracy.
  4. Click the "Create Account" button to submit the form.
  5. If successful, a confirmation message appears, and the user is redirected to their account dashboard.
- **Inputs Required**:
  - First Name: A text field for the user's given name.
  - Last Name: A text field for the user's family name.
  - Username: A unique identifier for login purposes.
  - Email: A valid email address for verification and communication.
  - Password: A secure password meeting any application-specific strength requirements.
- **Expected Outcomes**: 
  - Successful creation results in an account being added to the system, with the user logged in and directed to the account page.
  - If there are issues, an error message is displayed, and the user remains on the creation page.
- **Specific Requirements**: The user must have a stable internet connection, and the username and email must be unique within the system.

**Account Creation Workflow**  
The following flowchart illustrates the key steps involved in creating an account, helping visualize the process flow.

```mermaid
graph LR
    A[Start] --> B[Fill out form with details]
    B --> C[Submit form]
    C --> D{Response Status}
    D -- 201 --> E[Account created; auto-login and redirect]
    D -- 400 or Error --> F[Display error message]
    E --> G[End]
    F --> G[End]
```

## Error Handling
Users may encounter errors during the account creation process due to various reasons. Below is a list of common issues and troubleshooting steps:

- **Username or Email Already Exists**: This error occurs if the chosen username or email is in use.  
  - Troubleshooting: Try a different username or email address. Ensure the email is correctly formatted and not associated with an existing account.
  
- **Network Error**: Indicates a problem with the internet connection or server communication.  
  - Troubleshooting: Check your internet connection, refresh the page, and try again. If the issue persists, contact support for assistance.
  
- **Invalid Input**: Errors related to missing or incorrect data in the form fields.  
  - Troubleshooting: Verify that all fields are filled out correctly, especially ensuring the email is valid and the password meets any complexity rules. Resubmit the form after corrections.

## Tips and Tricks
To make the most of the Createmember feature, consider the following best practices:

- Use a strong, unique password to enhance account security, combining letters, numbers, and symbols.
- Choose a memorable username that is easy to recall for future logins.
- If you encounter repeated errors, clear your browser cache or try using a different device to rule out local issues.
- For new users, review the [Login Feature Guide](Frontend-Guide-Login.md) to understand how account creation integrates with the overall authentication process.