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
Based on the last 3 commits that modified the Events API and schema files, the following changes have been introduced. Summaries focus on user-impacting modifications to endpoints, schemas, or behaviors.

- **August 03, 2025**:
  - Updated endpoint paths to include trailing slashes for consistency (e.g., `/events/{event_id}/`). **Breaking Change:** Clients must update their requests to use the new paths to avoid 404 errors.
  - Minor documentation updates with no changes to API behavior or schemas.
- **July 14, 2025**:
  - Minor documentation fixes in the event schema with no functional impact on API usage.
- **July 11, 2025**:
  - Minor documentation adjustments in the API with no changes to endpoints, schemas, or behavior.

## Overview
The Events endpoint allows users to manage scheduled events within households, facilitating coordination for activities, reminders, and shared calendars. This includes creating, updating, searching, and managing attendees for events, which helps improve organization and collaboration. For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with events. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Event
- **Description**: Creates a new event associated with one or more households. If no households are specified, it defaults to the current household. Attendees and tags can be included.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "title": "Family Picnic",               // Required: String, minimum length 1
    "start_time": "2025-09-01T10:00:00",    // Required: ISO 8601 datetime string
    "recurrence_unit": "NONE",              // Required: Enum value (e.g., "NONE", "DAILY"), defaults to "NONE"
    "visibility": "PUBLIC",                 // Required: Enum value (e.g., "PUBLIC", "PRIVATE"), defaults to "PUBLIC"
    "description": "Outdoor gathering",     // Optional: String, minimum length 1 if provided
    "project_id": 123,                      // Optional: Positive integer, ID of an associated project
    "recurrence_interval": 1,               // Optional: Positive integer, used with recurrence_unit
    "households": [1, 2],                   // Optional: List of positive integers, household IDs; defaults to current household if empty
    "attendees": [101, 102],                // Optional: List of positive integers, member IDs
    "tags": [201, 202],                     // Optional: List of positive integers, tag IDs
    "end_time": "2025-09-01T12:00:00",      // Optional: ISO 8601 datetime string
    "point_of_interest_id": 301             // Optional: Positive integer, ID of a point of interest
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Event successfully created. |
  | 400  | Bad Request   | Invalid input data, such as missing required fields or invalid IDs. |
  | 403  | Forbidden     | User is not authorized to assign the event to the specified households. |
  | 404  | Not Found     | Resource not found (e.g., invalid household, attendee, or tag IDs). |

### 2. Edit Event
- **Description**: Updates an existing event's details. Only the author can make changes, and only provided fields are updated.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "title": "Updated Picnic",              // Optional: String, minimum length 1 if provided
    "description": "Revised details",       // Optional: String, minimum length 1 if provided
    "start_time": "2025-09-01T11:00:00",    // Optional: ISO 8601 datetime string
    "end_time": "2025-09-01T13:00:00",      // Optional: ISO 8601 datetime string
    "project_id": 124,                      // Optional: Positive integer, ID of an associated project
    "recurrence_interval": 2,               // Optional: Positive integer, used with recurrence_unit
    "households": [1],                      // Optional: List of positive integers, household IDs; must not be empty if provided
    "attendees": [101],                     // Optional: List of positive integers, member IDs
    "tags": [201],                          // Optional: List of positive integers, tag IDs
    "recurrence_unit": "WEEKLY",            // Optional: Enum value (e.g., "NONE", "DAILY")
    "visibility": "PRIVATE",                // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "point_of_interest_id": 302             // Optional: Positive integer, ID of a point of interest
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Event successfully updated. |
  | 400  | Bad Request   | Invalid input data, such as invalid IDs or empty households list. |
  | 403  | Forbidden     | User is not the author or cannot access the event's households. |
  | 404  | Not Found     | Event does not exist or is not accessible. |

### 3. Delete Event
- **Description**: Deletes an existing event. Only the author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Event successfully deleted. |
  | 403  | Forbidden     | User is not the author. |
  | 404  | Not Found     | Event does not exist or is not accessible. |

### 4. Search Events
- **Description**: Searches for events based on provided criteria within the user's accessible households. If an ID is specified, it returns a single event; otherwise, it returns all matching events.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "title": "Picnic",                      // Optional: String, minimum length 1 if provided
    "description": "Outdoor",               // Optional: String, minimum length 1 if provided
    "id": 123,                              // Optional: Positive integer, specific event ID to search
    "author_id": 101,                       // Optional: Positive integer, ID of the event author
    "project_id": 124,                      // Optional: Positive integer, ID of an associated project
    "start_time": "2025-09-01T10:00:00",    // Optional: ISO 8601 datetime string
    "recurrence_unit": "NONE",              // Optional: Enum value (e.g., "NONE", "DAILY")
    "visibility": "PUBLIC",                 // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "end_time": "2025-09-01T12:00:00",      // Optional: ISO 8601 datetime string
    "point_of_interest_id": 301,            // Optional: Positive integer, ID of a point of interest
    "recurrence_interval": 1,               // Optional: Positive integer, used with recurrence_unit
    "households": [1, 2],                   // Optional: List of positive integers, household IDs to filter by
    "attendees": [101, 102],                // Optional: List of positive integers, member IDs to filter by
    "tags": [201, 202]                      // Optional: List of positive integers, tag IDs to filter by
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching events returned. |
  | 404  | Not Found     | No events match the search criteria, or a specific event ID was not found. |

### 5. Add Attendee to Event
- **Description**: Adds a member as an attendee to an existing event. Only the event author or the attendee themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "member_id": 101                       // Required: Positive integer, ID of the member to add as attendee
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Attendee successfully added. |
  | 400  | Bad Request   | Member is already an attendee or invalid input. |
  | 403  | Forbidden     | User is not authorized to add the attendee. |
  | 404  | Not Found     | Event or member does not exist. |

### 6. Delete Attendee from Event
- **Description**: Removes a member from an event's attendee list. Only the event author or the attendee themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Attendee successfully removed. |
  | 400  | Bad Request   | Member is not an attendee. |
  | 403  | Forbidden     | User is not authorized to remove the attendee. |
  | 404  | Not Found     | Event or member does not exist. |

## Error Handling
When using the Events endpoints, common errors may occur due to invalid input, authorization issues, or resource conflicts. Here are some typical scenarios and troubleshooting steps:
- **400 Bad Request**: This often results from invalid data, such as missing required fields or incorrect ID formats. Check the request body for completeness and ensure all IDs reference existing resources. Validate data types and constraints before sending requests.
- **403 Forbidden**: Indicates a lack of permission, such as attempting to edit an event not authored by the user or assigning to inaccessible households. Verify user authentication and ensure the user has the necessary household membership.
- **404 Not Found**: Occurs when the specified event, member, household, or other resource does not exist or is not accessible. Confirm resource IDs are correct and the user has access rights.
- **General Troubleshooting**: Always include error details in logs for debugging. If persistent issues arise, review authentication tokens and ensure the household is selected in the session.

## Tips and Tricks
- Use the search endpoint with optional filters to efficiently retrieve specific events, reducing the need for multiple calls.
- When creating or updating events, specify households explicitly to avoid defaulting to the current household, ensuring accurate sharing.
- Leverage recurrence fields for repeating events to minimize redundant entries, but test recurrence logic in non-critical scenarios first.
- For attendee management, use add and delete endpoints separately to maintain control and avoid overwriting data with full updates.
- Monitor response codes closely to handle errors gracefully in your application, improving user experience.