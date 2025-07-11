## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Reminder](#1-create-reminder)
  - [2. Update Reminder](#2-update-reminder)
  - [3. Delete Reminder](#3-delete-reminder)
  - [4. Search Reminders](#4-search-reminders)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Reminders API based on the last 3 commits. Changes are presented in reverse chronological order, focusing on aspects that affect API usage.

- **July 11, 2025**: Updated the documentation for the create reminder endpoint. No functional changes to the API.

No other relevant changes were found in the last 3 commits.

## Overview
The Reminders API allows users to manage reminders within their household, enabling features like creating, updating, deleting, and searching reminders. This helps users stay organized by associating reminders with household members, events, tasks, and tags, improving coordination and timeliness.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Reminders API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Reminder
- **Description**: Creates a new reminder for a specific household member. This endpoint supports associating reminders with optional events, tasks, or tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders
  ```
- **Request Body**: The request body must include all required fields. Below is an example in JSON format with comments indicating required/optional status and constraints.
  ```jsonc
  {
    "household_id": 123,                  // Required: Positive integer representing the household ID
    "member_id": 456,                     // Required: Positive integer representing the member ID
    "title": "Take medicine",             // Required: String with a minimum length of 1
    "datetime": "2025-07-11T14:00:00Z",   // Required: ISO 8601 datetime string
    "delivery_method": "email",           // Required: String representing the delivery method (e.g., "email", "sms")
    "event_id": null,                     // Optional: Positive integer for associated event ID
    "task_id": null,                      // Optional: Positive integer for associated task ID
    "description": "Remember to take your daily medicine", // Optional: String with a minimum length of 1
    "tag_ids": [1, 2, 3]                  // Optional: List of positive integers for tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 201  | Created    | Reminder was successfully created |
  | 400  | Bad Request | Invalid input data, such as mismatched household ID or invalid member/tag IDs |

### 2. Update Reminder
- **Description**: Updates an existing reminder with partial changes. Only the provided fields are modified, allowing flexible updates to reminder details.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /reminders/{reminder_id}
  ```
- **Request Body**: The request body is optional and can include any subset of fields. Below is an example in JSON format with comments indicating required/optional status and constraints. All fields are optional.
  ```jsonc
  {
    "title": "Updated reminder title",    // Optional: String with a minimum length of 1
    "datetime": "2025-07-12T15:00:00Z",   // Optional: ISO 8601 datetime string
    "delivery_method": "sms",             // Optional: String representing the delivery method (e.g., "email", "sms")
    "event_id": null,                     // Optional: Positive integer for associated event ID
    "task_id": null,                      // Optional: Positive integer for associated task ID
    "description": "Updated description", // Optional: String with a minimum length of 1
    "active": true,                       // Optional: Boolean indicating if the reminder is active
    "member_id": 789,                     // Optional: Positive integer representing the member ID
    "tag_ids": [4, 5]                     // Optional: List of positive integers for tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK         | Reminder was successfully updated |
  | 400  | Bad Request | Invalid input data, such as invalid member or tag IDs |
  | 404  | Not Found  | Reminder does not exist or is not accessible in the user's household |

### 3. Delete Reminder
- **Description**: Deletes a specified reminder from the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /reminders/{reminder_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as the reminder is identified by the ID in the path.
- **HTTP Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 204  | No Content | Reminder was successfully deleted |
  | 404  | Not Found  | Reminder does not exist or is not accessible in the user's household |

### 4. Search Reminders
- **Description**: Searches for reminders based on provided criteria within the user's household. If a specific ID is provided, it returns a single reminder; otherwise, it returns all matching reminders.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders/search
  ```
- **Request Body**: The request body is optional and can include any search criteria. Below is an example in JSON format with comments indicating required/optional status and constraints. All fields are optional.
  ```jsonc
  {
    "id": null,                           // Optional: Positive integer for a specific reminder ID
    "household_id": null,                 // Optional: Positive integer for household ID (typically not needed as it's inferred)
    "member_id": 456,                     // Optional: Positive integer for member ID
    "event_id": null,                     // Optional: Positive integer for event ID
    "task_id": null,                      // Optional: Positive integer for task ID
    "title": "medicine",                  // Optional: String with a minimum length of 1 for title search
    "datetime": "2025-07-11T14:00:00Z",   // Optional: ISO 8601 datetime string for date filtering
    "active": true                        // Optional: Boolean to filter active reminders
  }
  ```
- **HTTP Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK         | List of matching reminders returned |
  | 400  | Bad Request | Invalid input data in search criteria |
  | 404  | Not Found  | No reminders found, especially if searching by a specific ID |

## Error Handling
When using the Reminders API, common errors may occur due to invalid input or access issues. Here are some typical scenarios and troubleshooting steps:
- **400 Bad Request**: This error often results from invalid data, such as mismatched household IDs, non-existent member or tag IDs, or incorrect data formats. Ensure all required fields are provided and values meet constraints (e.g., positive integers for IDs). Check the error detail for specific reasons and correct the request body accordingly.
- **404 Not Found**: Occurs when attempting to update, delete, or search for a non-existent reminder. Verify the reminder ID is correct and belongs to the user's household. Use the search endpoint to confirm the reminder exists before performing actions.
- **Authentication Errors**: If authentication fails, ensure the user is logged in and has a household selected. Refer to the [Security Guide](Endpoint-Guide-[Security]) for details on authentication setup.
- **General Troubleshooting**: Always include the household context in requests. If errors persist, review the request body for optional fields that might be causing issues, and test with minimal required data first.

## Tips and Tricks
- Use the search endpoint to filter reminders efficiently by criteria like member ID or date, reducing the need for multiple requests.
- When creating or updating reminders, provide only necessary optional fields to keep requests concise and avoid unnecessary data validation errors.
- Ensure datetime fields are in ISO 8601 format for consistency and to avoid parsing issues.
- Leverage tag IDs to organize reminders; use the search functionality to query by tags for better categorization.
- For bulk operations, consider using the search endpoint first to retrieve IDs, then perform updates or deletes individually for reliability.