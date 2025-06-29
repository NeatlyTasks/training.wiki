## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Reminder](#1-create-a-reminder)
  - [2. Update a Reminder](#2-update-a-reminder)
  - [3. Delete a Reminder](#3-delete-a-reminder)
  - [4. Search for Reminders](#4-search-for-reminders)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Reminders endpoint allows users to manage reminders within their household, such as creating, updating, deleting, and searching for reminders. This feature is useful for organizing tasks, events, and notifications, helping users stay coordinated in shared environments like family or group settings. Reminders can be associated with members, tags, and other entities to enhance personalization and efficiency.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with reminders. Each endpoint requires proper authentication to ensure data security and relevance to the user's household.

### 1. Create a Reminder
- **Description**: This endpoint enables users to create a new reminder for a specific member within their household. It supports optional associations like tags, events, or tasks.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders
  ```
- **Request Body Example**: The request body must include required fields and can optionally include additional attributes. Below is an example in JSON format with comments indicating requirements and constraints.
  ```jsonc
  {
    "household_id":    123,                     // Required: Positive integer, must match the user's household ID
    "member_id":       456,                     // Required: Positive integer, ID of the member receiving the reminder
    "title":           "Buy groceries",         // Required: String with at least one character
    "datetime":        "2023-10-01T12:00:00Z",  // Required: ISO 8601 datetime string
    "delivery_method": "email",                 // Required: String, must be a valid delivery method (e.g., "email", "sms")
    "event_id":        null,                    // Optional: Positive integer or null, ID of an associated event
    "task_id":         null,                    // Optional: Positive integer or null, ID of an associated task
    "description":     "Remember to get milk",  // Optional: String with at least one character or null
    "tag_ids":         [1, 2, 3]                // Optional: List of positive integers or null, IDs of associated tags
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Reminder was successfully created. |
  | 400  | Bad Request   | Invalid input data, such as mismatched household ID or invalid member/tag IDs. |

### 2. Update a Reminder
- **Description**: This endpoint allows users to partially update an existing reminder in their household. Only the provided fields are modified, and it supports changes to attributes like member assignments or tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /reminders/{reminder_id}
  ```
  where `{reminder_id}` is the ID of the reminder to update.
- **Request Body Example**: The request body contains optional fields that can be updated. Fields not included are not changed.
  ```jsonc
  {
    "title":           "Updated grocery list",  // Optional: String with at least one character
    "datetime":        "2023-10-02T14:00:00Z",  // Optional: ISO 8601 datetime string
    "delivery_method": "sms",                   // Optional: String, must be a valid delivery method (e.g., "email", "sms")
    "event_id":        null,                    // Optional: Positive integer or null, ID of an associated event
    "task_id":         null,                    // Optional: Positive integer or null, ID of an associated task
    "description":     "Updated description",   // Optional: String with at least one character or null
    "active":          true,                    // Optional: Boolean, indicates if the reminder is active
    "member_id":       789,                     // Optional: Positive integer, ID of the member
    "tag_ids":         [4, 5]                   // Optional: List of positive integers or null, IDs of associated tags
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Reminder was successfully updated. |
  | 400  | Bad Request   | Invalid input data, such as invalid member or tag IDs. |
  | 404  | Not Found     | The specified reminder does not exist in the user's household. |

### 3. Delete a Reminder
- **Description**: This endpoint removes a specific reminder from the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /reminders/{reminder_id}
  ```
  where `{reminder_id}` is the ID of the reminder to delete.
- **Request Body**: No request body is needed, as the endpoint operates based on the reminder ID in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Reminder was successfully deleted. |
  | 404  | Not Found     | The specified reminder does not exist in the user's household. |

### 4. Search for Reminders
- **Description**: This endpoint allows users to search for reminders within their household based on various criteria. It returns a list of matching reminders or a single reminder if an ID is specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders/search/
  ```
- **Request Body Example**: All fields are optional, allowing flexible filtering. Provide only the criteria needed for the search.
  ```jsonc
  {
    "id":           null,                       // Optional: Positive integer or null, ID of a specific reminder
    "household_id": null,                       // Optional: Positive integer or null, ID of the household (typically matches user's household)
    "member_id":    null,                       // Optional: Positive integer or null, ID of the member
    "event_id":     null,                       // Optional: Positive integer or null, ID of an associated event
    "task_id":      null,                       // Optional: Positive integer or null, ID of an associated task
    "title":        "groceries",                // Optional: String with at least one character or null, partial or exact match
    "datetime":     "2023-10-01T12:00:00Z",     // Optional: ISO 8601 datetime string or null
    "active":       true                        // Optional: Boolean or null, filter by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Reminders matching the search criteria were successfully returned. |
  | 404  | Not Found     | No reminders were found, such as when searching for a specific ID that does not exist. |

## Error Handling
When using the Reminders endpoints, common errors may occur due to invalid input or missing resources. For instance:
- **400 Bad Request**: This typically indicates issues with the request data, such as providing an invalid ID or mismatched household information. To troubleshoot, verify that all IDs are correct and match the user's household, and ensure data formats (e.g., datetime) adhere to the specified constraints.
- **404 Not Found**: This error occurs when the requested resource, like a reminder or member, does not exist in the user's household. Check that the IDs used are accurate and that the resource has not been deleted.
- **Authentication Errors**: If access is denied, ensure the user is logged in and has a household selected, as detailed in the Security Guide. Always handle errors by reviewing response details for specific messages that can guide corrections.

## Tips and Tricks
- Use the search endpoint efficiently by providing specific criteria to narrow down results, reducing unnecessary data transfer.
- When creating or updating reminders, ensure datetime fields are in ISO 8601 format (e.g., "2023-10-01T12:00:00Z") to avoid formatting errors.
- Leverage optional fields like tags or descriptions to add context, making reminders more useful for organization.
- Test endpoints with minimal required fields first to understand basic functionality before adding complexity.
- Regularly review and delete unnecessary reminders to keep your household data clean and manageable.