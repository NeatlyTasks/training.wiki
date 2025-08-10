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
This section summarizes key changes to the Feedbacks API based on the last three commits. Only two commits modified the Feedbacks API and schema files, so changes are listed for those. Summaries focus on user-facing impacts.

- **August 10, 2025**:
  - **Breaking Change:** The `title` field is now required when creating feedback; previously, it was optional, requiring updates to any submitting code.
  - Added support for specifying feedback labels in the create feedback request to better categorize submissions.
  - Introduced a new endpoint to retrieve the list of valid feedback labels.
  - Improved error messages to provide more detail when the feedback feature is disabled due to configuration issues.

- **August 9, 2025**:
  - Added the Feedbacks API, including endpoints for submitting and retrieving feedback, allowing users to interact with the feature for the first time.

No changes from a third commit as only two relevant commits affected the Feedbacks API and schema files.

## Overview
The Feedbacks endpoint allows users to submit and manage feedback related to their household activities. This feature helps in reporting issues, suggesting improvements, and organizing feedback through labels, which can be synced with external systems for better tracking. By using this API, users can contribute to enhancing the application based on real-world experiences.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for the Feedbacks API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Feedback
- **Description**: Submit a new feedback entry associated with the user's current household. The feedback includes a title, content, and optional labels for categorization.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /feedbacks
  ```
- **Request Body Example**: The request body must include `title` and `content`, with `labels` being optional. Below is an example in JSON with comments:
  ```jsonc
  {
    "title":   "Issue with login process", // Required: String with at least 1 character
    "content": "Users are experiencing delays when logging in.", // Required: String with at least 1 character
    "labels":  ["bug", "enhancement"] // Optional: List of strings, must be one of the valid labels (e.g., "bug", "feature_request")
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created          | Feedback was successfully created and stored. |
  | 400  | Bad Request      | Request is invalid, such as missing required fields or the feedback feature is disabled. |
  | 500  | Internal Server Error | An error occurred while processing the request, such as failure in external services. |

### 2. Get Feedbacks
- **Description**: Retrieve a list of all feedback entries associated with the user's current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /feedbacks
  ```
- **Request Body**: No request body is needed, as this endpoint uses query parameters or no input data.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | Successfully returned the list of feedback entries. |
  | 400  | Bad Request      | The feedback feature is disabled or an error occurred with the request. |
  | 500  | Internal Server Error | An unexpected error occurred while fetching data. |

### 3. Get Feedback Labels
- **Description**: Retrieve the list of valid labels that can be used when submitting feedback, helping users categorize their entries appropriately.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  GET /feedbacks/labels
  ```
- **Request Body**: No request body is needed, as this endpoint does not accept any input data.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | Successfully returned the list of available feedback labels. |

## Error Handling
When using the Feedbacks API, users may encounter various errors. Here are common issues and troubleshooting steps:

- **400 Bad Request**: This often occurs if required fields are missing (e.g., `title` or `content` in create feedback) or if the feedback feature is disabled. Ensure all mandatory fields are provided and check if the feature is active in your environment.
- **401 Unauthorized**: Indicates the user is not logged in. Verify authentication by reviewing the [Security Guide](Endpoint-Guide-[Security]) and ensuring a valid session.
- **403 Forbidden**: May happen if the user lacks a selected household. Confirm that a household is chosen before making requests that require it.
- **500 Internal Server Error**: Suggests an issue with external services, such as failure to create a feedback issue. Retry the request after a short delay or contact support if the problem persists.
- **General Troubleshooting**: Always validate input data against the schema before sending requests. If errors persist, check API logs or ensure the client is using the correct endpoint paths.

## Tips and Tricks
- **Best Practices for Feedback Submission**: Provide clear and concise `title` and `content` to help with quick understanding. Use labels like "bug" or "feature_request" to categorize feedback effectively, improving response times.
- **Efficient Retrieval**: When fetching feedbacks, consider the context of the household to avoid retrieving unnecessary data; ensure the household is selected in advance.
- **Label Usage**: Familiarize yourself with the available labels via the GET /feedbacks/labels endpoint to use the most appropriate ones, enhancing feedback organization.
- **Error Prevention**: Handle potential authentication errors gracefully in your application by checking user login status before API calls.
- **Rate Limiting**: Be mindful of making too many requests in a short period, as this could lead to rate limiting or errors; implement retry logic with exponential backoff for robustness.