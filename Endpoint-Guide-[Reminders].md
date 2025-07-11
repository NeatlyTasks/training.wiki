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
This section summarizes key changes to the Reminders API and related schemas based on the last 5 commits affecting these components. Changes are presented in reverse chronological order by date, focusing on impacts to API usage. Only significant user-facing changes are highlighted.

- **July 11, 2025**
  - Minor documentation updates in API and schema; no functional changes to endpoints or schemas.
- **June 29, 2025**
  - Minor documentation update in API; no functional changes to endpoints or schemas.
- **June 27, 2025**
  - **Breaking Change:** Updated schema field types to enforce stricter validation (e.g., ensuring IDs are positive integers), which may cause requests with invalid data to fail where they previously succeeded. Frontend updates are required to handle new validation rules.

## Overview
The Reminders endpoint allows users to manage reminders within their household, facilitating the creation, updating, deletion, and searching of reminders for tasks, events, and other activities. This helps users stay organized by associating reminders with household members and tags, improving coordination and timeliness.

For authentication details, see the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Reminders API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Reminder
- **Description**: Creates a new reminder for a specific household member, including optional associations with events, tasks, or tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders
  ```
- **Request Body Example**: The request body must conform to the schema for creating a reminder. All required fields must be provided, and optional fields can be omitted or set to null.
  ```jsonc
  {
    "household_id": 123,          // Required: Positive integer, must match the user's household ID
    "member_id": 456,             // Required: Positive integer, ID of the household member
    "title": "Buy groceries",     // Required: String with at least one character
    "datetime": "2025-07-15T10:00:00", // Required: ISO 8601 datetime string
    "delivery_method": "email",   // Required: String enum value (e.g., "email", "sms", "push")
    "event_id": 789,              // Optional: Positive integer or null, ID of associated event
    "task_id": null,              // Optional: Positive integer or null, ID of associated task
    "description": "Remember milk", // Optional: String with at least one character or null
    "tag_ids": [1, 2]             // Optional: List of positive integers or null, IDs of associated tags
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Reminder successfully created |
  | 400  | Bad Request   | Invalid input, such as mismatched household ID or invalid member/tag IDs |
  | 401  | Unauthorized  | Authentication failed or user not logged in |
  | 403  | Forbidden     | User does not have a household selected |

### 2. Update Reminder
- **Description**: Updates an existing reminder with partial changes to its fields, such as title, datetime, or associated tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /reminders/{reminder_id}
  ```
- **Request Body Example**: The request body allows partial updates based on the schema. Only provided fields are updated; omitted fields remain unchanged.
  ```jsonc
  {
    "title": "Updated groceries list", // Optional: String with at least one character, updates the title
    "datetime": "2025-07-16T11:00:00", // Optional: ISO 8601 datetime string or null, updates the datetime
    "delivery_method": "sms",          // Optional: String enum value (e.g., "email", "sms", "push") or null
    "event_id": null,                  // Optional: Positive integer or null, updates the event ID
    "task_id": 890,                    // Optional: Positive integer or null, updates the task ID
    "description": null,               // Optional: String with at least one character or null, updates the description
    "active": true,                    // Optional: Boolean or null, sets the active status
    "member_id": 457,                  // Optional: Positive integer or null, updates the member ID
    "tag_ids": [2, 3]                  // Optional: List of positive integers or null, updates the tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Reminder successfully updated |
  | 400  | Bad Request   | Invalid input, such as invalid member or tag IDs |
  | 401  | Unauthorized  | Authentication failed or user not logged in |
  | 403  | Forbidden     | User does not have a household selected |
  | 404  | Not Found     | Reminder does not exist or does not belong to the user's household |

### 3. Delete Reminder
- **Description**: Deletes a specified reminder from the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /reminders/{reminder_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the reminder is identified by the ID in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Reminder successfully deleted |
  | 401  | Unauthorized  | Authentication failed or user not logged in |
  | 403  | Forbidden     | User does not have a household selected |
  | 404  | Not Found     | Reminder does not exist or does not belong to the user's household |

### 4. Search Reminders
- **Description**: Searches for reminders based on provided criteria, returning a list of matching reminders within the user's household. If a specific ID is provided, it returns a single reminder or an error if not found.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders/search
  ```
- **Request Body Example**: The request body uses optional search criteria. Provide any combination of fields to filter results.
  ```jsonc
  {
    "id": 123,                // Optional: Positive integer or null, filters by specific reminder ID
    "household_id": null,     // Optional: Positive integer or null, typically matches user's household
    "member_id": 456,         // Optional: Positive integer or null, filters by member ID
    "event_id": null,         // Optional: Positive integer or null, filters by event ID
    "task_id": null,          // Optional: Positive integer or null, filters by task ID
    "title": "groceries",     // Optional: String with at least one character or null, filters by title
    "datetime": "2025-07-15T10:00:00", // Optional: ISO 8601 datetime string or null, filters by datetime
    "active": true            // Optional: Boolean or null, filters by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching reminders returned |
  | 400  | Bad Request   | Invalid search criteria provided |
  | 401  | Unauthorized  | Authentication failed or user not logged in |
  | 403  | Forbidden     | User does not have a household selected |
  | 404  | Not Found     | No reminders found, especially if searching by specific ID |

## Error Handling
Common errors when using the Reminders API include authentication issues, invalid input, and resource not found scenarios. Here are tailored troubleshooting steps:

- **401 Unauthorized**: Ensure the user is logged in and providing valid authentication credentials. Check the [Security Guide](Endpoint-Guide-[Security]) for authentication setup.
- **403 Forbidden**: Verify that a household is selected in the user's session. This error often occurs if the user has not joined or selected a household.
- **400 Bad Request**: Review the request body for invalid data, such as non-positive integers for IDs or mismatched household IDs. Ensure all required fields are present and conform to schema constraints (e.g., string lengths, datetime formats).
- **404 Not Found**: Confirm that the reminder ID or associated member/tag IDs exist within the user's household. Use the search endpoint to verify resource availability before performing updates or deletions.
- For any error, inspect the response detail for specific messages (e.g., "Invalid member ID") and correct the input accordingly. Retrying with validated data often resolves issues.

## Tips and Tricks
- Use the search endpoint with multiple criteria to efficiently filter reminders, reducing the need for multiple requests.
- Always provide datetime values in ISO 8601 format (e.g., "2025-07-15T10:00:00") to avoid parsing errors.
- When creating or updating reminders, include tag IDs to leverage household organization features, but validate tag existence beforehand to prevent 400 errors.
- For bulk operations, consider chaining create and update calls, but handle potential errors individually to maintain data integrity.
- Test endpoints with optional fields omitted to understand default behaviors, such as how unset fields are handled in updates.