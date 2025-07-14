## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create an Event](#1-create-an-event)
  - [2. Edit an Event](#2-edit-an-event)
  - [3. Delete an Event](#3-delete-an-event)
  - [4. Search for Events](#4-search-for-events)
  - [5. Add an Attendee to an Event](#5-add-an-attendee-to-an-event)
  - [6. Remove an Attendee from an Event](#6-remove-an-attendee-from-an-event)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Events API and related schemas based on the last 5 commits affecting these files, presented in reverse chronological order. Changes are user-focused, highlighting modifications that impact how you interact with the API. Breaking changes are explicitly marked.

- **July 14, 2025**
  - Minor update to documentation in the event schema; no changes to API behavior or functionality.

- **July 11, 2025** (commit c3438cf)
  - Minor documentation update in the schema; no functional changes to endpoints or request/response structures.

- **July 11, 2025** (commit c260b70)
  - Minor documentation update in the API; no changes to endpoint behavior or schemas.

- **July 11, 2025** (commit d22a100)
  - Minor documentation update in the API; no changes to endpoint behavior or schemas.

- **July 7, 2025** (commit 39700c1)
  - Added support for assigning events to multiple households across create, edit, delete, and search endpoints.
  - **Breaking Change:** Updated request and response schemas to include a 'households' field for household IDs. This requires updates to client code that previously assumed single-household events.
  - Enhanced validation for household, attendee, and tag IDs to improve data integrity.

## Overview
The Events endpoint allows users to manage events within the Neatly backend API, facilitating the creation, updating, searching, and deletion of events associated with households. This feature supports scheduling, recurrence, and collaboration, making it easier to organize activities and share them with attendees. Benefits include streamlined event management, improved coordination across households, and flexible filtering options for retrieving relevant events.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create an Event
- **Description:** This endpoint creates a new event, allowing specification of details like title, time, recurrence, and associations with households, attendees, and tags.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP Method and Path:**
  ```http
  POST /events
  ```
- **Request Body Example:** A JSON object based on the event creation schema. All required fields must be provided, while optional fields can be omitted or included as needed.
  ```jsonc
  {
    "title":               "Team Meeting",          // Required: The title of the event (string, min length 1)
    "start_time":          "2023-10-01T10:00:00Z",  // Required: Start time in ISO 8601 format
    "recurrence_unit":     "NONE",                  // Optional: Recurrence unit (e.g., "DAILY", "WEEKLY"), default "NONE"
    "visibility":          "PUBLIC",                // Optional: Visibility setting (e.g., "PUBLIC", "PRIVATE"), default "PUBLIC"
    "description":         "Discuss project updates",// Optional: Description of the event (string, min length 1)
    "project_id":          123,                     // Optional: ID of the associated project (positive integer)
    "recurrence_interval": 1,                       // Optional: Interval for recurrence (positive integer)
    "households":          [1, 2],                  // Optional: List of household IDs (positive integers), defaults to current household if not provided
    "attendees":           [101, 102],              // Optional: List of member IDs to attend (positive integers)
    "tags":                [201, 202],              // Optional: List of tag IDs (positive integers)
    "end_time":            "2023-10-01T12:00:00Z",  // Optional: End time in ISO 8601 format
    "point_of_interest_id": 301                     // Optional: ID of the point of interest (positive integer)
  }
  ```
- **HTTP Responses:**
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Event was successfully created |
  | 400  | Bad Request   | Invalid input data, such as missing required fields or invalid IDs |
  | 403  | Forbidden     | User not authorized to create the event, e.g., invalid household access |
  | 404  | Not Found     | Resource not found, though less common for creation |

### 2. Edit an Event
- **Description:** This endpoint updates an existing event with provided details, allowing partial updates to fields like title, time, or associations.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP Method and Path:**
  ```http
  PUT /events/{event_id}
  ```
- **Request Body Example:** A JSON object based on the event update schema. All fields are optional, so only include those that need to be changed.
  ```jsonc
  {
    "title":               "Updated Meeting",       // Optional: The title of the event (string, min length 1)
    "description":         "Revised agenda",        // Optional: Description of the event (string, min length 1)
    "start_time":          "2023-10-02T11:00:00Z",  // Optional: Start time in ISO 8601 format
    "end_time":            "2023-10-02T13:00:00Z",  // Optional: End time in ISO 8601 format
    "project_id":          124,                     // Optional: ID of the associated project (positive integer)
    "recurrence_interval": 2,                       // Optional: Interval for recurrence (positive integer)
    "households":          [2, 3],                  // Optional: List of household IDs (positive integers)
    "attendees":           [102, 103],              // Optional: List of member IDs to attend (positive integers)
    "tags":                [202, 203],              // Optional: List of tag IDs (positive integers)
    "recurrence_unit":     "WEEKLY",                // Optional: Recurrence unit (e.g., "DAILY", "WEEKLY")
    "visibility":          "PRIVATE",               // Optional: Visibility setting (e.g., "PUBLIC", "PRIVATE")
    "point_of_interest_id": 302                     // Optional: ID of the point of interest (positive integer)
  }
  ```
- **HTTP Responses:**
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Event was successfully updated |
  | 400  | Bad Request   | Invalid input data, such as empty households list or invalid IDs |
  | 403  | Forbidden     | User not authorized to edit the event, e.g., not the author or invalid household access |
  | 404  | Not Found     | Event not found or not accessible to the user |

### 3. Delete an Event
- **Description:** This endpoint deletes an existing event, ensuring the user has the necessary permissions.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP Method and Path:**
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body:** No request body is needed for this endpoint, as all necessary information is provided in the path.
- **HTTP Responses:**
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Event was successfully deleted |
  | 403  | Forbidden     | User not authorized to delete the event, e.g., not the author |
  | 404  | Not Found     | Event not found or not accessible to the user |

### 4. Search for Events
- **Description:** This endpoint searches for events based on various criteria, returning a list of matching events accessible to the user.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP Method and Path:**
  ```http
  POST /events/search
  ```
- **Request Body Example:** A JSON object based on the event search schema. All fields are optional, allowing flexible filtering.
  ```jsonc
  {
    "title":               "Meeting",               // Optional: Filter by event title (string, min length 1)
    "description":         "Project",               // Optional: Filter by event description (string, min length 1)
    "id":                  123,                     // Optional: Filter by specific event ID (positive integer)
    "author_id":           456,                     // Optional: Filter by author ID (positive integer)
    "project_id":          124,                     // Optional: Filter by project ID (positive integer)
    "start_time":          "2023-10-01T10:00:00Z",  // Optional: Filter by start time in ISO 8601 format
    "recurrence_unit":     "WEEKLY",                // Optional: Filter by recurrence unit (e.g., "DAILY", "WEEKLY")
    "visibility":          "PUBLIC",                // Optional: Filter by visibility setting (e.g., "PUBLIC", "PRIVATE")
    "end_time":            "2023-10-31T23:59:59Z",  // Optional: Filter by end time in ISO 8601 format
    "point_of_interest_id": 301,                    // Optional: Filter by point of interest ID (positive integer)
    "recurrence_interval": 1,                       // Optional: Filter by recurrence interval (positive integer)
    "households":          [1, 2],                  // Optional: Filter by list of household IDs (positive integers)
    "attendees":           [101, 102],              // Optional: Filter by list of attendee IDs (positive integers)
    "tags":                [201, 202]               // Optional: Filter by list of tag IDs (positive integers)
  }
  ```
- **HTTP Responses:**
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of events matching the search criteria |
  | 400  | Bad Request   | Invalid search criteria provided |
  | 404  | Not Found     | Specific event ID searched and not found |

### 5. Add an Attendee to an Event
- **Description:** This endpoint adds a member as an attendee to an existing event, with authorization checks for the event author or the attendee themselves.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP Method and Path:**
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body Example:** A simple JSON object specifying the member ID to add.
  ```jsonc
  {
    "member_id": 101                              // Required: ID of the member to add as an attendee (positive integer)
  }
  ```
- **HTTP Responses:**
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Attendee was successfully added to the event |
  | 400  | Bad Request   | Member is already an attendee or invalid input |
  | 403  | Forbidden     | User not authorized to add the attendee, e.g., not the author or attendee |
  | 404  | Not Found     | Event or member not found or not accessible |

### 6. Remove an Attendee from an Event
- **Description:** This endpoint removes a member from the attendees of an existing event, with authorization checks for the event author or the attendee themselves.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP Method and Path:**
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body:** No request body is needed, as the member ID is part of the path.
- **HTTP Responses:**
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Attendee was successfully removed from the event |
  | 400  | Bad Request   | Member is not an attendee or invalid input |
  | 403  | Forbidden     | User not authorized to remove the attendee, e.g., not the author or attendee |
  | 404  | Not Found     | Event or member not found or not accessible |

## Error Handling
When using the Events endpoints, common errors may occur due to invalid input, authorization issues, or resource not found. Here are some typical scenarios and troubleshooting steps:
- **400 Bad Request:** Occurs when input data is invalid, such as missing required fields, invalid IDs, or empty lists where prohibited. Ensure all required fields are provided and IDs reference existing resources. Validate data types and formats (e.g., use ISO 8601 for dates).
- **403 Forbidden:** Indicates a lack of permission, such as attempting to modify an event not owned by the user or accessing unauthorized households. Verify user authentication and ensure the user is the event author or has access to the specified households.
- **404 Not Found:** Happens when the event or related resources (e.g., members, households) do not exist or are inaccessible. Confirm that the event ID or other referenced IDs are correct and that the user has access to the household.
- **General Troubleshooting:** Always check the response detail for specific error messages. Test with minimal requests first, then add optional fields. If persistent issues occur, review authentication status or consult the security guide for token validation.

## Tips and Tricks
- Use the search endpoint with optional filters to efficiently retrieve specific events, reducing the need for multiple requests.
- When creating or updating events, include only necessary fields to keep requests concise and avoid unnecessary data transfer.
- Handle optional fields gracefully in your client code; for example, omit them if not needed, as the API defaults are applied.
- For events involving multiple households, ensure all household IDs are valid and the user has membership to avoid common 400 or 403 errors.
- Cache event responses when possible to improve performance, especially for frequently accessed events, but refresh data after updates.