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
This section summarizes the key changes to the Feedbacks API based on the last three commits that modified related files. Changes are listed in reverse chronological order, focusing on aspects that affect API usage.

- **August 24, 2025**:
  - Minor updates to documentation in the feedback model; no changes to API behavior, schemas, or endpoints.

- **August 10, 2025**:
  - **Breaking Change:** The `title` field is now required in the request body for creating feedback, which may require updates to client implementations.
  - Added support for specifying labels when submitting feedback, allowing users to categorize issues.
  - Introduced a new endpoint to retrieve the list of valid feedback labels.

- **August 9, 2025**:
  - Added the Feedbacks API, including endpoints for creating and retrieving feedback entries.

## Overview
The Feedbacks endpoint allows users to submit and manage feedback related to their household activities. This feature helps collect user input for improvements, with feedback being stored and automatically shared as issues in a connected system. Benefits include streamlined communication for bug reports, feature requests, and enhancements, fostering better collaboration.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Feedbacks API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Feedback
- **Description**: Submit a new feedback entry associated with the user's current household. The feedback is saved and processed for further handling.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /feedbacks
  ```
- **Request Body**: A JSON object is required. Below is an example with all possible attributes, including comments on requirements and constraints.
  ```jsonc
  {
    "title":   "Bug Report Example",      // Required: String with at least 1 character
    "content": "Description of the issue", // Required: String with at least 1 character
    "labels":  ["bug", "enhancement"]     // Optional: List of strings representing feedback labels
  }
  ```
- **Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Feedback was successfully created. |
  | 400  | Bad Request   | Invalid input or feedback feature is disabled. |
  | 500  | Internal Server Error | An error occurred during processing, such as failure to handle external dependencies. |

### 2. Get Feedbacks
- **Description**: Retrieve a list of all feedback entries associated with the user's current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /feedbacks
  ```
- **Request Body**: No request body is needed, as this is a GET request.
- **Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of feedback entries returned successfully. |
  | 400  | Bad Request   | Feedback feature is disabled or other issues with the request. |

### 3. Get Feedback Labels
- **Description**: Retrieve the list of valid labels that can be used when submitting feedback, helping users categorize their input effectively.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  GET /feedbacks/labels
  ```
- **Request Body**: No request body is needed, as this is a GET request.
- **Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of allowable feedback labels returned. |

## Error Handling
When using the Feedbacks endpoints, be aware of common errors and how to troubleshoot them:
- **400 Bad Request**: Often occurs if the feedback feature is disabled (e.g., due to configuration issues) or if the request body contains invalid data, such as missing required fields. Check the response details for specific error messages and ensure all required fields are provided in the request.
- **500 Internal Server Error**: This may happen if an external process, such as issue creation, fails. Verify that the feature is enabled and retry the request; if persistent, it could indicate a system issue requiring administrator attention.
- **Authentication Errors**: If endpoints require login, errors like 401 Unauthorized may occur. Refer to the [Security Guide](Endpoint-Guide-[Security]) for troubleshooting authentication problems, such as ensuring a valid session and household selection.

## Tips and Tricks
- Always ensure a household is selected before using feedback endpoints that require it, to avoid authentication errors.
- Use the available labels when creating feedback to provide better context, improving the chances of quick resolution.
- For creating feedback, provide detailed content in the request to make it more actionable, as the title and content are key for categorization and review.
- If the feedback feature is disabled, check application settings or contact support before attempting submissions.