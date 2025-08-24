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
This section summarizes key changes to the Events API based on the last three commits that affected the API and related schemas. Changes are listed in reverse chronological order, focusing on how they impact API usage.

- **August 24, 2025**:
  - Updated documentation in the event model; no changes to API behavior or schemas.
- **August 3, 2025**:
  - Minor update to model formatting; no impact on API usage.
  - **Breaking Change:** Modified endpoint paths to include trailing slashes (e.g., changed from `/events/{event_id}` to `/events/{event_id}/`); requires updates to API calls to maintain compatibility.
- **August 3, 2025**:
  - Fixed documentation in API endpoints; no functional changes.

## Overview
The Events API allows users to manage events within the Neatly system, facilitating scheduling, collaboration, and organization across households. It supports creating, updating, searching, and managing attendees for events, which can include details like titles, times, and associations with other entities. This helps users coordinate activities efficiently and share information securely.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with events. Each endpoint is designed for standard CRUD operations and specific actions like searching or managing attendees.

### 1. Create Event
- **Description**: Creates a new event with the provided details. The event can be associated with households, attendees, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body Example** (JSON format with comments):
  ```jsonc
  {
    "title": "Team Meeting",               // Required: String, minimum length 1
    "start_time": "2025-09-01T10:00:00",   // Required: ISO 8601 datetime string
    "recurrence_unit": "NONE",            // Required: Enum value (e.g., "NONE", "DAILY"), defaults to "NONE"
    "visibility": "PUBLIC",               // Required: Enum value (e.g., "PUBLIC", "PRIVATE"), defaults to "PUBLIC"
    "description": "Discuss project updates", // Optional: String, minimum length 1
    "project_id": 123,                    // Optional: Positive integer, ID of associated project
    "recurrence_interval": 1,             // Optional: Positive integer, interval for recurrence
    "households": [1, 2],                 // Optional: List of positive integers, household IDs
    "attendees": [101, 102],              // Optional: List of positive integers, member IDs
    "tags": [201, 202],                   // Optional: List of positive integers, tag IDs
    "end_time": "2025-09-01T11:00:00",    // Optional: ISO 8601 datetime string
    "point_of_interest_id": 301           // Optional: Positive integer, ID of point of interest
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Event successfully created. |
  | 400  | Bad Request   | Invalid input data, such as missing required fields or invalid IDs. |
  | 403  | Forbidden     | User not authorized to create the event in specified households. |
  | 404  | Not Found     | Referenced entities (e.g., households, attendees) do not exist. |

### 2. Edit Event
- **Description**: Updates an existing event with the provided details. Only the fields included in the request are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body Example** (JSON format with comments):
  ```jsonc
  {
    "title": "Updated Team Meeting",      // Optional: String, minimum length 1
    "description": "Revised agenda",      // Optional: String, minimum length 1
    "start_time": "2025-09-01T11:00:00",  // Optional: ISO 8601 datetime string
    "end_time": "2025-09-01T12:00:00",    // Optional: ISO 8601 datetime string
    "project_id": 124,                    // Optional: Positive integer, ID of associated project
    "recurrence_interval": 2,             // Optional: Positive integer, interval for recurrence
    "households": [1],                    // Optional: List of positive integers, household IDs
    "attendees": [101],                   // Optional: List of positive integers, member IDs
    "tags": [201],                        // Optional: List of positive integers, tag IDs
    "recurrence_unit": "WEEKLY",          // Optional: Enum value (e.g., "NONE", "DAILY")
    "visibility": "PRIVATE",              // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "point_of_interest_id": 302           // Optional: Positive integer, ID of point of interest
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Event successfully updated. |
  | 400  | Bad Request   | Invalid input data or empty households list. |
  | 403  | Forbidden     | User not authorized to edit the event or assign to inaccessible households. |
  | 404  | Not Found     | Event does not exist or is not accessible to the user. |

### 3. Delete Event
- **Description**: Deletes an existing event. Only the event author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body**: No request body is needed, as the event ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Event successfully deleted. |
  | 403  | Forbidden     | User not authorized to delete the event. |
  | 404  | Not Found     | Event does not exist or is not accessible. |

### 4. Search Events
- **Description**: Searches for events based on provided criteria, returning a list of matching events accessible to the user.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search
  ```
- **Request Body Example** (JSON format with comments):
  ```jsonc
  {
    "title": "Meeting",                   // Optional: String, minimum length 1, for title matching
    "description": "Project",             // Optional: String, minimum length 1, for description matching
    "id": 123,                            // Optional: Positive integer, specific event ID to search
    "author_id": 101,                     // Optional: Positive integer, ID of the event author
    "project_id": 124,                    // Optional: Positive integer, ID of associated project
    "start_time": "2025-09-01T10:00:00",  // Optional: ISO 8601 datetime string, for start time filtering
    "recurrence_unit": "DAILY",           // Optional: Enum value (e.g., "NONE", "DAILY")
    "visibility": "PUBLIC",               // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "end_time": "2025-09-01T12:00:00",    // Optional: ISO 8601 datetime string, for end time filtering
    "point_of_interest_id": 301,          // Optional: Positive integer, ID of point of interest
    "recurrence_interval": 1,             // Optional: Positive integer, for recurrence interval filtering
    "households": [1, 2],                 // Optional: List of positive integers, household IDs to filter by
    "attendees": [101, 102],              // Optional: List of positive integers, attendee IDs to filter by
    "tags": [201, 202]                    // Optional: List of positive integers, tag IDs to filter by
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching events returned. |
  | 400  | Bad Request   | Invalid search criteria provided. |
  | 404  | Not Found     | No events found matching the criteria, especially if a specific ID is searched. |

### 5. Add Attendee to Event
- **Description**: Adds a specified member as an attendee to an existing event. Only the event author or the attendee themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body Example** (JSON format with comments):
  ```jsonc
  {
    "member_id": 101                      // Required: Positive integer, ID of the member to add as attendee
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Attendee successfully added to the event. |
  | 400  | Bad Request   | Member is already an attendee or invalid input. |
  | 403  | Forbidden     | User not authorized to add the attendee. |
  | 404  | Not Found     | Event or member does not exist. |

### 6. Delete Attendee from Event
- **Description**: Removes a specified member from the attendees of an existing event. Only the event author or the attendee themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body**: No request body is needed, as the event ID and member ID are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Attendee successfully removed from the event. |
  | 400  | Bad Request   | Member is not an attendee or invalid input. |
  | 403  | Forbidden     | User not authorized to remove the attendee. |
  | 404  | Not Found     | Event or member does not exist. |

## Error Handling
When using the Events API, common errors may occur due to invalid input, authorization issues, or missing resources. Here are some typical scenarios and troubleshooting steps:
- **400 Bad Request**: This often results from invalid data, such as non-existent IDs or missing required fields. Check the request body for accuracy and ensure all IDs reference valid entities. Validate data types and constraints before sending requests.
- **403 Forbidden**: Indicates a lack of permission, such as attempting to modify an event not owned by the user or assigning to unauthorized households. Verify user authentication and ensure the user has the correct household context.
- **404 Not Found**: Occurs when the specified event, member, household, or other referenced entity does not exist or is inaccessible. Confirm IDs are correct and the user has access to the resources.
- **General Advice**: Always handle errors by parsing the response details for specific messages. If issues persist, ensure the API call includes proper authentication and review the [Security Guide](Endpoint-Guide-[Security]) for token management.

## Tips and Tricks
- Use the search endpoint effectively by combining multiple filters (e.g., by title, date, or tags) to retrieve precise results without unnecessary data.
- When creating or updating events, include optional fields like recurrence settings to automate scheduling, but test with simple cases first to avoid errors.
- For managing attendees, consider using the add and delete endpoints separately for granular control, rather than updating the entire event.
- Cache event data locally if your application frequently reads events to reduce API calls, but refresh caches when events are modified.
- Always validate user input on the client side to prevent common errors like invalid dates or IDs before sending requests to the API.