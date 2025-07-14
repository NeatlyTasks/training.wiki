## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create an Event](#1-create-an-event)
  - [2. Update an Event](#2-update-an-event)
  - [3. Delete an Event](#3-delete-an-event)
  - [4. Search for Events](#4-search-for-events)
  - [5. Add an Attendee to an Event](#5-add-an-attendee-to-an-event)
  - [6. Remove an Attendee from an Event](#6-remove-an-attendee-from-an-event)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Events API based on the last 5 commits affecting the API or schema files, presented in reverse chronological order by commit date. Changes are described in terms of their impact on using the API, with breaking changes explicitly marked.

- **July 14, 2025**
  - Minor update to documentation in the event creation schema; no functional changes to API usage.

- **July 11, 2025**
  - Minor corrections to documentation in the API and schemas; no functional changes.

- **July 7, 2025**
  - **Breaking Change:** Modified the API and schemas to support multiple households per event, adding a "households" field to creation, update, and search requests. This requires updates to request bodies and handling of responses to accommodate lists of household IDs instead of a single household association.

## Overview
The Events endpoint enables users to manage events within their households, facilitating scheduling, updates, and collaboration. This includes creating events with details like titles, times, and attendees, as well as searching and modifying existing events. Benefits include streamlined organization for group activities and easy integration with other features.

For authentication details, see the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Events API. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create an Event
- **Description**: This endpoint allows users to create a new event, specifying details such as title, time, and associated entities like households, attendees, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body Example**: A JSON object based on the EventCreate schema. The `title` and `start_time` are required, while other fields are optional.
  ```jsonc
  {
    "title":               "Family Gathering",       // Required: The title of the event (string, min length 1)
    "start_time":          "2025-01-01T10:00:00",    // Required: The start time in ISO 8601 format
    "recurrence_unit":     "NONE",                   // Optional: Recurrence unit (e.g., "DAILY", "WEEKLY"), defaults to "NONE"
    "visibility":          "PUBLIC",                 // Optional: Visibility setting (e.g., "PUBLIC", "PRIVATE"), defaults to "PUBLIC"
    "description":         "A fun family event",     // Optional: Description of the event (string, min length 1)
    "project_id":          123,                      // Optional: ID of an associated project (positive integer)
    "recurrence_interval": 1,                        // Optional: Interval for recurrence (positive integer)
    "households":          [1, 2],                   // Optional: List of household IDs (array of positive integers)
    "attendees":           [3, 4],                   // Optional: List of member IDs to attend (array of positive integers)
    "tags":                [5, 6],                   // Optional: List of tag IDs (array of positive integers)
    "end_time":            "2025-01-01T12:00:00",    // Optional: The end time in ISO 8601 format
    "point_of_interest_id": 7                        // Optional: ID of a point of interest (positive integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 201  | Created   | Event was successfully created |
  | 400  | Bad Request | Invalid input data, such as missing required fields or invalid IDs |
  | 403  | Forbidden | User not authorized, e.g., attempting to assign to inaccessible households |
  | 404  | Not Found | Resource not found, though rare for creation |

### 2. Update an Event
- **Description**: This endpoint allows users to update an existing event's details, such as changing the title, time, or associated entities, with only provided fields being modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body Example**: A JSON object based on the EventUpdate schema. All fields are optional to support partial updates.
  ```jsonc
  {
    "title":               "Updated Event Title",    // Optional: The title of the event (string, min length 1)
    "description":         "Updated description",    // Optional: Description of the event (string, min length 1)
    "start_time":          "2025-01-01T11:00:00",    // Optional: The start time in ISO 8601 format
    "end_time":            "2025-01-01T13:00:00",    // Optional: The end time in ISO 8601 format
    "project_id":          124,                      // Optional: ID of an associated project (positive integer)
    "recurrence_interval": 2,                        // Optional: Interval for recurrence (positive integer)
    "households":          [2, 3],                   // Optional: List of household IDs (array of positive integers)
    "attendees":           [4, 5],                   // Optional: List of member IDs to attend (array of positive integers)
    "tags":                [6, 7],                   // Optional: List of tag IDs (array of positive integers)
    "recurrence_unit":     "WEEKLY",                 // Optional: Recurrence unit (e.g., "DAILY", "WEEKLY")
    "visibility":          "PRIVATE",                // Optional: Visibility setting (e.g., "PUBLIC", "PRIVATE")
    "point_of_interest_id": 8                        // Optional: ID of a point of interest (positive integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 200  | OK        | Event was successfully updated |
  | 400  | Bad Request | Invalid input data, e.g., empty households list or invalid IDs |
  | 403  | Forbidden | User not authorized to edit the event or assign to inaccessible households |
  | 404  | Not Found | Event does not exist or is not accessible |

### 3. Delete an Event
- **Description**: This endpoint allows users to delete an existing event from the system.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 204  | No Content | Event was successfully deleted |
  | 403  | Forbidden | User not authorized to delete the event |
  | 404  | Not Found | Event does not exist or is not accessible |

### 4. Search for Events
- **Description**: This endpoint allows users to search for events based on various criteria, returning a list of matching events accessible to the user.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search
  ```
- **Request Body Example**: A JSON object based on the EventSearch schema. All fields are optional for flexible filtering.
  ```jsonc
  {
    "title":               "Search Term",            // Optional: Filter by event title (string, min length 1)
    "description":         "Keyword",                // Optional: Filter by description (string, min length 1)
    "id":                  123,                      // Optional: Filter by specific event ID (positive integer)
    "author_id":           456,                      // Optional: Filter by author ID (positive integer)
    "project_id":          789,                      // Optional: Filter by project ID (positive integer)
    "start_time":          "2025-01-01T10:00:00",    // Optional: Filter by start time in ISO 8601 format
    "recurrence_unit":     "DAILY",                  // Optional: Filter by recurrence unit (e.g., "DAILY", "WEEKLY")
    "visibility":          "PUBLIC",                 // Optional: Filter by visibility (e.g., "PUBLIC", "PRIVATE")
    "end_time":            "2025-01-01T12:00:00",    // Optional: Filter by end time in ISO 8601 format
    "point_of_interest_id": 10,                      // Optional: Filter by point of interest ID (positive integer)
    "recurrence_interval": 1,                        // Optional: Filter by recurrence interval (positive integer)
    "households":          [1, 2],                   // Optional: Filter by list of household IDs (array of positive integers)
    "attendees":           [3, 4],                   // Optional: Filter by list of attendee IDs (array of positive integers)
    "tags":                [5, 6]                    // Optional: Filter by list of tag IDs (array of positive integers)
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 200  | OK        | List of events matching the search criteria |
  | 400  | Bad Request | Invalid input data in the search criteria |
  | 404  | Not Found | Specific event ID searched but not found |

### 5. Add an Attendee to an Event
- **Description**: This endpoint allows users to add a member as an attendee to an existing event.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body Example**: A JSON object based on the AttendeeAdd schema. The `member_id` is required.
  ```jsonc
  {
    "member_id": 123                               // Required: ID of the member to add (positive integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 201  | Created   | Attendee was successfully added to the event |
  | 400  | Bad Request | Member is already an attendee or invalid input |
  | 403  | Forbidden | User not authorized to add the attendee |
  | 404  | Not Found | Event or member does not exist |

### 6. Remove an Attendee from an Event
- **Description**: This endpoint allows users to remove a member from an event's attendee list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 204  | No Content | Attendee was successfully removed from the event |
  | 400  | Bad Request | Member is not an attendee or invalid input |
  | 403  | Forbidden | User not authorized to remove the attendee |
  | 404  | Not Found | Event or member does not exist |

## Error Handling
When using the Events API, common errors may occur due to invalid input, authorization issues, or resource conflicts. Here are some typical errors and troubleshooting steps:
- **400 Bad Request**: This often results from invalid data, such as non-existent IDs for households, attendees, or tags. Ensure all provided IDs are correct and exist in the system before making requests. Check the response detail for specific invalid fields.
- **403 Forbidden**: Indicates a lack of permission, such as attempting to modify an event not owned by the user or assigning to unauthorized households. Verify that the user is the event author or has access to the specified households.
- **404 Not Found**: Occurs when the event or related entities (e.g., members, households) do not exist or are inaccessible. Confirm the event ID and ensure the user has access to the associated households before proceeding.
- Always review the response body for detailed error messages, which provide clues for debugging. If persistent, ensure authentication is valid and the user's household context is set.

## Tips and Tricks
- Use the search endpoint with optional filters to efficiently retrieve specific events, reducing the need for multiple requests.
- When creating or updating events, validate IDs for households, attendees, and tags in advance to avoid common 400 errors and improve request success rates.
- Leverage default values for fields like recurrence and visibility to simplify requests when those details are not critical.
- For bulk operations, consider chaining requests (e.g., create an event then add attendees) but handle potential errors sequentially to maintain data integrity.
- Monitor response codes closely; successful creations return 201, which can be used to confirm and store the new event ID for future references.