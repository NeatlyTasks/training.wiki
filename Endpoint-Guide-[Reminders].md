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
The Reminders endpoint enables users to manage reminders within their household, facilitating organization of tasks, events, and notifications. This feature helps users stay informed about important dates and responsibilities by allowing creation, updates, deletions, and searches for reminders associated with household members, events, tasks, and tags.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create a Reminder
This endpoint allows users to create a new reminder for a specific member in their household.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders
  ```
- **Request Body Example**: The request body must include all required fields. Below is an example in JSON format with comments indicating whether each attribute is required or optional, along with constraints.
  ```jsonc
  {
    "household_id":    123,                     // Required: Positive integer representing the household ID
    "member_id":       456,                     // Required: Positive integer representing the member ID
    "title":           "Buy groceries",         // Required: String with at least one character
    "datetime":        "2023-12-31T23:59:59",   // Required: ISO 8601 datetime string
    "delivery_method": "email",                 // Required: String representing a valid delivery method (e.g., "email", "sms")
    "event_id":        789,                     // Optional: Positive integer for associated event ID, or omit if not applicable
    "task_id":         null,                    // Optional: Positive integer for associated task ID, or null/omit
    "description":     "Remember to get milk",  // Optional: String with at least one character, or omit
    "tag_ids":         [1, 2, 3]                // Optional: List of positive integers for tag IDs, or omit
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Reminder was successfully created. |
  | 400  | Bad Request   | Invalid input data, such as mismatched household ID or invalid member/tag IDs. |

### 2. Update a Reminder
This endpoint allows users to partially update an existing reminder in their household.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /reminders/{reminder_id}
  ```
  Where `{reminder_id}` is the ID of the reminder to update.
- **Request Body Example**: The request body is optional and can include any subset of fields to update. All fields are optional.
  ```jsonc
  {
    "title":           "Updated groceries list", // Optional: String with at least one character
    "datetime":        "2024-01-01T00:00:00",    // Optional: ISO 8601 datetime string
    "delivery_method": "sms",                    // Optional: String representing a valid delivery method (e.g., "email", "sms")
    "event_id":        null,                     // Optional: Positive integer for associated event ID, or null/omit
    "task_id":         101,                      // Optional: Positive integer for associated task ID, or null/omit
    "description":     "Updated description",    // Optional: String with at least one character, or omit
    "active":          true,                     // Optional: Boolean indicating if the reminder is active
    "member_id":       789,                      // Optional: Positive integer representing the member ID
    "tag_ids":         [4, 5]                    // Optional: List of positive integers for tag IDs, or omit
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Reminder was successfully updated. |
  | 400  | Bad Request   | Invalid input data, such as invalid member or tag IDs. |
  | 404  | Not Found     | The specified reminder does not exist in the user's household. |

### 3. Delete a Reminder
This endpoint allows users to delete an existing reminder from their household.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /reminders/{reminder_id}
  ```
  Where `{reminder_id}` is the ID of the reminder to delete.
- **Request Body**: No request body is needed for this endpoint, as the reminder is identified by the ID in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Reminder was successfully deleted. |
  | 404  | Not Found     | The specified reminder does not exist in the user's household. |

### 4. Search for Reminders
This endpoint allows users to search for reminders in their household based on provided criteria.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders/search/
  ```
- **Request Body Example**: The request body is optional and can include any combination of search filters. All fields are optional.
  ```jsonc
  {
    "id":           123,                     // Optional: Positive integer for specific reminder ID
    "household_id": null,                    // Optional: Positive integer for household ID filter, or omit (household is inferred from user)
    "member_id":    456,                     // Optional: Positive integer for member ID filter
    "event_id":     789,                     // Optional: Positive integer for event ID filter
    "task_id":      null,                    // Optional: Positive integer for task ID filter, or null/omit
    "title":        "groceries",             // Optional: String to match reminder title
    "datetime":     "2023-12-31T23:59:59",   // Optional: ISO 8601 datetime string to match reminder datetime
    "active":       true                     // Optional: Boolean to filter active reminders
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Reminders matching the search criteria were successfully returned. |
  | 400  | Bad Request   | Invalid input data in the search criteria. |
  | 404  | Not Found     | No reminders found for the specified criteria (e.g., specific ID not found). |

## Error Handling
Common errors when using the Reminders endpoint include authentication issues, invalid input, and resource not found scenarios. For authentication-related errors (e.g., 401 Unauthorized), refer to the [Security Guide](Endpoint-Guide-[Security]) for troubleshooting. Other frequent errors are:

- **400 Bad Request**: This occurs due to invalid data, such as mismatched household IDs, invalid member or tag IDs, or incorrect data formats. To troubleshoot, verify that all provided IDs belong to the user's household and adhere to the specified constraints (e.g., positive integers). Ensure datetime fields use the correct ISO 8601 format.
  
- **404 Not Found**: This happens when attempting to update, delete, or search for a non-existent reminder. Check that the reminder ID is correct and that it is associated with the user's current household.

Always review the response details for specific error messages, which provide clues about the issue.

## Tips and Tricks
- Use ISO 8601 format (e.g., "2023-12-31T23:59:59") for all datetime fields to ensure compatibility and avoid parsing errors.
- When searching for reminders, start with broad criteria and refine filters to efficiently narrow down results.
- Ensure that household and member IDs are valid and match the user's context before making requests to avoid common errors.
- For updates, only include fields that need to be changed to minimize data transfer and reduce the risk of accidental modifications.
- Regularly test reminder creation with optional fields to understand how they integrate with other system components like events or tasks.