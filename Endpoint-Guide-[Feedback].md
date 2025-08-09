## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Feedback](#1-create-feedback)
  - [2. Get Feedbacks](#2-get-feedbacks)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Feedbacks API based on the last three commits. Changes are presented in reverse chronological order, focusing on how they impact API usage.

- **August 09, 2025**:
  - Added the Feedbacks API endpoints for creating and retrieving feedback, along with associated schemas.
  - Introduced new functionality to submit and view feedback entries.
- **August 08, 2025**:
  - **Breaking Change:** Updated CORS configuration, which may require frontend applications to adjust their origin settings to ensure compatibility with authenticated requests.
  - Changed the secure flag for cookies, potentially affecting how access tokens are handled in production environments.
- **August 03, 2025**:
  - Updated middleware for handling access tokens, which could influence token expiration and refresh behavior for authenticated endpoints like Feedbacks.

## Overview
The Feedbacks endpoint allows users to submit and retrieve feedback related to their household, facilitating communication of suggestions, issues, or ideas directly to the system administrators. This feature enhances user engagement by providing a structured way to contribute to improvements, with feedback being stored and potentially actioned externally.

For details on authentication, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Feedbacks API. Each endpoint is designed for authenticated users to manage feedback within their household context.

### 1. Create Feedback
- **Description**: Submits a new feedback entry associated with the user's household. The feedback includes required content and an optional title.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /feedbacks
  ```
- **Request Body Example**: A JSON object is required for this endpoint. The example below shows all possible attributes with comments aligned for readability.

  ```jsonc
  {
    "content": "This is a sample feedback about the app.", // Required: String with at least 1 character
    "title":  "Improvement Suggestion"                     // Optional: String with at least 1 character, can be omitted
  }
  ```

- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created          | Feedback was successfully created and stored. |
  | 400  | Bad Request      | Invalid request, such as missing required fields or if the feedback feature is disabled. |
  | 500  | Internal Server Error | An error occurred, for example, during external processing of the feedback. |

### 2. Get Feedbacks
- **Description**: Retrieves a list of all feedback entries associated with the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /feedbacks
  ```
- **Request Body**: No request body is needed, as this endpoint uses query parameters or authentication context to fetch data.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | Successfully returned a list of feedback entries. |
  | 400  | Bad Request      | Request failed, such as if the feedback feature is disabled. |

## Error Handling
When using the Feedbacks API, users may encounter specific errors. Here are common issues and troubleshooting steps:

- **400 Bad Request**: This often occurs if the feedback feature is disabled (e.g., due to configuration issues) or if the request body is invalid. Ensure all required fields are provided and check for any system announcements regarding feature availability.
- **500 Internal Server Error**: Indicates a problem with processing the feedback, such as failures in external integrations. Retry the request after a short delay, or contact support if the issue persists.
- **Authentication Errors**: If access is denied, verify that the user is logged in and has a household selected. Refer to the [Security Guide](Endpoint-Guide-[Security]) for authentication troubleshooting.

## Tips and Tricks
- Always ensure a household is selected before making requests, as this is a prerequisite for Feedbacks endpoints.
- When submitting feedback, provide detailed content to maximize usefulness, but keep titles concise for better organization.
- Handle potential errors gracefully in your application, such as displaying user-friendly messages for 400 or 500 responses to improve the user experience.