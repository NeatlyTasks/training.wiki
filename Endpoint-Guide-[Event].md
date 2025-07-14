## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Event](#1-create-event)
  - [2. Edit Event](#2-edit-event)
  - [3. Delete Event](#3-delete-event)
  - [4. Search Events](#4-search-events)
  - [5. Add Attendee to Event](#5-add-attendee-to-event)
  - [6. Delete Attendee from Event](#6-delete-attendee-from-event)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Events API and related schemas based on the last 5 commits. Changes are presented in reverse chronological order, focusing on modifications that affect how users interact with the API. Breaking changes are marked explicitly.

- **July 14, 2025**: Minor update to schema documentation; no functional changes to API usage.
- **July 11, 2025**: Minor update to schema documentation; no functional changes to API usage.
- **July 11, 2025**: Minor update to API documentation; no functional changes to API usage.
- **July 11, 2025**: Minor update to API documentation; no functional changes to API usage.
- **July 7, 2025**: 
  - Added support for associating events with multiple households.
  - **Breaking Change:** Updated schemas and endpoints to handle lists of household IDs instead of a single household ID. Frontends must update requests and responses to accommodate this change.
  - Improved validation for household, attendee, and tag IDs in create and update operations.

## Overview
The Events endpoint allows users to manage events within the Neatly backend API, facilitating the creation, updating, deletion, and searching of events. This feature supports organizing schedules, assigning attendees, and associating events with households, making it ideal for collaborative planning and tracking. Benefits include streamlined event management, validation of related entities, and secure access control.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with events. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Event
- **Description**: Creates a new event with specified details, associating it with one or more households. If no households are provided, it defaults to the user's current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body Example** (in JSON format, using the EventCreate schema):
  ```jsonc
  {
    "title":               "Team Meeting",          // Required: String with minimum length of 1
    "start_time":          "2023-10-01T10:00:00",   // Required: ISO 8601 datetime string
    "recurrence_unit":     "NONE",                  // Optional: Enum value (default: "NONE"), e.g., "DAILY", "WEEKLY"
    "visibility":          "PUBLIC",                // Optional: Enum value (default: "PUBLIC"), e.g., "PRIVATE"
    "description":         "Discuss project updates",// Optional: String with minimum length of 1
    "project_id":          123,                     // Optional: Positive integer ID of a project
    "recurrence_interval": 1,                       // Optional: Positive integer for recurrence interval
    "households":          [1, 2],                  // Optional: List of positive integer household IDs (default: empty, uses current household)
    "attendees":           [101, 102],              // Optional: List of positive integer member IDs
    "tags":                [201, 202],              // Optional: List of positive integer tag IDs
    "end_time":            "2023-10-01T11:00:00",   // Optional: ISO 8601 datetime string for end time
    "point_of_interest_id": 301                     // Optional: Positive integer ID of a point of interest
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Event was successfully created. |
  | 400  | Bad Request   | Invalid input data, such as missing required fields or invalid IDs. |
  | 403  | Forbidden     | User is not authorized to assign the event to specified households. |
  | 404  | Not Found     | Resource not found (though less common for creation). |

### 2. Edit Event
- **Description**: Updates an existing event with provided details. Only the fields included in the request are modified, and changes are restricted to the event's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body Example** (in JSON format, using the EventUpdate schema; all fields optional):
  ```jsonc
  {
    "title":               "Updated Meeting",       // Optional: String with minimum length of 1
    "description":         "Revised agenda",        // Optional: String with minimum length of 1
    "start_time":          "2023-10-01T11:00:00",   // Optional: ISO 8601 datetime string
    "end_time":            "2023-10-01T12:00:00",   // Optional: ISO 8601 datetime string
    "project_id":          124,                     // Optional: Positive integer ID of a project
    "recurrence_interval": 2,                       // Optional: Positive integer for recurrence interval
    "households":          [2, 3],                  // Optional: List of positive integer household IDs
    "attendees":           [102, 103],              // Optional: List of positive integer member IDs
    "tags":                [202, 203],              // Optional: List of positive integer tag IDs
    "recurrence_unit":     "WEEKLY",                // Optional: Enum value, e.g., "DAILY", "WEEKLY"
    "visibility":          "PRIVATE",               // Optional: Enum value, e.g., "PUBLIC", "PRIVATE"
    "point_of_interest_id": 302                     // Optional: Positive integer ID of a point of interest
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Event was successfully updated. |
  | 400  | Bad Request   | Invalid input data, such as empty household list or invalid IDs. |
  | 403  | Forbidden     | User is not the author or cannot access/modify the event. |
  | 404  | Not Found     | Event does not exist or is not accessible to the user. |

### 3. Delete Event
- **Description**: Deletes an existing event, restricted to the event's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as it operates on the event ID in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Event was successfully deleted. |
  | 403  | Forbidden     | User is not authorized to delete the event. |
  | 404  | Not Found     | Event does not exist or is not accessible. |

### 4. Search Events
- **Description**: Searches for events based on provided criteria, returning a list of matching events accessible to the user.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search
  ```
- **Request Body Example** (in JSON format, using the EventSearch schema; all fields optional):
  ```jsonc
  {
    "title":               "Meeting",               // Optional: String with minimum length of 1 for filtering by title
    "description":         "Project related",       // Optional: String with minimum length of 1 for filtering by description
    "id":                  123,                     // Optional: Positive integer event ID for exact match
    "author_id":           101,                     // Optional: Positive integer author ID
    "project_id":          124,                     // Optional: Positive integer project ID
    "start_time":          "2023-10-01T10:00:00",   // Optional: ISO 8601 datetime string for filtering
    "recurrence_unit":     "WEEKLY",                // Optional: Enum value for filtering, e.g., "DAILY", "WEEKLY"
    "visibility":          "PUBLIC",                // Optional: Enum value for filtering, e.g., "PRIVATE"
    "end_time":            "2023-10-01T12:00:00",   // Optional: ISO 8601 datetime string for filtering
    "point_of_interest_id": 301,                    // Optional: Positive integer ID for filtering
    "recurrence_interval": 1,                       // Optional: Positive integer for filtering
    "households":          [1, 2],                  // Optional: List of positive integer household IDs for filtering
    "attendees":           [101, 102],              // Optional: List of positive integer member IDs for filtering
    "tags":                [201, 202]               // Optional: List of positive integer tag IDs for filtering
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of events matching the search criteria. |
  | 400  | Bad Request   | Invalid search criteria provided. |
  | 404  | Not Found     | Specific event ID searched but not found. |

### 5. Add Attendee to Event
- **Description**: Adds a specified member as an attendee to an existing event, allowed only by the event's author or the member themselves.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body Example** (in JSON format, using the AttendeeAdd schema):
  ```jsonc
  {
    "member_id": 102                               // Required: Positive integer ID of the member to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Attendee was successfully added. |
  | 400  | Bad Request   | Member is already an attendee or invalid input. |
  | 403  | Forbidden     | User is not authorized to add the attendee. |
  | 404  | Not Found     | Event or member does not exist. |

### 6. Delete Attendee from Event
- **Description**: Removes a specified member from an event's attendees, allowed only by the event's author or the member themselves.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body**: No request body is needed, as member ID is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Attendee was successfully removed. |
  | 400  | Bad Request   | Member is not an attendee. |
  | 403  | Forbidden     | User is not authorized to remove the attendee. |
  | 404  | Not Found     | Event or member does not exist. |

## Error Handling
When using the Events endpoints, common errors may occur due to invalid input or authorization issues. Here are some typical scenarios and troubleshooting steps:
- **400 Bad Request**: This often results from invalid data, such as non-existent IDs for households, attendees, or tags. Ensure all IDs are valid and exist in the system before sending requests. Check the response detail for specific invalid IDs.
- **403 Forbidden**: Indicates a lack of permission, such as attempting to modify an event not owned by the user or assigning to unauthorized households. Verify user authentication and ensure the user has the correct role or access.
- **404 Not Found**: Occurs when the specified event, member, or other resource does not exist or is inaccessible. Confirm resource IDs and ensure the user has access to the associated household.
- For authentication-related errors, refer to the [Security Guide](Endpoint-Guide-[Security]) for troubleshooting login and household selection issues.
- Always parse the response detail field for more context on the error, and handle retries or corrections in your application logic.

## Tips and Tricks
- **Validate Inputs First**: Before making API calls, validate data locally to reduce 400 errors, such as checking that IDs are positive integers and dates are in ISO 8601 format.
- **Use Optional Fields Wisely**: Leverage optional fields in request bodies to make partial updates or searches more efficient, minimizing data transfer.
- **Handle Search Flexibility**: The search endpoint supports multiple filter criteria; combine them to narrow results, but test with minimal filters to understand default behavior.
- **Monitor for Breaking Changes**: Check the Recent Changes section regularly for updates to schemas or endpoints that may require adjustments to your integration.
- **Efficient Error Recovery**: Implement retry logic for transient errors, but avoid repeated requests for persistent issues like 403 or 404, and instead log and address the root cause.