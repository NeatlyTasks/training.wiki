## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Feedback](#1-create-feedback)
  - [2. Get Feedbacks](#2-get-feedbacks)
  - [3. Get Feedback Labels](#3-get-feedback-labels)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes the key changes to the Feedbacks API based on the last three commits that affected the API and schema files. Changes are listed in reverse chronological order, focusing on how they impact API usage.

- **September 09, 2025**:
  - Added field validators to feedback response schemas to handle empty strings in labels, ensuring better data consistency when retrieving feedback.
- **August 10, 2025**:
  - **Breaking Change:** Made the title field required in the feedback creation request, requiring updates to any code that submits feedback.
  - Added support for specifying labels when creating or retrieving feedback, allowing users to categorize their input.
  - Added a new endpoint to retrieve the list of allowable feedback labels.
- **August 09, 2025**:
  - Introduced the Feedbacks API, adding endpoints for creating and retrieving feedback entries.

## Overview
The Feedbacks endpoint enables users to submit and retrieve feedback related to their household, helping to collect valuable input for improving the application. This feature supports better communication between users and developers by associating feedback with specific households.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for the Feedbacks API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Feedback
- **Description**: Submit a new feedback entry associated with the user's household. The feedback is stored and may trigger external actions.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /feedbacks
  ```
- **Request body**: A JSON object containing the feedback details. All attributes are based on the schema.
  ```jsonc
  {
    "title":   "Bug Report",            // Required: String with at least 1 character
    "content": "The app crashes...",    // Required: String with at least 1 character
    "labels":  ["bug"]                  // Optional: List of strings, e.g., "bug", "feature_request", "enhancement", "documentation", "question"
  }
  ```
- **Responses**:
  | Code | Name                | Description |
  |------|---------------------|-------------|
  | 201  | Created             | Feedback created successfully. |
  | 400  | Bad Request         | Invalid input or feature disabled. |
  | 500  | Internal Server Error | An error occurred during processing. |

### 2. Get Feedbacks
- **Description**: Retrieve all feedback entries associated with the user's current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  GET /feedbacks
  ```
- **Request body**: No request body needed, as this is a GET request.
- **Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of feedback entries returned. |
  | 400  | Bad Request   | Feature disabled or other issues. |

### 3. Get Feedback Labels
- **Description**: Retrieve the list of allowable labels that can be used when submitting feedback, helping users categorize their input.
- **Authentication**: No authentication required.
- **HTTP method and path**:
  ```http
  GET /labels
  ```
- **Request body**: No request body needed, as this is a GET request.
- **Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of allowable feedback labels returned. |

## Error Handling
When using the Feedbacks API, common errors may occur due to various reasons. Here are some typical issues and troubleshooting steps:
- **400 Bad Request**: This often indicates invalid input, such as missing required fields or the feedback feature being disabled. Ensure all required fields (e.g., title and content) are provided and check if the feature is active.
- **500 Internal Server Error**: This can happen if external services fail, such as during feedback submission. Retry the request after a short delay or verify that no network issues are present.
- **Authentication Errors**: If endpoints require login, ensure the user is authenticated and a household is selected. Refer to the Security Guide for troubleshooting authentication problems.

## Tips and Tricks
- Use the Get Feedback Labels endpoint to fetch the list of available labels before creating feedback, ensuring accurate categorization.
- Always include a descriptive title and content when submitting feedback to provide clear context for developers.
- Remember that feedback is household-specific, so switch households if needed to access or submit feedback for different contexts.
- Validate your request data against the schema to avoid common errors like missing fields or invalid formats.