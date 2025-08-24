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
This section summarizes the key changes to the Reminders API and related schemas from the last three commits that modified the relevant files. Changes are presented in reverse chronological order, focusing on aspects that affect API usage.

- **August 24, 2025**:
  - Added comments to the reminder model documentation; no changes to API behavior or schemas.
- **August 3, 2025**:
  - Minor formatting updates to the reminder model docstring; no impact on API usage.
  - **Breaking Change:** Updated the paths for the update and delete reminders endpoints to include a trailing slash (e.g., changed from `/reminder_id` to `/reminder_id/`); frontend applications must update their requests to use the new paths to avoid errors.

## Overview
The Reminders endpoint allows users to manage notifications for events, tasks, and other household activities. This feature helps ensure important dates and tasks are not overlooked, improving organization and productivity within a household.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Reminders API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Reminder
- **Description**: Creates a new reminder for a specific member in the user's household. This can include associations with events, tasks, or tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders
  ```
- **Request Body Example**: The request body must include required fields based on the schema. Below is a JSON example with comments indicating required or optional fields and constraints.
  ```jsonc
  {
    "household_id":    123,                     // Required: Positive integer, must match the user's household ID
    "member_id":       456,                     // Required: Positive integer, ID of the member to notify
    "title":           "Upcoming Event",        // Required: String with at least 1 character
    "datetime":        "2025-01-01T12:00:00",   // Required: Datetime string in ISO format
    "delivery_method": "EMAIL",                 // Required: String enum value, e.g., "EMAIL" or "PUSH"
    "event_id":        789,                     // Optional: Positive integer, ID of an associated event
    "task_id":         101,                     // Optional: Positive integer, ID of an associated task
    "description":     "Details about the event",// Optional: String with at least 1 character
    "tag_ids":         [1, 2, 3]                // Optional: List of positive integers, IDs of tags to associate
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | The reminder was successfully created. |
  | 400  | Bad Request   | Invalid input data, such as mismatched household ID or invalid member/tag IDs. |

### 2. Update Reminder
- **Description**: Updates an existing reminder in the user's household. Only the provided fields are modified, allowing partial updates.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /reminders/{reminder_id}/
  ```
- **Request Body Example**: The request body is optional for fields not being updated. All fields are based on the schema and can be omitted if no change is needed.
  ```jsonc
  {
    "title":           "Updated Title",         // Optional: String with at least 1 character, updates the reminder title
    "datetime":        "2025-01-02T13:00:00",   // Optional: Datetime string in ISO format, updates the reminder datetime
    "delivery_method": "PUSH",                  // Optional: String enum value, e.g., "EMAIL" or "PUSH", updates the delivery method
    "event_id":        790,                     // Optional: Positive integer, updates the associated event ID
    "task_id":         null,                    // Optional: Positive integer or null, updates or removes the associated task ID
    "description":     "Updated description",   // Optional: String with at least 1 character, updates the reminder description
    "active":          false,                   // Optional: Boolean, updates the active status of the reminder
    "member_id":       457,                     // Optional: Positive integer, updates the member ID to notify
    "tag_ids":         [2, 3]                   // Optional: List of positive integers, updates the associated tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The reminder was successfully updated. |
  | 400  | Bad Request   | Invalid input, such as invalid member or tag IDs. |
  | 404  | Not Found     | The specified reminder does not exist in the user's household. |

### 3. Delete Reminder
- **Description**: Deletes a specific reminder from the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /reminders/{reminder_id}/
  ```
- **Request Body Example**: No request body is needed for this endpoint, as it operates solely on the reminder ID provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | The reminder was successfully deleted. |
  | 404  | Not Found     | The specified reminder does not exist in the user's household. |

### 4. Search Reminders
- **Description**: Searches for reminders in the user's household based on provided criteria. If an ID is specified, it returns a single reminder; otherwise, it returns all matching reminders.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders/search
  ```
- **Request Body Example**: All fields are optional. The search criteria are based on the schema, and the endpoint filters reminders accordingly.
  ```jsonc
  {
    "id":           123,                        // Optional: Positive integer, specifies a reminder ID to search for
    "household_id": 456,                        // Optional: Positive integer, filters by household ID (should match user's household)
    "member_id":    789,                        // Optional: Positive integer, filters by member ID
    "event_id":     101,                        // Optional: Positive integer, filters by event ID
    "task_id":      102,                        // Optional: Positive integer, filters by task ID
    "title":        "Search Term",              // Optional: String with at least 1 character, filters by title
    "datetime":     "2025-01-01T12:00:00",      // Optional: Datetime string in ISO format, filters by datetime
    "active":       true                        // Optional: Boolean, filters by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The search returned a list of matching reminders. |
  | 400  | Bad Request   | Invalid input data in the search criteria. |
  | 404  | Not Found     | No reminders match the search criteria, or a specific ID was not found. |

## Error Handling
When using the Reminders endpoints, common errors may occur due to invalid input or authentication issues. Here are some typical errors and troubleshooting steps:

- **400 Bad Request**: This often results from mismatched household IDs, invalid member or tag IDs, or incorrect data formats. To troubleshoot, verify that all IDs correspond to existing entities in the household and that the data adheres to the schema constraints (e.g., positive integers, valid datetime strings).
- **404 Not Found**: Indicates that a reminder or related entity (e.g., member, tag) does not exist in the user's household. Ensure the reminder ID or other referenced IDs are correct and belong to the current household.
- **Authentication Errors**: If authentication fails, check that the user is logged in and has a household selected. Refer to the [Security Guide](Endpoint-Guide-[Security]) for details on authentication setup.
- **General Troubleshooting**: Always include the household ID in requests where applicable, and use the search endpoint to verify existing data before creating or updating reminders. If errors persist, review the response details for specific error messages.

## Tips and Tricks
- Use the search endpoint to efficiently query reminders by various criteria, such as date or member, to avoid unnecessary full-list retrievals.
- When creating or updating reminders, ensure that associated event or task IDs are valid to prevent errors; cross-reference with the respective endpoints for verification.
- Leverage optional fields like tags and descriptions to add context, making reminders more useful for household management.
- Always handle potential 404 errors when deleting or updating reminders by first confirming their existence via a search.
- For bulk operations, consider using the search endpoint to retrieve and process multiple reminders, then update them individually if needed.