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
This section summarizes the key changes to the Reminders API and related schemas based on the last three commits that modified the relevant files. Changes are presented in reverse chronological order by commit date, focusing on impacts to API usage.

- **August 3, 2025**:
  - Added trailing slash to update and delete endpoint paths. **Breaking Change:** This requires updating API calls to include the trailing slash (e.g., `/reminders/{reminder_id}/`), as the previous paths without slashes are no longer valid.
- **July 11, 2025**:
  - Minor update to docstring in the create reminder endpoint; no functional changes or impact to API usage.
  - Minor update to docstring in the create reminder endpoint; no functional changes or impact to API usage.

## Overview
The Reminders endpoint allows users to manage reminders within their household, facilitating notifications for events, tasks, or other activities. This feature helps users stay organized by scheduling alerts via various delivery methods, improving productivity and coordination.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Reminders API. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and possible HTTP responses.

### 1. Create Reminder
- **Description**: Creates a new reminder for a specific member in the user's household, optionally linking it to an event, task, or tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders
  ```
- **Request Body Example**: The request body must include required fields based on the schema. Below is a JSON example with comments indicating required/optional status and constraints.
  ```jsonc
  {
    "household_id":    123,                     // Required: Integer ID of the household, must match the authenticated user's household
    "member_id":       456,                     // Required: Integer ID of the member to be reminded, must exist in the household
    "title":           "Upcoming Event Reminder", // Required: String title, minimum length of 1 character
    "datetime":        "2025-01-01T12:00:00Z",  // Required: ISO 8601 datetime string in UTC
    "delivery_method": "EMAIL",                 // Required: String, one of "DASHBOARD", "EMAIL", "PUSH", "SMS"
    "event_id":        789,                     // Optional: Integer ID of an associated event
    "task_id":         101,                     // Optional: Integer ID of an associated task
    "description":     "Details about the reminder", // Optional: String description, minimum length of 1 character if provided
    "tag_ids":         [1, 2, 3]                // Optional: List of integer tag IDs associated with the reminder
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Reminder was successfully created |
  | 400  | Bad Request   | Invalid input data, such as mismatched household ID or invalid member/tag IDs |
  | 401  | Unauthorized  | Authentication failed or user not logged in |

### 2. Update Reminder
- **Description**: Updates an existing reminder in the user's household, allowing partial changes to fields like title, datetime, or associated tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /reminders/{reminder_id}/
  ```
- **Request Body Example**: The request body supports optional fields for partial updates. Only provided fields are applied.
  ```jsonc
  {
    "title":           "Updated Reminder Title", // Optional: String title, minimum length of 1 character if provided
    "datetime":        "2025-01-02T14:00:00Z",  // Optional: ISO 8601 datetime string in UTC
    "delivery_method": "PUSH",                  // Optional: String, one of "DASHBOARD", "EMAIL", "PUSH", "SMS"
    "event_id":        790,                     // Optional: Integer ID of an associated event
    "task_id":         102,                     // Optional: Integer ID of an associated task
    "description":     "Updated details",       // Optional: String description, minimum length of 1 character if provided
    "active":          true,                    // Optional: Boolean indicating if the reminder is active
    "member_id":       457,                     // Optional: Integer ID of the member to be reminded, must exist in the household if provided
    "tag_ids":         [2, 3]                   // Optional: List of integer tag IDs to update associations
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Reminder was successfully updated |
  | 400  | Bad Request   | Invalid input data, such as invalid member or tag IDs |
  | 401  | Unauthorized  | Authentication failed or user not logged in |
  | 404  | Not Found     | Reminder does not exist or does not belong to the user's household |

### 3. Delete Reminder
- **Description**: Deletes a specific reminder from the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /reminders/{reminder_id}/
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the reminder is identified by the ID in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Reminder was successfully deleted |
  | 401  | Unauthorized  | Authentication failed or user not logged in |
  | 404  | Not Found     | Reminder does not exist or does not belong to the user's household |

### 4. Search Reminders
- **Description**: Searches for reminders in the user's household based on provided criteria, such as ID, title, or associated fields. Returns a list of matching reminders.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders/search
  ```
- **Request Body Example**: All fields are optional; the search filters based on the provided attributes.
  ```jsonc
  {
    "id":           123,                     // Optional: Integer ID of a specific reminder to search for
    "household_id": 456,                     // Optional: Integer ID of the household (typically matches the user's household)
    "member_id":    789,                     // Optional: Integer ID of the member associated with reminders
    "event_id":     101,                     // Optional: Integer ID of an associated event
    "task_id":      102,                     // Optional: Integer ID of an associated task
    "title":        "Reminder Search Term",  // Optional: String title to match, minimum length of 1 character
    "datetime":     "2025-01-01T12:00:00Z",  // Optional: ISO 8601 datetime string to match
    "active":       true                     // Optional: Boolean to filter active reminders
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching reminders returned |
  | 400  | Bad Request   | Invalid input data in search criteria |
  | 401  | Unauthorized  | Authentication failed or user not logged in |
  | 404  | Not Found     | No reminders found matching the criteria, if a specific ID is searched |

## Error Handling
When using the Reminders API, common errors may occur due to invalid input or authentication issues. Here are some typical scenarios and troubleshooting steps:
- **400 Bad Request**: This often results from mismatched household IDs, invalid member or tag IDs, or incorrect data formats. Ensure all IDs correspond to existing entities in the household and that dates are in ISO 8601 UTC format. Check the response detail for specific error messages.
- **404 Not Found**: Indicates that a reminder, member, or other referenced entity does not exist in the user's household. Verify the IDs used in requests and confirm the user has access to the household.
- **401 Unauthorized**: Occurs when the user is not authenticated or lacks a selected household. Ensure the user is logged in and a household is chosen before making requests; refer to the Security Guide for authentication setup.
- For other errors, review the HTTP status code and response details for clues, and ensure API calls match the correct paths and methods.

## Tips and Tricks
- Always use UTC for datetime fields to avoid timezone-related issues.
- When creating or updating reminders, validate associated IDs (e.g., member, event, task) beforehand to reduce error rates.
- Utilize the search endpoint for efficient querying; provide specific filters to narrow results and improve performance.
- For bulk operations, consider using the search endpoint to retrieve IDs first, then perform updates or deletes individually.
- Test endpoints with optional fields to understand how partial updates work, ensuring only intended changes are applied.