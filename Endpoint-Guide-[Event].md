## Table of Contents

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

## Overview

The Events API enables users to manage events within their households, facilitating better organization, scheduling, and coordination. It supports creating, updating, deleting, searching, and managing attendees for events. This API is designed to be secure and user-friendly, ensuring that all actions are tied to authenticated users and their associated households. For authentication, please refer to the [Authentication Guide].

## Endpoints

This section details the available endpoints for interacting with events. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Event

- **Description**: This endpoint allows users to create a new event associated with their household. The event includes details such as title, start time, and optional attributes like description or attendees.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body Example**: The request body must include all required fields. Below is a JSON example with all possible attributes, including example values and comments on requirements and constraints. Use ISO 8601 format for date-time fields.

  ```jsonc
  {
    "title":               "Family Gathering",      // Required: String with minimum length of 1
    "start_time":          "2023-10-01T10:00:00Z",  // Required: ISO 8601 datetime string
    "recurrence_unit":     "NONE",                  // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY"); default is "NONE"
    "visibility":          "PUBLIC",                // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"); default is "PUBLIC"
    "description":         "A fun family event",    // Optional: String
    "project_id":          123,                     // Optional: Positive integer representing a project ID
    "recurrence_interval": 1,                       // Optional: Positive integer for recurrence frequency
    "attendees":           [1, 2],                  // Optional: List of positive integers representing member IDs
    "tags":                [101, 102],              // Optional: List of positive integers representing tag IDs
    "end_time":            "2023-10-01T12:00:00Z",  // Optional: ISO 8601 datetime string
    "location":            "Home"                   // Optional: String
  }
  ```

- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Event was successfully created. |
  | 400  | Bad Request   | Invalid input data, such as invalid member or tag IDs. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User does not have permission to perform the action. |

### 2. Edit Event

- **Description**: This endpoint allows users to update an existing event's details. Only the fields provided in the request are modified, supporting partial updates.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body Example**: All fields are optional for partial updates. Below is a JSON example with all possible attributes, including example values and comments on requirements and constraints. Use ISO 8601 format for date-time fields.

  ```jsonc
  {
    "title":               "Updated Gathering",     // Optional: String with minimum length of 1
    "description":         "Revised event details", // Optional: String
    "start_time":          "2023-10-01T11:00:00Z",  // Optional: ISO 8601 datetime string
    "end_time":            "2023-10-01T13:00:00Z",  // Optional: ISO 8601 datetime string
    "project_id":          124,                     // Optional: Positive integer representing a project ID
    "recurrence_interval": 2,                       // Optional: Positive integer for recurrence frequency
    "attendees":           [1, 3],                  // Optional: List of positive integers representing member IDs
    "tags":                [101],                   // Optional: List of positive integers representing tag IDs
    "recurrence_unit":     "WEEKLY",                // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY")
    "visibility":          "PRIVATE",               // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "location":            "Park"                   // Optional: String
  }
  ```

- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Event was successfully updated. |
  | 400  | Bad Request   | Invalid input data, such as invalid member or tag IDs. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not authorized to edit the event. |
  | 404  | Not Found     | The specified event does not exist. |

### 3. Delete Event

- **Description**: This endpoint allows users to delete an existing event from their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body Example**: No request body is needed as all necessary information is provided in the URL path.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Event was successfully deleted. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not authorized to delete the event. |
  | 404  | Not Found     | The specified event does not exist. |

### 4. Search Events

- **Description**: This endpoint allows users to search for events within their household based on various filter criteria. If an event ID is provided, it returns a single event; otherwise, it returns a list of matching events.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search
  ```
- **Request Body Example**: All fields are optional for flexible filtering. Below is a JSON example with all possible attributes, including example values and comments on requirements and constraints. Use ISO 8601 format for date-time fields.

  ```jsonc
  {
    "title":               "Gathering",             // Optional: String to filter by title
    "description":         "Fun event",             // Optional: String to filter by description
    "id":                  1,                       // Optional: Positive integer to filter by specific event ID
    "author_id":           123,                     // Optional: Positive integer to filter by author ID
    "household_id":        456,                     // Optional: Positive integer to filter by household ID (note: restricted to user's household)
    "project_id":          124,                     // Optional: Positive integer to filter by project ID
    "start_time":          "2023-10-01T10:00:00Z",  // Optional: ISO 8601 datetime string to filter by start time
    "recurrence_unit":     "NONE",                  // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY") to filter by recurrence unit
    "visibility":          "PUBLIC",                // Optional: Enum value (e.g., "PUBLIC", "PRIVATE") to filter by visibility
    "end_time":            "2023-10-01T12:00:00Z",  // Optional: ISO 8601 datetime string to filter by end time
    "location":            "Home",                  // Optional: String to filter by location
    "recurrence_interval": 1,                       // Optional: Positive integer to filter by recurrence interval
    "attendees":           [{"id": 1}],              // Optional: List of member objects to filter by attendees (use member IDs or details)
    "tags":                [101]                    // Optional: List of positive integers to filter by tag IDs
  }
  ```

- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Events were successfully retrieved. |
  | 400  | Bad Request   | Invalid input data in the search criteria. |
  | 401  | Unauthorized  | Authentication failed. |
  | 404  | Not Found     | The specified event ID was not found. |

### 5. Add Attendee to Event

- **Description**: This endpoint allows users to add a member as an attendee to an existing event. Only the event author or the attendee themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body Example**: The request body includes the member ID to add. Below is a JSON example with the required attribute.

  ```jsonc
  {
    "member_id": 1  // Required: Positive integer representing the member ID to add as an attendee
  }
  ```

- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Attendee was successfully added to the event. |
  | 400  | Bad Request   | The member is already an attendee or invalid input. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not authorized to add attendees. |
  | 404  | Not Found     | The event or member does not exist. |

### 6. Delete Attendee from Event

- **Description**: This endpoint allows users to remove a member from an event's attendees list. Only the event author or the attendee themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body Example**: No request body is needed as all necessary information is provided in the URL path.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Attendee was successfully removed from the event. |
  | 400  | Bad Request   | The member is not an attendee. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not authorized to remove attendees. |
  | 404  | Not Found     | The event or member does not exist. |

## Error Handling

When using the Events API, you may encounter standard HTTP errors. Common issues include:

- **400 Bad Request**: This occurs when the input data is invalid, such as providing non-existent IDs or incorrect formats. To troubleshoot, verify that all IDs are correct and that date-time fields are in ISO 8601 format.
- **401 Unauthorized**: This indicates an authentication failure, often due to not being logged in. Ensure you have completed the authentication process as described in the Authentication Guide.
- **403 Forbidden**: This means you lack permission for the action, such as trying to edit an event you did not create. Check that you are the event author or have the necessary rights.
- **404 Not Found**: This happens when the specified resource, like an event or member, does not exist. Confirm the IDs in your request and ensure they belong to your household.

Always handle these errors in your application by checking response codes and providing clear feedback to users. If issues persist, review the request details and authentication status.

## Tips and Tricks

To make the most of the Events API, consider the following best practices:

- Use ISO 8601 format (e.g., "2023-10-01T10:00:00Z") for all date-time fields to ensure compatibility and avoid parsing errors.
- When searching for events, start with broad criteria and refine filters to efficiently narrow down results.
- For managing attendees, ensure member IDs are valid before making requests to reduce error rates.
- Handle partial updates carefully in the Edit Event endpoint by only including fields that need to change.
- Always validate user input on the client side to prevent unnecessary API errors and improve user experience.