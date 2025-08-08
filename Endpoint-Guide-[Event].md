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
The following summarizes changes to the Events API based on the last three commits that modified the relevant files. Changes are presented in reverse chronological order, focusing on aspects that affect API usage.

- **August 03, 2025**:
  - **Breaking Change:** Endpoint paths for updating, deleting, and managing attendees have been updated to include a trailing slash (e.g., `/events/{event_id}/`). This requires updates to client requests to avoid errors.
  - Minor updates to endpoint paths for improved consistency.

- **July 11, 2025**:
  - Minor docstring correction in the create event endpoint for better readability; no changes to functionality or usage.

- **July 11, 2025**:
  - Minor docstring correction in the create event endpoint for better readability; no changes to functionality or usage.

## Overview
The Events endpoint enables users to manage events within their households, facilitating scheduling, coordination, and organization of activities. It supports creating, updating, deleting, searching, and managing event attendees, which helps streamline shared calendars and group planning.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Event
- **Description**: This endpoint allows users to create a new event, specifying details such as title, time, and optional associations like households, attendees, and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body Example**: A JSON object with all possible attributes. Required fields must be provided, while optional fields can be omitted.
  ```jsonc
  {
    "title":              "Example Event",          // Required: String, minimum length 1
    "start_time":         "2023-10-01T10:00:00",    // Required: ISO 8601 datetime string
    "recurrence_unit":    "NONE",                   // Required: Enum value (e.g., "NONE", "DAILY"), defaults to "NONE"
    "visibility":         "PUBLIC",                 // Required: Enum value (e.g., "PUBLIC", "PRIVATE"), defaults to "PUBLIC"
    "description":        "Optional event details", // Optional: String
    "project_id":         123,                      // Optional: Positive integer, ID of associated project
    "recurrence_interval": 1,                       // Optional: Positive integer, interval for recurrence
    "households":         [1, 2],                   // Optional: List of positive integers, IDs of households
    "attendees":          [3, 4],                   // Optional: List of positive integers, IDs of attendees
    "tags":               [5, 6],                   // Optional: List of positive integers, IDs of tags
    "end_time":           "2023-10-01T12:00:00",    // Optional: ISO 8601 datetime string
    "point_of_interest_id": 7                       // Optional: Positive integer, ID of point of interest
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 201  | Created       | Event successfully created               |
  | 400  | Bad Request   | Invalid input data, such as missing required fields or invalid IDs |
  | 403  | Forbidden     | User not authorized to create the event  |
  | 404  | Not Found     | Resource not found (e.g., invalid household) |

### 2. Edit Event
- **Description**: This endpoint allows users to update an existing event's details, such as title or associated entities, with only provided fields being modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body Example**: A JSON object with optional attributes that can be updated.
  ```jsonc
  {
    "title":               "Updated Event Title",    // Optional: String, minimum length 1
    "description":         "Updated description",    // Optional: String
    "start_time":          "2023-10-01T11:00:00",    // Optional: ISO 8601 datetime string
    "end_time":            "2023-10-01T13:00:00",    // Optional: ISO 8601 datetime string
    "project_id":          124,                      // Optional: Positive integer, ID of associated project
    "recurrence_interval": 2,                        // Optional: Positive integer, interval for recurrence
    "households":          [1, 3],                   // Optional: List of positive integers, IDs of households
    "attendees":           [3, 5],                   // Optional: List of positive integers, IDs of attendees
    "tags":                [5, 7],                   // Optional: List of positive integers, IDs of tags
    "recurrence_unit":     "DAILY",                  // Optional: Enum value (e.g., "NONE", "DAILY")
    "visibility":          "PRIVATE",                // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "point_of_interest_id": 8                        // Optional: Positive integer, ID of point of interest
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 200  | OK            | Event successfully updated               |
  | 400  | Bad Request   | Invalid input data or empty households list |
  | 403  | Forbidden     | User not authorized to edit the event    |
  | 404  | Not Found     | Event not found or not accessible        |

### 3. Delete Event
- **Description**: This endpoint allows users to delete an existing event.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 204  | No Content    | Event successfully deleted               |
  | 403  | Forbidden     | User not authorized to delete the event  |
  | 404  | Not Found     | Event not found or not accessible        |

### 4. Search Events
- **Description**: This endpoint allows users to search for events based on various criteria, returning a list of matching events accessible to the user.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search
  ```
- **Request Body Example**: A JSON object with optional search filters.
  ```jsonc
  {
    "title":               "Event Search",           // Optional: String to match event title
    "description":         "Search description",     // Optional: String to match event description
    "id":                  123,                      // Optional: Positive integer, specific event ID
    "author_id":           456,                      // Optional: Positive integer, ID of event author
    "project_id":          789,                      // Optional: Positive integer, ID of associated project
    "start_time":          "2023-10-01T10:00:00",    // Optional: ISO 8601 datetime string
    "recurrence_unit":     "NONE",                   // Optional: Enum value (e.g., "NONE", "DAILY")
    "visibility":          "PUBLIC",                 // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "end_time":            "2023-10-01T12:00:00",    // Optional: ISO 8601 datetime string
    "point_of_interest_id": 10,                      // Optional: Positive integer, ID of point of interest
    "recurrence_interval": 1,                        // Optional: Positive integer, recurrence interval
    "households":          [1, 2],                   // Optional: List of positive integers, household IDs
    "attendees":           [3, 4],                   // Optional: List of positive integers, attendee IDs
    "tags":                [5, 6]                    // Optional: List of positive integers, tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 200  | OK            | List of matching events returned         |
  | 400  | Bad Request   | Invalid search criteria                  |
  | 404  | Not Found     | Specific event ID not found              |

### 5. Add Attendee to Event
- **Description**: This endpoint allows users to add an attendee to an existing event.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body Example**: A JSON object specifying the member ID to add.
  ```jsonc
  {
    "member_id": 123                               // Required: Positive integer, ID of the member to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 201  | Created       | Attendee successfully added              |
  | 400  | Bad Request   | Member already an attendee or invalid ID |
  | 403  | Forbidden     | User not authorized to add attendee      |
  | 404  | Not Found     | Event or member not found                |

### 6. Delete Attendee from Event
- **Description**: This endpoint allows users to remove an attendee from an existing event.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 204  | No Content    | Attendee successfully removed            |
  | 400  | Bad Request   | Member not an attendee or invalid ID     |
  | 403  | Forbidden     | User not authorized to remove attendee   |
  | 404  | Not Found     | Event or member not found                |

## Error Handling
When using the Events endpoints, common errors may occur due to invalid input, authorization issues, or resource conflicts. Here are some typical scenarios and troubleshooting steps:

- **400 Bad Request**: This often results from invalid data, such as missing required fields, incorrect data types, or invalid IDs (e.g., non-existent household or member IDs). Ensure all required fields are provided and IDs are valid by verifying them against existing resources before sending requests.
- **403 Forbidden**: Indicates a lack of permission, such as attempting to modify an event not owned by the user or assigning to unauthorized households. Confirm the user is the event author or has the necessary access rights.
- **404 Not Found**: Occurs when the specified event, member, or other resource does not exist or is not accessible. Double-check resource IDs and ensure the user has access to the associated households.
- **General Troubleshooting**: Always include complete and correctly formatted data in requests. If errors persist, review the response details for specific messages and consult the authentication process in the Security Guide to ensure proper login and household selection.

## Tips and Tricks
- Use the search endpoint with various filters to efficiently retrieve specific events, reducing the need for multiple requests.
- When creating or updating events, validate IDs for households, attendees, and tags in advance to avoid common 400 errors.
- Leverage optional fields like recurrence and visibility to automate event management and control access.
- For bulk operations, consider using the search endpoint first to list events, then apply updates or deletions as needed.
- Monitor response codes closely to handle errors gracefully in your application, improving user experience.