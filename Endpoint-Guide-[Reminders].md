- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Reminder](#1-create-reminder)
  - [2. Update Reminder](#2-update-reminder)
  - [3. Delete Reminder](#3-delete-reminder)
  - [4. Search Reminders](#4-search-reminders)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Reminders endpoint allows users to manage reminders within the Neatly backend API. Reminders are used to set up notifications for events, tasks, or other important dates associated with household members. This feature helps users stay organized by ensuring key activities are not overlooked, improving coordination in shared environments like families or teams.

Before using these endpoints, ensure you are authenticated as per the [Authentication Guide](Endpoint-Guide-%5BSecurity%5D). All endpoints require authentication to access reminder data.

## Endpoints

This section details the available endpoints for interacting with reminders. Each endpoint is designed to handle specific operations, such as creating, updating, deleting, or searching for reminders.

### 1. Create Reminder

- **Description**: This endpoint is used to create a new reminder for a household member. It supports optional associations with events, tasks, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders
  ```
- **Request Body Example**: The request body must include all required fields. Below is a JSON example with all possible attributes, including comments on requirements and constraints.
  ```jsonc
  {
    "household_id":    123,                     // required, positive integer, must match the user's household ID
    "member_id":       456,                     // required, positive integer, ID of the member in the household
    "title":           "Doctor Appointment",    // required, string with at least one character
    "datetime":        "2023-12-25T10:00:00Z",  // required, datetime in ISO 8601 format
    "delivery_method": "email",                 // required, string enum (e.g., "email", "sms", "push")
    "event_id":        789,                     // optional, positive integer or null, ID of an associated event
    "task_id":         null,                    // optional, positive integer or null, ID of an associated task
    "description":     "Annual check-up",       // optional, string with at least one character or null
    "tag_ids":         [1, 2, 3]                // optional, list of positive integers or null, IDs of tags to associate
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Reminder was created successfully |
  | 400  | Bad Request   | Invalid input data provided, such as mismatched household ID or invalid member/tag IDs |

### 2. Update Reminder

- **Description**: This endpoint allows partial updates to an existing reminder, modifying only the provided fields. It can change details like title, datetime, or associated tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /reminders/{reminder_id}
  ```
- **Request Body Example**: The request body is optional for fields, as this endpoint supports partial updates. Below is a JSON example with all possible attributes, all of which are optional.
  ```jsonc
  {
    "title":           "Updated Appointment",   // optional, string with at least one character or null
    "datetime":        "2023-12-26T11:00:00Z",  // optional, datetime in ISO 8601 format or null
    "delivery_method": "sms",                   // optional, string enum (e.g., "email", "sms", "push") or null
    "event_id":        790,                     // optional, positive integer or null, ID of an associated event
    "task_id":         null,                    // optional, positive integer or null, ID of an associated task
    "description":     "Follow-up visit",       // optional, string with at least one character or null
    "active":          true,                    // optional, boolean indicating if the reminder is active or null
    "member_id":       457,                     // optional, positive integer or null, ID of the member in the household
    "tag_ids":         [2, 3]                   // optional, list of positive integers or null, IDs of tags to associate
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Reminder was updated successfully |
  | 400  | Bad Request   | Invalid input data provided, such as invalid member or tag IDs |
  | 404  | Not Found     | Reminder does not exist or is not accessible to the user |

### 3. Delete Reminder

- **Description**: This endpoint is used to delete an existing reminder by its ID. It permanently removes the reminder from the system.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /reminders/{reminder_id}
  ```
- **Request Body Example**: No request body is needed, as the reminder ID is specified in the URL path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Reminder was deleted successfully |
  | 404  | Not Found     | Reminder does not exist or is not accessible to the user |

### 4. Search Reminders

- **Description**: This endpoint allows searching for reminders based on various criteria. It returns a list of matching reminders, or a single reminder if an ID is specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders/search
  ```
- **Request Body Example**: All fields are optional, allowing flexible search queries. Below is a JSON example with all possible attributes.
  ```jsonc
  {
    "id":           123,                      // optional, positive integer or null, specific reminder ID to search
    "household_id": 456,                      // optional, positive integer or null, household ID to filter by
    "member_id":    789,                      // optional, positive integer or null, member ID to filter by
    "event_id":     null,                     // optional, positive integer or null, event ID to filter by
    "task_id":      790,                      // optional, positive integer or null, task ID to filter by
    "title":        "Appointment",            // optional, string with at least one character or null, title to match
    "datetime":     "2023-12-25T10:00:00Z",   // optional, datetime in ISO 8601 format or null, datetime to match
    "active":       true                      // optional, boolean or null, filter by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Reminders matching the search criteria were returned |
  | 400  | Bad Request   | Invalid input data provided |
  | 404  | Not Found     | No reminders found for the specified ID |

## Error Handling

When using the Reminders endpoints, common errors include HTTP status codes like 400 (Bad Request) and 404 (Not Found). A 400 error typically occurs due to invalid input, such as mismatched household IDs, invalid member or tag IDs, or incorrect data formats (e.g., non-ISO datetime strings). A 404 error indicates that a resource, like a reminder or member, was not found, often because it does not exist or is not accessible to the authenticated user.

To troubleshoot:
- Verify that all required fields are provided and match the expected formats and constraints.
- Ensure the household and member IDs are correct and belong to the user's selected household.
- Check the response body for detailed error messages, which provide specific reasons for the failure.
- Confirm authentication and household selection before making requests.

## Tips and Tricks

- Use ISO 8601 format (e.g., "2023-12-25T10:00:00Z") for datetime fields to ensure compatibility and avoid parsing errors.
- For update operations, only include fields that need to be changed to minimize data transfer and reduce the risk of unintended modifications.
- When searching for reminders, start with broad criteria and refine them to handle large result sets efficiently.
- Validate tag and member IDs in advance using other API endpoints if available, to prevent common 400 errors.
- Consider the delivery method when creating reminders to align with user preferences, ensuring notifications are effective.