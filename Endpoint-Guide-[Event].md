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
This section summarizes key changes to the Events API based on the last three commits that modified the relevant API and schema files. Changes are listed in reverse chronological order, focusing on aspects that affect API usage. Breaking changes are marked explicitly.

- **August 3, 2025**:
  - Added trailing slashes to all event endpoint paths for consistency. **Breaking Change:** Clients must update their requests to include trailing slashes (e.g., use `/events/{event_id}/` instead of `/events/{event_id}`) to avoid routing errors.
- **July 11, 2025**:
  - Updated documentation in the create event endpoint; no changes to functionality or schema.
  - Minor documentation fix in the create event endpoint; no impact on API behavior.

## Overview
The Events API allows users to manage events within the Neatly system, facilitating scheduling, collaboration, and organization across households. It supports creating, updating, searching, and managing event details such as attendees and tags, making it easier to coordinate activities and reminders.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with events. Each endpoint is designed for standard HTTP usage, with requirements for authentication, request formats, and expected responses.

### 1. Create Event
- **Description**: This endpoint creates a new event, allowing users to specify details like title, time, and associated entities such as households, attendees, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "title": "Family Picnic",               // Required: String, minimum length 1
    "start_time": "2025-09-01T10:00:00",    // Required: ISO 8601 datetime string
    "recurrence_unit": "NONE",              // Required: Enum value (e.g., "NONE", "DAILY"), defaults to "NONE"
    "visibility": "PUBLIC",                 // Required: Enum value (e.g., "PUBLIC", "PRIVATE"), defaults to "PUBLIC"
    "description": "A fun outdoor gathering", // Optional: String, minimum length 1
    "project_id": 123,                      // Optional: Positive integer, ID of an associated project
    "recurrence_interval": 1,               // Optional: Positive integer, used with recurrence_unit
    "households": [1, 2],                   // Optional: List of positive integers, household IDs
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
  | 403  | Forbidden     | User is not authorized to create the event in the specified households. |
  | 404  | Not Found     | Referenced entities (e.g., households, attendees) do not exist. |

### 2. Edit Event
- **Description**: This endpoint updates an existing event's details, allowing modifications to fields like title, time, or associated entities, based on the provided data.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}/
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints; all fields are optional for partial updates):
  ```jsonc
  {
    "title": "Updated Family Picnic",       // Optional: String, minimum length 1
    "description": "Revised details",       // Optional: String, minimum length 1
    "start_time": "2025-09-01T11:00:00",    // Optional: ISO 8601 datetime string
    "end_time": "2025-09-01T13:00:00",      // Optional: ISO 8601 datetime string
    "project_id": 124,                      // Optional: Positive integer, ID of an associated project
    "recurrence_interval": 2,               // Optional: Positive integer, used with recurrence_unit
    "households": [1],                      // Optional: List of positive integers, household IDs (must not be empty if provided)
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
  | 403  | Forbidden     | User is not the event author or cannot access/modify the specified households. |
  | 404  | Not Found     | Event does not exist or is not accessible to the user. |

### 3. Delete Event
- **Description**: This endpoint deletes an existing event, removing it from the system.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/
  ```
- **Request Body**: No request body is needed, as the event ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Event successfully deleted. |
  | 403  | Forbidden     | User is not the event author. |
  | 404  | Not Found     | Event does not exist or is not accessible to the user. |

### 4. Search Events
- **Description**: This endpoint searches for events based on provided criteria, returning a list of matching events accessible to the user.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search/
  ```
- **Request Body Example** (JSON format with comments indicating optional fields and constraints; all fields are optional for flexible filtering):
  ```jsonc
  {
    "title": "Picnic",                  // Optional: String, minimum length 1, for title matching
    "description": "Outdoor",           // Optional: String, minimum length 1, for description matching
    "id": 123,                          // Optional: Positive integer, specific event ID to retrieve
    "author_id": 101,                   // Optional: Positive integer, ID of the event author
    "project_id": 124,                  // Optional: Positive integer, ID of an associated project
    "start_time": "2025-09-01T10:00:00",// Optional: ISO 8601 datetime string, for start time filtering
    "recurrence_unit": "DAILY",         // Optional: Enum value (e.g., "NONE", "DAILY"), for recurrence filtering
    "visibility": "PUBLIC",             // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), for visibility filtering
    "end_time": "2025-09-01T12:00:00",  // Optional: ISO 8601 datetime string, for end time filtering
    "point_of_interest_id": 301,        // Optional: Positive integer, ID of a point of interest
    "recurrence_interval": 1,           // Optional: Positive integer, for recurrence interval filtering
    "households": [1, 2],               // Optional: List of positive integers, household IDs to filter by
    "attendees": [101, 102],            // Optional: List of positive integers, member IDs to filter by
    "tags": [201, 202]                  // Optional: List of positive integers, tag IDs to filter by
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching events returned. |
  | 400  | Bad Request   | Invalid search criteria provided. |
  | 404  | Not Found     | No events match the search, or a specific event ID was not found. |

### 5. Add Attendee to Event
- **Description**: This endpoint adds a member as an attendee to an existing event.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees/
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "member_id": 101                     // Required: Positive integer, ID of the member to add as attendee
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Attendee successfully added to the event. |
  | 400  | Bad Request   | Member is already an attendee or invalid input. |
  | 403  | Forbidden     | User is not the event author or the attendee being added. |
  | 404  | Not Found     | Event or member does not exist or is not accessible. |

### 6. Delete Attendee from Event
- **Description**: This endpoint removes a member from an event's attendee list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}/
  ```
- **Request Body**: No request body is needed, as the event ID and member ID are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Attendee successfully removed from the event. |
  | 400  | Bad Request   | Member is not an attendee of the event. |
  | 403  | Forbidden     | User is not the event author or the attendee being removed. |
  | 404  | Not Found     | Event or member does not exist or is not accessible. |

## Error Handling
When using the Events API, common errors may occur due to invalid input, authorization issues, or resource conflicts. Here are some typical scenarios and troubleshooting steps:
- **400 Bad Request**: This often results from invalid data, such as missing required fields or incorrect ID formats. Ensure all request bodies match the schema, and verify that IDs reference existing entities by first retrieving them via search or other endpoints.
- **403 Forbidden**: Indicates a lack of permissions, such as attempting to modify an event not owned by the user or accessing unauthorized households. Confirm the user is logged in with the correct household selected and has the necessary role.
- **404 Not Found**: Occurs when an event, member, or other referenced entity does not exist. Use the search endpoint to verify entity existence before performing actions, and handle responses gracefully in your application.
- **General Advice**: Always check response details for specific error messages, which provide clues about the issue. Implement retry logic with exponential backoff for transient errors, and validate user input on the client side to reduce invalid requests.

## Tips and Tricks
To make the most of the Events API, consider the following best practices:
- Use the search endpoint with optional filters to efficiently retrieve specific events, reducing the need for multiple calls.
- When creating or updating events, provide complete data in the request body to avoid partial failures; use optional fields strategically for flexibility.
- Handle ID references carefully by cross-referencing with other APIs (e.g., Households or Members) to ensure validity before submission.
- For recurring events, test with different recurrence units and intervals to understand how they affect event behavior in your application.
- Monitor response codes and error details to build robust error handling, improving user experience in case of failures.