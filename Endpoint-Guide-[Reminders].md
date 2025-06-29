- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Reminder](#1-create-a-reminder)
  - [2. Update a Reminder](#2-update-a-reminder)
  - [3. Delete a Reminder](#3-delete-a-reminder)
  - [4. Search Reminders](#4-search-reminders)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Reminders endpoint allows users to manage reminders within their household, such as creating, updating, deleting, and searching for reminders associated with members, events, or tasks. This feature helps users stay organized by setting up notifications for important dates and activities. For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for interacting with reminders. Each endpoint requires proper authentication to ensure data security and relevance to the user's household.

### 1. Create a Reminder

- **Description**: Creates a new reminder for a specific member in the user's household. This endpoint supports associating reminders with events, tasks, or tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders
  ```
- **Request Body Example**: The request body must include required fields and can optionally include additional attributes. Below is a JSON example with all possible fields:
  ```jsonc
  {
    "household_id": 123,          // Required: Positive integer representing the household ID
    "member_id": 456,             // Required: Positive integer representing the member ID
    "title": "Buy groceries",     // Required: String with a minimum length of 1
    "datetime": "2023-12-31T23:59:59Z", // Required: ISO 8601 datetime string
    "delivery_method": "email",   // Required: String representing the delivery method (e.g., "email", "sms")
    "event_id": null,             // Optional: Positive integer for associated event ID or null
    "task_id": null,              // Optional: Positive integer for associated task ID or null
    "description": "Remember milk and eggs", // Optional: String with a minimum length of 1 or null
    "tag_ids": [1, 2, 3]          // Optional: List of positive integers for tag IDs or null
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description                          |
  |------|-----------|--------------------------------------|
  | 201  | Created   | Reminder successfully created.       |
  | 400  | Bad Request | Invalid input data or ID mismatch.  |

### 2. Update a Reminder

- **Description**: Updates an existing reminder in the user's household. Only the provided fields are modified, allowing for partial updates.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /reminders/{reminder_id}
  ```
- **Request Body Example**: All fields are optional, and only the included fields will be updated. Below is a JSON example with all possible fields:
  ```jsonc
  {
    "title": "Updated reminder",  // Optional: String with a minimum length of 1
    "datetime": "2024-01-01T00:00:00Z", // Optional: ISO 8601 datetime string
    "delivery_method": "sms",     // Optional: String representing the delivery method (e.g., "email", "sms")
    "event_id": null,             // Optional: Positive integer for associated event ID or null
    "task_id": null,              // Optional: Positive integer for associated task ID or null
    "description": "Updated description", // Optional: String with a minimum length of 1 or null
    "active": true,               // Optional: Boolean indicating if the reminder is active
    "member_id": 789,             // Optional: Positive integer representing the member ID
    "tag_ids": [4, 5]             // Optional: List of positive integers for tag IDs or null
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description                          |
  |------|-----------|--------------------------------------|
  | 200  | OK        | Reminder successfully updated.       |
  | 400  | Bad Request | Invalid input data.                  |
  | 404  | Not Found | Reminder not found.                  |

### 3. Delete a Reminder

- **Description**: Deletes a specific reminder from the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /reminders/{reminder_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the reminder is identified by the {reminder_id} in the path.
- **HTTP Responses**:
  | Code | Name        | Description                          |
  |------|-------------|--------------------------------------|
  | 204  | No Content  | Reminder successfully deleted.       |
  | 404  | Not Found   | Reminder not found.                  |

### 4. Search Reminders

- **Description**: Searches for reminders in the user's household based on provided criteria. If a specific ID is provided, it returns that reminder or an error if not found; otherwise, it returns all matching reminders.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders/search
  ```
- **Request Body Example**: All fields are optional, and the search will filter based on the provided criteria. Below is a JSON example with all possible fields:
  ```jsonc
  {
    "id": null,               // Optional: Positive integer for a specific reminder ID or null
    "household_id": null,     // Optional: Positive integer for household ID or null (typically not needed as it's user-specific)
    "member_id": null,        // Optional: Positive integer for member ID or null
    "event_id": null,         // Optional: Positive integer for event ID or null
    "task_id": null,          // Optional: Positive integer for task ID or null
    "title": "groceries",     // Optional: String with a minimum length of 1 for partial matching or null
    "datetime": "2023-12-31T23:59:59Z", // Optional: ISO 8601 datetime string or null
    "active": true            // Optional: Boolean for active status or null
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description                          |
  |------|-----------|--------------------------------------|
  | 200  | OK        | List of matching reminders returned. |
  | 404  | Not Found | If a specific reminder ID is provided and not found. |

## Error Handling

When using the Reminders endpoints, common errors may occur due to authentication issues, invalid input, or missing resources. For example:

- **400 Bad Request**: This typically indicates invalid data in the request body, such as mismatched IDs or incorrect formats. Check the error detail in the response for specific issues, and ensure all required fields are provided and conform to the specified constraints (e.g., positive integers, valid datetime strings).
  
- **404 Not Found**: This error occurs when the requested reminder does not exist in the user's household. Verify the reminder ID and ensure it belongs to the correct household.

- **401 Unauthorized**: This may arise if the user is not authenticated. Refer to the [Security Guide](Endpoint-Guide-[Security]) to confirm authentication setup and ensure the user is logged in with a household selected.

To troubleshoot, review the response details for error messages, validate input data against the schema, and test with minimal required fields before adding optional ones.

## Tips and Tricks

- **Use Search Efficiently**: Leverage the search endpoint to filter reminders by criteria like member ID or title. Start with simple queries and gradually add filters to refine results.

- **Handle Datetime Formats**: Always use ISO 8601 format (e.g., "2023-12-31T23:59:59Z") for datetime fields to avoid parsing errors. Include the timezone offset for accuracy.

- **Optional Fields**: When creating or updating reminders, only include optional fields if they are relevant. This keeps requests concise and reduces the chance of errors.

- **ID Management**: Ensure that household, member, event, task, and tag IDs are valid and correctly associated with the user's household before making requests.

- **Best Practices**: For bulk operations, consider using the search endpoint first to retrieve and verify existing reminders, then update or delete as needed. Always handle potential errors gracefully in your application code.