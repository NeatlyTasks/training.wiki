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
This section summarizes the key changes to the Reminders API and related schemas based on the last three commits that modified the relevant files. Changes are listed in reverse chronological order, focusing on aspects that affect how users interact with the API.

- **September 09, 2025**:
  - Added validation logic to handle empty strings in description fields and to prevent extra fields in request bodies for reminder create, update, and search operations. **Breaking Change:** Ensure that requests do not include undefined fields, as they will now be rejected.
- **August 24, 2025**:
  - Added comments to the reminder model for improved documentation; no changes to API behavior or functionality.
- **August 03, 2025**:
  - Updated endpoint paths for update and delete operations to include a trailing slash (e.g., PUT /reminders/{reminder_id}/). **Breaking Change:** Update client requests to use the new path formats to avoid 404 errors.

## Overview
The Reminders endpoint enables users to create, update, delete, and search for reminders within their household, helping to manage notifications for events, tasks, and other activities. This feature improves organization by allowing targeted alerts to specific members. For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for managing reminders. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Reminder
- **Description**: Creates a new reminder for a specific member in the user's household, optionally linking it to an event, task, or tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders
  ```
- **Request Body Example** (JSON format, required for this endpoint):
  ```jsonc
  {
    "household_id":    123,                     // Required: Integer ID of the household
    "member_id":       456,                     // Required: Integer ID of the member to notify
    "title":           "Reminder Title",        // Required: String, minimum length of 1 character
    "datetime":        "2025-10-01T12:00:00",   // Required: ISO 8601 datetime string
    "delivery_method": "EMAIL",                 // Required: String enum value (e.g., "EMAIL", "PUSH")
    "event_id":        789,                     // Optional: Integer ID of an associated event
    "task_id":         101,                     // Optional: Integer ID of an associated task
    "description":     "Optional details here", // Optional: String, can be null or empty
    "tag_ids":         [1, 2, 3]                // Optional: List of integer tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Reminder successfully created |
  | 400  | Bad Request   | Invalid input data, such as mismatched household ID or invalid member/tag IDs |
  | 404  | Not Found     | Resource not found, e.g., invalid household or member |

### 2. Update Reminder
- **Description**: Updates an existing reminder in the user's household, allowing partial changes to its fields.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /reminders/{reminder_id}/
  ```
- **Request Body Example** (JSON format, required for this endpoint; only include fields to update):
  ```jsonc
  {
    "title":           "Updated Title",         // Optional: String, minimum length of 1 character
    "datetime":        "2025-10-02T14:00:00",   // Optional: ISO 8601 datetime string
    "delivery_method": "PUSH",                  // Optional: String enum value (e.g., "EMAIL", "PUSH")
    "event_id":        790,                     // Optional: Integer ID of an associated event
    "task_id":         null,                    // Optional: Integer ID of an associated task, or null to clear
    "description":     "Updated description",   // Optional: String, can be null or empty
    "active":          false,                   // Optional: Boolean to set reminder status
    "member_id":       457,                     // Optional: Integer ID of the member to notify
    "tag_ids":         [2, 3]                   // Optional: List of integer tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Reminder successfully updated |
  | 400  | Bad Request   | Invalid input data, such as invalid member or tag IDs |
  | 404  | Not Found     | Reminder not found in the user's household |

### 3. Delete Reminder
- **Description**: Deletes a specific reminder from the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /reminders/{reminder_id}/
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Reminder successfully deleted |
  | 404  | Not Found     | Reminder not found in the user's household |

### 4. Search Reminders
- **Description**: Searches for reminders in the user's household based on provided criteria, returning a list of matching reminders.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders/search
  ```
- **Request Body Example** (JSON format, required for this endpoint; all fields are optional):
  ```jsonc
  {
    "id":           123,                      // Optional: Integer ID of a specific reminder
    "household_id": 456,                      // Optional: Integer ID of the household (typically matches user's)
    "member_id":    789,                      // Optional: Integer ID of the member
    "event_id":     101,                      // Optional: Integer ID of an associated event
    "task_id":      102,                      // Optional: Integer ID of an associated task
    "title":        "Search Title",           // Optional: String to match reminder title
    "datetime":     "2025-10-01T12:00:00",    // Optional: ISO 8601 datetime string to match
    "active":       true                      // Optional: Boolean to filter active reminders
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching reminders returned |
  | 400  | Bad Request   | Invalid search criteria |
  | 404  | Not Found     | No reminders found matching the criteria |

## Error Handling
When using the Reminders endpoints, users may encounter common errors that can be troubleshooted as follows:
- **400 Bad Request**: This occurs when input data is invalid, such as mismatched household IDs, invalid member or tag IDs, or incorrect data formats. To troubleshoot, verify that all required fields are provided and that IDs correspond to existing resources in the household.
- **404 Not Found**: This error happens when attempting to access a non-existent reminder, or when household or member IDs do not match the user's context. Ensure the reminder ID is correct and that the user is operating within the correct household.
- **General Advice**: Always check response details for specific error messages, which provide clues about the issue. If authentication fails, review the [Security Guide](Endpoint-Guide-[Security]) for login and household selection steps.

## Tips and Tricks
- Use the search endpoint with specific filters to efficiently retrieve reminders without fetching all data.
- When creating or updating reminders, include only necessary optional fields to keep requests concise and reduce error risks.
- Validate datetime formats (ISO 8601) in advance to avoid common parsing errors.
- Leverage tags to categorize reminders for easier management and searching.
- If frequently updating reminders, consider batching changes or using the search endpoint to confirm existence before updates.