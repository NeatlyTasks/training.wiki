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
This section summarizes key changes to the Reminders API based on the last three commits affecting the API and schema files. Changes are presented in reverse chronological order, focusing on impacts to endpoint usage, schemas, or behaviors. Only functional changes that could affect API consumers are highlighted.

- **August 03, 2025**:
  - **Breaking Change:** Updated the paths for the update and delete reminders endpoints to include a trailing slash (e.g., changed from `/reminders/{reminder_id}` to `/reminders/{reminder_id}/`). Clients must update their requests to use the new paths to avoid 404 errors.
- **July 11, 2025**:
  - Minor updates to docstrings in the create reminder endpoint; no changes to API behavior, schemas, or required updates.

## Overview
The Reminders endpoint allows users to manage notifications for events, tasks, and other household activities. This feature helps users stay organized by setting timed alerts for specific members, improving coordination and timeliness in shared environments.

For authentication details, see the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with reminders. Each endpoint requires proper authentication to ensure data integrity and access control.

### 1. Create Reminder
- **Description**: Creates a new reminder for a member in the user's household. This endpoint supports associating reminders with events, tasks, or tags for better organization.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders
  ```
- **Request Body Example** (JSON format, using JSONC for comments):
  ```jsonc
  {
    "household_id": 123,          // Required: Positive integer, must match the user's household ID
    "member_id": 456,             // Required: Positive integer, valid member ID within the household
    "title": "Upcoming Event",    // Required: String, minimum length of 1 character
    "datetime": "2025-01-01T12:00:00", // Required: ISO 8601 datetime string for the reminder trigger time
    "delivery_method": "EMAIL",   // Required: String enum value (e.g., "EMAIL", "PUSH", "SMS")
    "event_id": 789,              // Optional: Positive integer or null, ID of an associated event
    "task_id": null,              // Optional: Positive integer or null, ID of an associated task
    "description": "Details here",// Optional: String, minimum length of 1 character if provided
    "tag_ids": [1, 2, 3]          // Optional: List of positive integers, IDs of tags to associate with the reminder
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Reminder was successfully created |
  | 400  | Bad Request   | Invalid input, such as mismatched household ID or invalid member/tag IDs |
  | 401  | Unauthorized  | Authentication failed or user not logged in |
  | 403  | Forbidden     | User lacks permission, e.g., household not selected |

### 2. Update Reminder
- **Description**: Updates an existing reminder's details, allowing partial changes to fields like title, datetime, or associated tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /reminders/{reminder_id}/
  ```
- **Request Body Example** (JSON format, using JSONC for comments):
  ```jsonc
  {
    "title": "Updated Title",     // Optional: String, minimum length of 1 character if provided
    "datetime": "2025-01-02T13:00:00", // Optional: ISO 8601 datetime string for the new trigger time
    "delivery_method": "PUSH",    // Optional: String enum value (e.g., "EMAIL", "PUSH", "SMS")
    "event_id": 790,              // Optional: Positive integer or null, ID of an associated event
    "task_id": null,              // Optional: Positive integer or null, ID of an associated task
    "description": "New details", // Optional: String, minimum length of 1 character if provided
    "active": true,               // Optional: Boolean, indicates if the reminder is active
    "member_id": 457,             // Optional: Positive integer, valid member ID within the household
    "tag_ids": [2, 3]             // Optional: List of positive integers, IDs of tags to associate or update
  }
  ```
  Note: Only provided fields are updated; omitted fields remain unchanged.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Reminder was successfully updated |
  | 400  | Bad Request   | Invalid input, such as invalid member or tag IDs |
  | 401  | Unauthorized  | Authentication failed or user not logged in |
  | 403  | Forbidden     | User lacks permission, e.g., household not selected or reminder not found in household |
  | 404  | Not Found     | Reminder with the specified ID does not exist |

### 3. Delete Reminder
- **Description**: Deletes a specific reminder from the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /reminders/{reminder_id}/
  ```
- **Request Body**: No request body is needed for this endpoint, as it operates solely on the reminder ID provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Reminder was successfully deleted |
  | 401  | Unauthorized  | Authentication failed or user not logged in |
  | 403  | Forbidden     | User lacks permission, e.g., household not selected or reminder not found in household |
  | 404  | Not Found     | Reminder with the specified ID does not exist |

### 4. Search Reminders
- **Description**: Searches for reminders in the user's household based on provided criteria, such as ID, title, or associated fields. Returns a list of matching reminders.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /reminders/search/
  ```
- **Request Body Example** (JSON format, using JSONC for comments):
  ```jsonc
  {
    "id": 123,                    // Optional: Positive integer, specific reminder ID to search for
    "household_id": 456,          // Optional: Positive integer, filters by household ID (should match user's)
    "member_id": 789,             // Optional: Positive integer, filters by member ID
    "event_id": 101,              // Optional: Positive integer or null, filters by associated event ID
    "task_id": null,              // Optional: Positive integer or null, filters by associated task ID
    "title": "Search Term",       // Optional: String, minimum length of 1 character, filters by title
    "datetime": "2025-01-01T12:00:00", // Optional: ISO 8601 datetime string, filters by datetime
    "active": true                // Optional: Boolean, filters by active status
  }
  ```
  Note: If "id" is provided, the search returns a single reminder or an error if not found. Otherwise, it returns all matching reminders.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching reminders returned |
  | 400  | Bad Request   | Invalid search criteria provided |
  | 401  | Unauthorized  | Authentication failed or user not logged in |
  | 403  | Forbidden     | User lacks permission, e.g., household not selected |
  | 404  | Not Found     | No reminders match the search criteria, especially if searching by specific ID |

## Error Handling
When using the Reminders endpoints, users may encounter various errors. Here are common issues and troubleshooting steps:
- **400 Bad Request**: Occurs if input data is invalid, such as mismatched household IDs or invalid member/tag IDs. Ensure all required fields are provided and values conform to constraints (e.g., positive integers for IDs). Check the response detail for specific error messages.
- **401 Unauthorized**: Indicates authentication failure. Verify that the user is logged in and the session is active. Refer to the Security Guide for authentication setup.
- **403 Forbidden**: Happens if the user lacks permission, often due to no household selected. Confirm that a household is associated with the user's session before making requests.
- **404 Not Found**: Returned when a reminder, member, or other resource does not exist. Double-check IDs and ensure they belong to the user's household. For search operations, refine criteria to match existing data.
- **General Troubleshooting**: Always include error details in logs for debugging. If persistent issues occur, validate API requests using tools like Postman to simulate calls and inspect responses.

## Tips and Tricks
- **Best Practices for Creating Reminders**: Always specify the delivery method based on user preferences to ensure effective notifications. Use optional fields like event_id or task_id to link reminders to related entities for better context.
- **Efficient Searching**: Leverage the search endpoint with specific filters (e.g., by member_id or title) to retrieve targeted results, reducing unnecessary data transfer.
- **Handling Updates**: When updating reminders, only send the fields that need to change to minimize request size and avoid unintended modifications.
- **Error Prevention**: Validate all input data client-side before sending requests to catch issues early, such as ensuring datetime formats are correct.
- **Performance Considerations**: For large households, use the search endpoint's filtering capabilities to handle reminders efficiently, avoiding broad queries that could return excessive data.