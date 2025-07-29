## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Key Functionalities](#key-functionalities)
  - [1. Logging In](#1-logging-in)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
### July 28, 2025
- Changed the default redirect destination after successful login from the account page to the profile page. **Breaking Change:** Users who relied on being redirected to the account page may need to navigate to it manually after logging in.
- Updated the application navigation to include the household name in the header and use a dropdown menu, improving accessibility to features like dashboard and household management.

### July 27, 2025
- Modified the login process backend integration, which may enhance security or reliability without changing the user interface.
- Adjusted the navigation bar to remove direct links to certain pages and add a profile component, potentially altering how users navigate after logging in.

### July 12, 2025
- Introduced a feature to redirect users to the page they were trying to access before login, improving the overall user experience by maintaining context.
- Updated the authentication handling to use a more seamless method, ensuring users are redirected appropriately after login.

## Overview
The Login feature enables users to securely access their Neatly account using their username and password. This provides personalized access to features such as household management and task organization, enhancing user productivity and security. A key benefit is the ability to resume from the intended page after authentication. Prerequisites include having a registered account; for details on creating an account, refer to the [Member Feature Guide](Frontend-Guide-Member.md). This feature integrates with other parts of the application, such as the household and profile sections, which are covered in their respective guides.

## Key Functionalities
### 1. Logging In
This functionality allows users to authenticate and gain access to their account.

**Description:** Users enter their credentials on the login page to verify their identity and access restricted features.

**Step-by-step Instructions:**
1. Navigate to the login page, accessible via a link on the homepage or navigation bar.
2. Locate the username field and enter your registered username.
3. Locate the password field and enter your password; the input is masked for security.
4. Click the "Login" button to submit the form.
5. If successful, you will be redirected to your profile or the page you were attempting to access. If there is an error, a message will appear with details.

**Inputs Required:**
- Username: A text field for entering the account username.
- Password: A password field for entering the account password.

**Expected Outcomes:**
- Successful login results in redirection to the user's profile or intended page, granting access to personalized content.
- Unsuccessful attempts display an error message and keep the user on the login page.

**Specific Requirements:** Ensure you have a stable internet connection, as login requires communication with the server. This feature is only available when not already logged in.

**Login Process Flowchart Caption:** The following flowchart illustrates the steps involved in the login process.

```mermaid
graph LR
    A((Start)) --> B((Enter Username and Password))
    B --> C((Click Login Button))
    C --> D{Authentication Successful?}
    D -- Yes --> E((Redirect to Profile or Intended Page))
    D -- No --> F((Display Error Message and Stay on Login Page))
```

## Error Handling
Users may encounter the following common errors when using the Login feature. Below are troubleshooting steps to resolve them:

- **Invalid username or password:** This occurs when the provided credentials do not match the account records. **Troubleshooting:** Double-check your username and password for accuracy. If you have forgotten your credentials, consider resetting your password through account recovery options (if available in your account settings).
  
- **Missing input fields:** An error may appear if either the username or password is not entered. **Troubleshooting:** Ensure all required fields are filled before submitting the form. The fields are marked as required and will prevent submission if empty.
  
- **Network or server issues:** Login may fail due to connectivity problems or server errors. **Troubleshooting:** Verify your internet connection and try refreshing the page. If the issue persists, wait a few minutes and attempt login again, or contact support if available.

## Tips and Tricks
- **Best Practices:** Always use a strong, unique password to protect your account. Avoid sharing your credentials and consider enabling any available two-factor authentication if supported.
  
- **Efficient Usage:** If you frequently access the application, bookmark the login page for quick navigation. After logging in, explore the navigation menu to access features like household management or projects efficiently.
  
- **Advanced Tips:** If you are redirected unexpectedly, check the URL or navigation history to return to your desired page. For new users, utilize the registration link on the login page to create an account and start using the full range of features immediately.