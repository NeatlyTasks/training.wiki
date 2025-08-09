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
This section summarizes the key changes to the Reminders API and schema based on the last three commits that modified the relevant files. Changes are listed in reverse chronological order, focusing on aspects that affect API usage.

- **August 03, 2025**:
  - **Breaking Change:** Modified endpoint paths for updating and deleting reminders to include a trailing slash (e.g., PUT /reminders/{reminder_id}/ and DELETE /reminders/{reminder_id}/). This requires updates to client requests to avoid 404 errors.
- **July 11, 2025**:
  - Updated documentation in the create reminder endpoint; no changes to API behavior or schemas.
- **July 11, 2025**:
  - Updated documentation in the create reminder endpoint; no changes to API behavior or schemas.

## Overview
The Reminders endpoint enables users to manage reminders within their households, facilitating notifications for important events or tasks. This feature helps ensure that household members are alerted about deadlines, events, or tasks in a timely manner using various delivery methods.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Reminders API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and possible HTTP responses.

### 1. Create Reminder
- **Description**: Creates a new reminder for a specific member in the user's household. This endpoint supports associating the reminder with events, tasks, or tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders
  ```
- **Request Body Example**: The request body must include required fields. Below is a JSON example with all possible attributes:
  ```jsonc
  {
    "household_id":    1,          // Required: The ID of the household (must match the user's selected household)
    "member_id":       2,          // Required: The ID of the member to be reminded (positive integer)
    "title":           "Buy gifts", // Required: The title of the reminder (string with minimum length of 1)
    "datetime":        "2025-01-01T12:00:00", // Required: The scheduled datetime in ISO 8601 format
    "delivery_method": "EMAIL",    // Required: The delivery method (e.g., "EMAIL", "PUSH", "DASHBOARD", "SMS")
    "event_id":        3,          // Optional: The ID of the associated event (positive integer or null)
    "task_id":         4,          // Optional: The ID of the associated task (positive integer or null)
    "description":     "Details about the reminder", // Optional: Additional description (string with minimum length of 1 or null)
    "tag_ids":         [1, 2, 3]   // Optional: List of tag IDs to associate with the reminder (array of positive integers or null)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Reminder created successfully |
  | 400  | Bad Request   | Invalid input data, such as mismatched household ID or invalid member/tag IDs |
  | 401  | Unauthorized  | Authentication failed or user not logged in |

### 2. Update Reminder
- **Description**: Updates an existing reminder in the user's household. Only the provided fields are modified, allowing partial updates.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /reminders/{reminder_id}/
  ```
- **Request Body Example**: The request body is optional for fields not being updated. Below is a JSON example with all possible attributes:
  ```jsonc
  {
    "title":           "Updated title", // Optional: The new title of the reminder (string with minimum length of 1 or null)
    "datetime":        "2025-01-02T13:00:00", // Optional: The new scheduled datetime in ISO 8601 format or null
    "delivery_method": "PUSH",         // Optional: The new delivery method (e.g., "EMAIL", "PUSH", "DASHBOARD", "SMS" or null)
    "event_id":        5,              // Optional: The new ID of the associated event (positive integer or null)
    "task_id":         null,           // Optional: The new ID of the associated task (positive integer or null)
    "description":     "Updated details", // Optional: The new description (string with minimum length of 1 or null)
    "active":          false,          // Optional: Whether the reminder is active (boolean or null)
    "member_id":       3,              // Optional: The new ID of the member to be reminded (positive integer or null)
    "tag_ids":         [2, 3]          // Optional: List of new tag IDs to associate with the reminder (array of positive integers or null)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Reminder updated successfully |
  | 400  | Bad Request   | Invalid input data, such as invalid member or tag IDs |
  | 401  | Unauthorized  | Authentication failed or user not logged in |
  | 404  | Not Found     | Reminder does not exist or does not belong to the user's household |

### 3. Delete Reminder
- **Description**: Deletes an existing reminder from the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /reminders/{reminder_id}/
  ```
- **Request Body Example**: No request body is needed for this endpoint, as it operates on the reminder ID in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Reminder deleted successfully |
  | 401  | Unauthorized  | Authentication failed or user not logged in |
  | 404  | Not Found     | Reminder does not exist or does not belong to the user's household |

### 4. Search Reminders
- **Description**: Searches for reminders in the user's household based on provided criteria. If an ID is specified, it returns a single reminder; otherwise, it returns all matching reminders.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders/search/
  ```
- **Request Body Example**: All fields are optional. Below is a JSON example with all possible attributes:
  ```jsonc
  {
    "id":           1,          // Optional: The ID of the reminder to search for (positive integer or null)
    "household_id": 1,          // Optional: The ID of the household (positive integer or null, typically matches user's household)
    "member_id":    2,          // Optional: The ID of the member (positive integer or null)
    "event_id":     3,          // Optional: The ID of the associated event (positive integer or null)
    "task_id":      4,          // Optional: The ID of the associated task (positive integer or null)
    "title":        "Buy gifts", // Optional: The title to match (string with minimum length of 1 or null)
    "datetime":     "2025-01-01T12:00:00", // Optional: The datetime to match in ISO 8601 format or null
    "active":       true        // Optional: Whether the reminder is active (boolean or null)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching reminders returned |
  | 400  | Bad Request   | Invalid search criteria provided |
  | 401  | Unauthorized  | Authentication failed or user not logged in |
  | 404  | Not Found     | No reminders found matching the criteria (e.g., specific ID not found) |

## Error Handling
When using the Reminders API, common errors may occur due to invalid input or authentication issues. Here are some typical scenarios and troubleshooting steps:
- **400 Bad Request**: This often results from mismatched household IDs, invalid member or tag IDs, or incorrect data formats (e.g., datetime not in ISO format). Ensure all required fields are provided and IDs are valid by verifying them against existing household data.
- **404 Not Found**: Indicates that a reminder, member, or tag does not exist in the user's household. Check that the reminder ID or associated IDs are correct and belong to the current household.
- **401 Unauthorized**: Occurs when the user is not authenticated or no household is selected. Verify authentication credentials and ensure a household is active in the session.
- Always review response details for specific error messages, which provide clues for debugging, such as "Household ID mismatch" or "Invalid tag IDs".

## Tips and Tricks
- **Use ISO 8601 Format for Datetimes**: Always provide datetime values in ISO 8601 format (e.g., "2025-01-01T12:00:00") to avoid parsing errors.
- **Validate IDs Beforehand**: Cross-check household, member, event, and tag IDs using other API endpoints (e.g., search or list endpoints) to prevent 400 errors.
- **Leverage Search for Efficiency**: The search endpoint supports flexible querying; use it to filter reminders by multiple criteria, reducing the need for multiple requests.
- **Handle Partial Updates Carefully**: When updating reminders, only include fields that need changing to minimize errors and unintended modifications.
- **Monitor for Breaking Changes**: Check the Recent Changes section regularly for updates to endpoint paths or schemas that may require adjustments to your integration.