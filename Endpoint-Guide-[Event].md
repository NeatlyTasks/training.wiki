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
This section summarizes changes to the Events API based on the last three commits that modified the API or schema files. Changes are presented in reverse chronological order, focusing on aspects that may affect API usage.

- **July 11, 2025**:
  - Updated documentation for the create event endpoint to improve clarity and correctness.

## Overview
The Events API enables users to manage events within their households, facilitating coordination for activities, reminders, and shared experiences. It supports creating, updating, deleting, searching, and managing attendees for events, promoting better organization and collaboration.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Events API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Event
- **Description**: Allows users to create a new event, optionally specifying households, attendees, and tags. If no households are provided, it defaults to the user's current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body**: The request body is required and should follow the EventCreate schema. Below is an example in JSON with comments indicating required and optional fields, aligned for readability.
  ```jsonc
  {
    "title":               "Family Picnic",          // Required: String with minimum length of 1
    "start_time":          "2025-07-15T10:00:00",    // Required: ISO 8601 datetime string
    "recurrence_unit":     "NONE",                   // Optional: Enum value (e.g., "NONE", "DAILY"), defaults to "NONE"
    "visibility":          "PUBLIC",                 // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), defaults to "PUBLIC"
    "description":         "A fun outdoor gathering",// Optional: String with minimum length of 1
    "project_id":          123,                      // Optional: Positive integer ID of a project
    "recurrence_interval": 1,                        // Optional: Positive integer for recurrence interval
    "households":          [1, 2],                   // Optional: List of positive integer household IDs, defaults to empty
    "attendees":           [101, 102],               // Optional: List of positive integer member IDs, defaults to empty
    "tags":                [201, 202],               // Optional: List of positive integer tag IDs, defaults to empty
    "end_time":            "2025-07-15T12:00:00",    // Optional: ISO 8601 datetime string for end time
    "point_of_interest_id": 301                      // Optional: Positive integer ID of a point of interest
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Event successfully created. |
  | 400  | Bad Request       | Invalid input, such as missing required fields or invalid IDs. |
  | 403  | Forbidden         | User is not authorized to create the event in the specified households. |

### 2. Edit Event
- **Description**: Enables users to update an existing event's details, with only the provided fields being modified. Only the event author can make changes.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body**: The request body is required and should follow the EventUpdate schema. All fields are optional to allow partial updates. Below is an example in JSON with comments.
  ```jsonc
  {
    "title":               "Updated Family Picnic",  // Optional: String with minimum length of 1
    "description":         "Revised details",        // Optional: String with minimum length of 1
    "start_time":          "2025-07-16T10:00:00",    // Optional: ISO 8601 datetime string
    "end_time":            "2025-07-16T12:00:00",    // Optional: ISO 8601 datetime string
    "project_id":          124,                      // Optional: Positive integer ID of a project
    "recurrence_interval": 2,                        // Optional: Positive integer for recurrence interval
    "households":          [2],                      // Optional: List of positive integer household IDs
    "attendees":           [101],                    // Optional: List of positive integer member IDs
    "tags":                [201],                    // Optional: List of positive integer tag IDs
    "recurrence_unit":     "WEEKLY",                 // Optional: Enum value (e.g., "NONE", "DAILY")
    "visibility":          "PRIVATE",                // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "point_of_interest_id": 302                      // Optional: Positive integer ID of a point of interest
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Event successfully updated. |
  | 400  | Bad Request       | Invalid input, such as empty households list or invalid IDs. |
  | 403  | Forbidden         | User is not the author or cannot access the specified households. |
  | 404  | Not Found         | Event does not exist or is not accessible. |

### 3. Delete Event
- **Description**: Allows users to delete an existing event. Only the event author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body**: No request body is needed, as the endpoint uses the event ID in the path for identification.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Event successfully deleted. |
  | 403  | Forbidden         | User is not the author. |
  | 404  | Not Found         | Event does not exist or is not accessible. |

### 4. Search Events
- **Description**: Enables users to search for events based on various criteria, returning a list of matching events within their accessible households.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search
  ```
- **Request Body**: The request body is required and should follow the EventSearch schema. All fields are optional for flexible filtering. Below is an example in JSON with comments.
  ```jsonc
  {
    "title":               "Picnic",                 // Optional: String with minimum length of 1 for title filter
    "description":         "Outdoor",                // Optional: String with minimum length of 1 for description filter
    "id":                  123,                      // Optional: Positive integer event ID; if provided, returns a single event
    "author_id":           101,                      // Optional: Positive integer author ID
    "project_id":          124,                      // Optional: Positive integer project ID
    "start_time":          "2025-07-15T10:00:00",    // Optional: ISO 8601 datetime string
    "recurrence_unit":     "NONE",                   // Optional: Enum value (e.g., "NONE", "DAILY")
    "visibility":          "PUBLIC",                 // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "end_time":            "2025-07-15T12:00:00",    // Optional: ISO 8601 datetime string
    "point_of_interest_id": 301,                     // Optional: Positive integer ID of a point of interest
    "recurrence_interval": 1,                        // Optional: Positive integer for recurrence interval
    "households":          [1],                      // Optional: List of positive integer household IDs
    "attendees":           [101],                    // Optional: List of positive integer member IDs
    "tags":                [201]                     // Optional: List of positive integer tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of matching events returned. |
  | 404  | Not Found         | Specific event ID searched and not found. |

### 5. Add Attendee to Event
- **Description**: Allows users to add a member as an attendee to an existing event. Only the event author or the attendee themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body**: The request body is required and should follow the AttendeeAdd schema. Below is an example in JSON with comments.
  ```jsonc
  {
    "member_id": 101                               // Required: Positive integer ID of the member to add
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Attendee successfully added. |
  | 400  | Bad Request       | Member is already an attendee or invalid input. |
  | 403  | Forbidden         | User is not authorized to add the attendee. |
  | 404  | Not Found         | Event or member does not exist. |

### 6. Delete Attendee from Event
- **Description**: Enables users to remove a member from an event's attendee list. Only the event author or the attendee themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body**: No request body is needed, as the endpoint uses path parameters for event and member IDs.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Attendee successfully removed. |
  | 400  | Bad Request       | Member is not an attendee. |
  | 403  | Forbidden         | User is not authorized to remove the attendee. |
  | 404  | Not Found         | Event or member does not exist. |

## Error Handling
Common errors when using the Events API include authentication issues, invalid input, and permission problems. Here are some troubleshooting steps tailored to events:

- **400 Bad Request**: Occurs when input data is invalid, such as missing required fields, invalid IDs, or empty lists where prohibited. Check the request body for correctness and ensure all IDs reference existing entities.
- **403 Forbidden**: Happens when the user lacks permission, such as not being the event author or trying to access unauthorized households. Verify user authentication and household membership.
- **404 Not Found**: Indicates that the specified event, member, or other resource does not exist or is inaccessible. Confirm IDs are accurate and the user has access to the resource.
- For authentication-related errors, refer to the [Security Guide](Endpoint-Guide-[Security]) for details on login and household selection.
- Always review the error response details for specific messages that can guide corrections.

## Tips and Tricks
- When creating or updating events, use the optional fields strategically to add context, such as tags or recurrence, for better event management.
- For searching events, start with broad criteria and refine using filters like `start_time` or `households` to efficiently retrieve relevant results.
- Ensure IDs for households, attendees, and tags are valid and current to avoid common 400 or 404 errors.
- Use the search endpoint for flexible querying; providing an `id` can simulate a retrieval operation for a single event.
- When managing attendees, consider using the dedicated add and delete endpoints for precision, rather than updating the entire event.