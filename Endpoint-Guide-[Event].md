## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Event](#1-create-event)
  - [2. Update Event](#2-update-event)
  - [3. Delete Event](#3-delete-event)
  - [4. Search Events](#4-search-events)
  - [5. Add Attendee to Event](#5-add-attendee-to-event)
  - [6. Delete Attendee from Event](#6-delete-attendee-from-event)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Events endpoint enables users to manage events within their household, facilitating scheduling, sharing, and tracking of activities. This helps in coordinating family or group events efficiently, ensuring all members stay informed and organized.

For details on authentication, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with events. Each endpoint requires authentication to ensure data privacy and relevance.

### 1. Create Event
- **Description**: This endpoint allows users to create a new event associated with their household. It supports adding attendees and tags for better organization.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body Example**: The request body must include required fields and can optionally include others. Below is an example in JSON format with comments indicating requirements and constraints.
  ```jsonc
  {
    "title":              "Example Event",          // Required, string with minimum length of 1
    "start_time":         "2023-10-01T10:00:00",    // Required, datetime in ISO 8601 format
    "recurrence_unit":    "NONE",                   // Optional, default is "NONE"; possible values: "NONE", "DAILY", "WEEKLY", "MONTHLY", "YEARLY"
    "visibility":         "PUBLIC",                 // Optional, default is "PUBLIC"; possible values: "PUBLIC", "PRIVATE"
    "description":        "Event description",      // Optional, string with minimum length of 1
    "project_id":         123,                      // Optional, positive integer representing a project ID
    "recurrence_interval": 1,                       // Optional, positive integer
    "attendees":          [1, 2, 3],                // Optional, list of positive integers representing member IDs
    "tags":               [4, 5],                   // Optional, list of positive integers representing tag IDs
    "end_time":           "2023-10-01T12:00:00",    // Optional, datetime in ISO 8601 format
    "location":           "Conference Room"         // Optional, string
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Event was successfully created. |
  | 400  | Bad Request   | Invalid input, such as non-existent attendee or tag IDs. |

### 2. Update Event
- **Description**: This endpoint allows users to modify an existing event's details. Only the event author can make changes, and updates can be partial.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body Example**: All fields are optional, allowing for partial updates. The example shows possible fields with comments.
  ```jsonc
  {
    "title":               "Updated Event Title",   // Optional, string with minimum length of 1
    "description":         "Updated description",   // Optional, string with minimum length of 1
    "start_time":          "2023-10-01T11:00:00",   // Optional, datetime in ISO 8601 format
    "end_time":            "2023-10-01T13:00:00",   // Optional, datetime in ISO 8601 format
    "project_id":          456,                     // Optional, positive integer representing a project ID
    "recurrence_interval": 2,                       // Optional, positive integer
    "attendees":           [1, 2],                  // Optional, list of positive integers representing member IDs
    "tags":                [4],                     // Optional, list of positive integers representing tag IDs
    "recurrence_unit":     "WEEKLY",                // Optional, possible values: "NONE", "DAILY", "WEEKLY", "MONTHLY", "YEARLY"
    "visibility":          "PRIVATE",               // Optional, possible values: "PUBLIC", "PRIVATE"
    "location":            "New Location"           // Optional, string
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Event was successfully updated. |
  | 400  | Bad Request   | Invalid input, such as non-existent attendee or tag IDs. |
  | 403  | Forbidden     | User is not authorized to update the event. |
  | 404  | Not Found     | Event does not exist or is not in the user's household. |

### 3. Delete Event
- **Description**: This endpoint allows users to delete an existing event. Only the event author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Event was successfully deleted. |
  | 403  | Forbidden     | User is not authorized to delete the event. |
  | 404  | Not Found     | Event does not exist or is not in the user's household. |

### 4. Search Events
- **Description**: This endpoint allows users to search for events within their household based on various criteria. It returns a list of matching events or a single event if an ID is specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search/
  ```
- **Request Body Example**: All fields are optional for flexible filtering. The example includes possible search criteria with comments.
  ```jsonc
  {
    "title":               "Event Title",           // Optional, string with minimum length of 1 for exact match
    "description":         "Search description",    // Optional, string with minimum length of 1 for exact match
    "id":                  123,                     // Optional, positive integer for specific event ID
    "author_id":           456,                     // Optional, positive integer representing author ID
    "household_id":        789,                     // Optional, positive integer representing household ID (note: search is restricted to user's household)
    "project_id":          101,                     // Optional, positive integer representing project ID
    "start_time":          "2023-10-01T10:00:00",   // Optional, datetime in ISO 8601 format for exact match
    "recurrence_unit":     "WEEKLY",                // Optional, possible values: "NONE", "DAILY", "WEEKLY", "MONTHLY", "YEARLY"
    "visibility":          "PUBLIC",                // Optional, possible values: "PUBLIC", "PRIVATE"
    "end_time":            "2023-10-01T12:00:00",   // Optional, datetime in ISO 8601 format for exact match
    "location":            "Search Location",       // Optional, string for exact match
    "recurrence_interval": 1,                       // Optional, positive integer
    "attendees":           [{"id": 1, "name": "John"}], // Optional, list of member objects; use exact match (structure may vary based on API)
    "tags":                [4, 5]                   // Optional, list of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Events matching the search criteria were successfully returned. |
  | 404  | Not Found     | No events match the search criteria, such as when a specific ID is provided and not found. |

### 5. Add Attendee to Event
- **Description**: This endpoint allows users to add a member as an attendee to an existing event. Only the event author or the attendee themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body Example**: The request body requires the member ID to add.
  ```jsonc
  {
    "member_id": 123                              // Required, positive integer representing the member ID to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Attendee was successfully added to the event. |
  | 400  | Bad Request   | The member is already an attendee or invalid input. |
  | 403  | Forbidden     | User is not authorized to add attendees to this event. |
  | 404  | Not Found     | Event or member does not exist. |

### 6. Delete Attendee from Event
- **Description**: This endpoint allows users to remove a member from an event's attendees list. Only the event author or the attendee themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Attendee was successfully removed from the event. |
  | 400  | Bad Request   | The member is not an attendee or invalid input. |
  | 403  | Forbidden     | User is not authorized to remove attendees from this event. |
  | 404  | Not Found     | Event or member does not exist. |

## Error Handling
Common errors when using the Events endpoint include authentication issues, invalid input, and resource not found scenarios. Here are some typical HTTP error codes and troubleshooting steps:

- **400 Bad Request**: This occurs due to invalid data, such as non-existent IDs for attendees or tags. To troubleshoot, verify that all provided IDs are correct and exist in the system. Check the error detail for specific information on invalid fields.
  
- **403 Forbidden**: This indicates a lack of permission, such as attempting to edit or delete an event without being the author. Ensure you are authenticated as the correct user and have the necessary roles. Review the authentication process in the Security Guide.

- **404 Not Found**: This happens when the specified event or member does not exist or is not accessible in the user's household. Confirm the IDs are accurate and that the resource belongs to the current household. Double-check path parameters for typos.

Always handle errors gracefully in your application by parsing the response details and providing user-friendly messages.

## Tips and Tricks
- Use ISO 8601 format (e.g., "2023-10-01T10:00:00") for all datetime fields to ensure compatibility and avoid parsing errors.
- Validate IDs and data locally before sending requests to reduce error rates, such as checking that attendee and tag IDs are positive integers.
- For search operations, start with simple queries and gradually add filters to understand how criteria affect results.
- When managing attendees, consider using the add and remove endpoints for precision rather than updating the entire event.
- Cache responses when possible to improve performance, especially for frequent searches within the same household.
- Test endpoints with minimal required fields first to familiarize yourself with the API behavior.