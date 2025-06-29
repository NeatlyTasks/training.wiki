## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Reminder](#1-create-reminder)
  - [2. Update Reminder](#2-update-reminder)
  - [3. Delete Reminder](#3-delete-reminder)
  - [4. Search Reminders](#4-search-reminders)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Reminders endpoint allows users to manage reminders within their household, such as creating, updating, deleting, and searching for reminders associated with members, events, tasks, and tags. This feature helps users stay organized by setting timed notifications and linking reminders to other household elements, improving coordination and productivity.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for interacting with reminders. Each endpoint requires proper authentication to ensure data security and relevance to the user's household.

### 1. Create Reminder

- **Description**: This endpoint is used to create a new reminder for a specific member in the user's household. It supports optional associations with events, tasks, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders
  ```
- **Request Body Example**: A JSON object based on the required and optional fields. The example below includes all possible attributes with comments indicating requirements and constraints.
  ```jsonc
  {
    "household_id":    123,          // Required: Positive integer representing the household ID
    "member_id":       456,          // Required: Positive integer representing the member ID
    "title":           "Buy groceries", // Required: String with at least one character
    "datetime":        "2023-12-31T23:59:59Z", // Required: ISO 8601 datetime string in UTC
    "delivery_method": "email",      // Required: String representing the delivery method (e.g., "email", "sms")
    "event_id":        789,          // Optional: Positive integer for associated event ID
    "task_id":         101,          // Optional: Positive integer for associated task ID
    "description":     "Don't forget milk", // Optional: String with at least one character
    "tag_ids":         [1, 2, 3]     // Optional: List of positive integers for tag IDs
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | The reminder was created successfully. |
  | 400  | Bad Request   | Invalid input data provided, such as mismatched household ID or invalid member/tag IDs. |

### 2. Update Reminder

- **Description**: This endpoint allows partial updates to an existing reminder, modifying only the provided fields. It can change details like title, datetime, or associated IDs.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /reminders/{reminder_id}
  ```
- **Request Body Example**: A JSON object with optional fields that can be updated. All attributes are optional, and only the provided fields are applied.
  ```jsonc
  {
    "title":           "Updated groceries list", // Optional: String with at least one character
    "datetime":        "2024-01-01T00:00:00Z",   // Optional: ISO 8601 datetime string in UTC
    "delivery_method": "sms",                    // Optional: String representing the delivery method (e.g., "email", "sms")
    "event_id":        789,                      // Optional: Positive integer for associated event ID
    "task_id":         101,                      // Optional: Positive integer for associated task ID
    "description":     "Remember to buy eggs too", // Optional: String with at least one character
    "active":          true,                     // Optional: Boolean indicating if the reminder is active
    "member_id":       456,                      // Optional: Positive integer representing the member ID
    "tag_ids":         [1, 2]                    // Optional: List of positive integers for tag IDs
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The reminder was updated successfully. |
  | 400  | Bad Request   | Invalid input data provided, such as invalid member or tag IDs. |
  | 404  | Not Found     | The specified reminder does not exist in the user's household. |

### 3. Delete Reminder

- **Description**: This endpoint is used to delete an existing reminder from the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /reminders/{reminder_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as the reminder is identified by the ID in the path.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | The reminder was deleted successfully. |
  | 404  | Not Found     | The specified reminder does not exist in the user's household. |

### 4. Search Reminders

- **Description**: This endpoint allows searching for reminders in the user's household based on optional criteria. If an ID is specified, it returns a single reminder; otherwise, it returns all matching reminders.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders/search/
  ```
- **Request Body Example**: A JSON object with optional search fields. All attributes are optional, and the search filters reminders based on the provided criteria.
  ```jsonc
  {
    "id":           123,          // Optional: Positive integer for a specific reminder ID
    "household_id": 456,          // Optional: Positive integer for household ID (typically matches user's household)
    "member_id":    789,          // Optional: Positive integer for member ID
    "event_id":     101,          // Optional: Positive integer for event ID
    "task_id":      102,          // Optional: Positive integer for task ID
    "title":        "groceries",  // Optional: String to match the reminder title
    "datetime":     "2023-12-31T23:59:59Z", // Optional: ISO 8601 datetime string in UTC to match
    "active":       true          // Optional: Boolean to filter active reminders
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The search returned a list of matching reminders. |
  | 404  | Not Found     | No reminders were found matching the criteria, such as when a specific ID is provided and not found. |

## Error Handling

When using the Reminders endpoints, common errors may occur due to invalid input, authentication issues, or resource not found. Here are some typical HTTP error codes and troubleshooting steps:

- **400 Bad Request**: This indicates invalid data in the request, such as mismatched household IDs, invalid member or tag IDs, or incorrect data formats. To troubleshoot, verify that all required fields are provided, IDs are positive integers, and datetime strings are in ISO 8601 format. Check the error detail in the response for specific issues.
  
- **404 Not Found**: This occurs when the requested reminder or related resource (e.g., member or tag) does not exist in the user's household. Ensure the reminder ID or other identifiers are correct and belong to the current household. Use the search endpoint to verify resource existence before performing updates or deletions.

- **401 Unauthorized**: This may arise if authentication fails, such as an invalid session. Refer to the [Security Guide](Endpoint-Guide-[Security]) for authentication troubleshooting.

Always review the response body for detailed error messages, which provide specific reasons for the failure. Testing requests with minimal data can help isolate issues.

## Tips and Tricks

- **Use the Search Endpoint Efficiently**: Leverage the search functionality to filter reminders by various criteria, such as member ID or title, to avoid unnecessary data retrieval. This is particularly useful for large households.

- **Handle Datetime Correctly**: Always use ISO 8601 format (e.g., "2023-12-31T23:59:59Z") for datetime fields to ensure compatibility and avoid parsing errors. Include the timezone (e.g., UTC) for accuracy.

- **Validate IDs Beforehand**: Before creating or updating reminders, use the search endpoint to confirm that household, member, event, or tag IDs exist. This can prevent common 400 or 404 errors.

- **Partial Updates for Efficiency**: When updating reminders, only include the fields that need to change in the request body. This reduces data transfer and minimizes the risk of accidental modifications.

- **Best Practices for Tags and Associations**: When associating tags or other IDs, ensure they are relevant to the household to maintain data integrity. Use optional fields sparingly to keep reminders focused and manageable.