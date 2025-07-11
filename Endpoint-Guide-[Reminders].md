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
No recent changes to the `Reminders` API in the last 3 commits.

## Overview
The Reminders endpoint enables users to manage reminders within their household, facilitating organization of events, tasks, and notifications. This feature helps users stay on top of important dates and activities by allowing creation, updates, deletions, and searches for reminders.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Reminder
- **Description**: Create a new reminder for a household member, including optional associations with events, tasks, or tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders
  ```
- **Request Body**: A JSON object is required for creating a reminder. The example below includes all possible attributes based on the schema.
  ```jsonc
  {
    "household_id":    123,                     // Required: Positive integer representing the household ID
    "member_id":       456,                     // Required: Positive integer representing the member ID
    "title":           "Doctor Appointment",    // Required: String with a minimum length of 1
    "datetime":        "2023-10-01T10:00:00",   // Required: ISO 8601 datetime string
    "delivery_method": "email",                 // Required: String representing the delivery method (e.g., "email", "sms")
    "event_id":        789,                     // Optional: Positive integer for associated event ID, or null
    "task_id":         null,                    // Optional: Positive integer for associated task ID, or null
    "description":     "Annual check-up",       // Optional: String with a minimum length of 1, or null
    "tag_ids":         [1, 2, 3]                // Optional: List of positive integers for tag IDs, or null
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|----------------|-------------|
  | 201  | Created        | The reminder was successfully created. |
  | 400  | Bad Request    | Invalid input data, such as mismatched household ID, invalid member ID, or invalid tag IDs. |

### 2. Update Reminder
- **Description**: Update an existing reminder with partial changes to its fields, such as title, datetime, or associated tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /reminders/{reminder_id}
  ```
- **Request Body**: A JSON object is required for updating a reminder. All fields are optional, and only provided fields are applied.
  ```jsonc
  {
    "title":           "Updated Appointment",   // Optional: String with a minimum length of 1, or null
    "datetime":        "2023-10-02T11:00:00",   // Optional: ISO 8601 datetime string, or null
    "delivery_method": "sms",                   // Optional: String representing the delivery method (e.g., "email", "sms"), or null
    "event_id":        789,                     // Optional: Positive integer for associated event ID, or null
    "task_id":         null,                    // Optional: Positive integer for associated task ID, or null
    "description":     "Follow-up visit",       // Optional: String with a minimum length of 1, or null
    "active":          true,                    // Optional: Boolean indicating if the reminder is active, or null
    "member_id":       456,                     // Optional: Positive integer representing the member ID, or null
    "tag_ids":         [1, 2]                   // Optional: List of positive integers for tag IDs, or null
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|----------------|-------------|
  | 200  | OK             | The reminder was successfully updated. |
  | 400  | Bad Request    | Invalid input data, such as invalid member ID or tag IDs. |
  | 404  | Not Found      | The specified reminder does not exist in the user's household. |

### 3. Delete Reminder
- **Description**: Delete an existing reminder from the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /reminders/{reminder_id}
  ```
- **Request Body**: No request body is needed, as the reminder is identified by the ID in the path.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|----------------|-------------|
  | 204  | No Content     | The reminder was successfully deleted. |
  | 404  | Not Found      | The specified reminder does not exist in the user's household. |

### 4. Search Reminders
- **Description**: Search for reminders within the household based on optional criteria, returning a list of matching reminders or a single reminder if an ID is specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders/search
  ```
- **Request Body**: A JSON object is required for search criteria. All fields are optional, allowing flexible querying.
  ```jsonc
  {
    "id":           123,                      // Optional: Positive integer for a specific reminder ID, or null
    "household_id": null,                     // Optional: Positive integer for household ID filter, or null (typically not needed as it's user-specific)
    "member_id":    456,                      // Optional: Positive integer for member ID filter, or null
    "event_id":     789,                      // Optional: Positive integer for event ID filter, or null
    "task_id":      null,                     // Optional: Positive integer for task ID filter, or null
    "title":        "Appointment",            // Optional: String with a minimum length of 1 for title filter, or null
    "datetime":     "2023-10-01T10:00:00",    // Optional: ISO 8601 datetime string for datetime filter, or null
    "active":       true                      // Optional: Boolean for active status filter, or null
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|----------------|-------------|
  | 200  | OK             | The search returned a list of matching reminders. |
  | 400  | Bad Request    | Invalid input data in the search criteria. |
  | 404  | Not Found      | A specific reminder ID was requested but not found. |

## Error Handling
- **400 Bad Request**: Occurs when input data is invalid, such as mismatched household IDs, non-existent member or tag IDs, or incorrect data formats. To troubleshoot, verify that all IDs correspond to existing entities in your household and ensure datetime fields are in ISO 8601 format.
- **404 Not Found**: Happens when a reminder or related entity (e.g., member) does not exist in the user's household. Check that the reminder ID or other referenced IDs are correct and belong to the current household.
- **General Troubleshooting**: Always ensure the user is authenticated and has a household selected before making requests. If errors persist, review the request body for optional fields and constraints, and consider using the search endpoint to verify existing data.

## Tips and Tricks
- Use the search endpoint with specific filters to efficiently retrieve reminders without fetching all data.
- When creating or updating reminders, provide datetime in ISO 8601 format to avoid parsing errors.
- Leverage optional fields like tags or descriptions to add context, but only include them when necessary to keep requests concise.
- For bulk operations, consider multiple API calls or explore if other endpoints can be combined for better workflow, though reminders are typically managed individually.
- Test updates with minimal changes first to avoid overwriting unintended fields, as the update endpoint supports partial modifications.