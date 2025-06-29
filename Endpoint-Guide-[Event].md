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

The Events endpoint provides functionality for managing events within the Neatly backend API. It allows users to create, update, delete, search, and manage attendees for events, facilitating better organization of schedules and collaboration in a household setting. This endpoint is particularly useful for tracking personal and shared activities efficiently.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]). All endpoints require proper authentication to ensure secure access.

## Endpoints

This section details the available endpoints for interacting with events. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Event

- **Description**: This endpoint is used to create a new event associated with the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body**: A JSON object is required to provide event details. The following example includes all possible attributes based on the schema:
  ```jsonc
  {
    "title":               "Example Event",          // Required: String, minimum length 1
    "start_time":          "2023-10-01T10:00:00Z",   // Required: ISO 8601 datetime string
    "recurrence_unit":     "NONE",                   // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY"), default is "NONE"
    "visibility":          "PUBLIC",                 // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), default is "PUBLIC"
    "description":         "Event description",      // Optional: String, minimum length 1
    "project_id":          123,                      // Optional: Positive integer
    "recurrence_interval": 1,                        // Optional: Positive integer
    "attendees":           [1, 2],                   // Optional: List of positive integers (member IDs)
    "tags":                [3, 4],                   // Optional: List of positive integers (tag IDs)
    "end_time":            "2023-10-01T12:00:00Z",   // Optional: ISO 8601 datetime string
    "location":            "Conference Room"         // Optional: String
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Event successfully created. |
  | 400  | Bad Request   | Invalid input data, such as invalid member or tag IDs. |

### 2. Edit Event

- **Description**: This endpoint allows updating an existing event's details, with only provided fields being modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body**: A JSON object is required for partial updates. All fields are optional, as per the schema. Example:
  ```jsonc
  {
    "title":               "Updated Event Title",    // Optional: String, minimum length 1
    "description":         "Updated description",    // Optional: String, minimum length 1
    "start_time":          "2023-10-01T11:00:00Z",   // Optional: ISO 8601 datetime string
    "end_time":            "2023-10-01T13:00:00Z",   // Optional: ISO 8601 datetime string
    "project_id":          456,                      // Optional: Positive integer
    "recurrence_interval": 2,                        // Optional: Positive integer
    "attendees":           [1, 3],                   // Optional: List of positive integers (member IDs)
    "tags":                [4, 5],                   // Optional: List of positive integers (tag IDs)
    "recurrence_unit":     "DAILY",                  // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY")
    "visibility":          "PRIVATE",                // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "location":            "New Location"            // Optional: String
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Event successfully updated. |
  | 400  | Bad Request   | Invalid input data, such as invalid member or tag IDs. |
  | 403  | Forbidden     | User is not authorized to edit the event. |
  | 404  | Not Found     | Event does not exist or is not in the user's household. |

### 3. Delete Event

- **Description**: This endpoint is used to delete an existing event from the system.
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
  | 403  | Forbidden     | User is not authorized to delete the event. |
  | 404  | Not Found     | Event does not exist or is not in the user's household. |

### 4. Search Events

- **Description**: This endpoint enables searching for events within the user's household based on provided criteria. If an event ID is specified, it returns a single event; otherwise, it returns a list of matching events.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search/
  ```
- **Request Body**: A JSON object is required for search criteria. All fields are optional for flexible filtering. Example:
  ```jsonc
  {
    "title":               "Example",                // Optional: String, minimum length 1
    "description":         "Search term",            // Optional: String, minimum length 1
    "id":                  123,                      // Optional: Positive integer (searches for a specific event)
    "author_id":           456,                      // Optional: Positive integer
    "household_id":        789,                      // Optional: Positive integer (typically restricted to user's household)
    "project_id":          101,                      // Optional: Positive integer
    "start_time":          "2023-10-01T10:00:00Z",   // Optional: ISO 8601 datetime string
    "recurrence_unit":     "DAILY",                  // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY")
    "visibility":          "PUBLIC",                 // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "end_time":            "2023-10-01T12:00:00Z",   // Optional: ISO 8601 datetime string
    "location":            "Conference Room",        // Optional: String
    "recurrence_interval": 1,                        // Optional: Positive integer
    "attendees":           [{"id": 1, "name": "John"}], // Optional: List of attendee objects (based on schema)
    "tags":                [2, 3]                    // Optional: List of positive integers (tag IDs)
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Events successfully retrieved. |
  | 404  | Not Found     | No events match the search criteria, or specific event ID not found. |

### 5. Add Attendee to Event

- **Description**: This endpoint allows adding a member as an attendee to an existing event.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body**: A JSON object is required to specify the member to add. Example:
  ```jsonc
  {
    "member_id": 123                               // Required: Positive integer (ID of the member to add)
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Attendee successfully added to the event. |
  | 400  | Bad Request   | Member is already an attendee or invalid input. |
  | 403  | Forbidden     | User is not authorized to add attendees (must be event author or the attendee). |
  | 404  | Not Found     | Event or member does not exist. |

### 6. Delete Attendee from Event

- **Description**: This endpoint is used to remove a member from an event's attendees list.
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
  | 403  | Forbidden     | User is not authorized to remove attendees (must be event author or the attendee). |
  | 404  | Not Found     | Event or member does not exist. |

## Error Handling

When using the Events endpoint, common errors may occur due to invalid input, authentication issues, or resource not found. Here are some frequent HTTP error codes and troubleshooting steps:

- **400 Bad Request**: This indicates invalid data in the request, such as incorrect IDs or malformed JSON. To troubleshoot, verify that all provided IDs exist in the system, ensure date formats are correct (use ISO 8601), and check for required fields.
  
- **403 Forbidden**: This means the user lacks permission to perform the action, often because they are not the event author or the action is restricted. Ensure the user is authenticated and has the necessary role or ownership.

- **404 Not Found**: This occurs when the specified resource (e.g., event or member) does not exist or is not accessible to the user. Confirm that the IDs are correct and that the resource belongs to the user's household.

- **Other Errors**: For unexpected issues, check the response details for specific error messages, which provide clues about the problem. Always handle authentication errors by referring to the Security Guide.

## Tips and Tricks

To make the most of the Events endpoint, consider the following best practices:

- Use ISO 8601 format (e.g., "2023-10-01T10:00:00Z") for all datetime fields to ensure compatibility and avoid parsing errors.
- For optional fields, only include them in the request body if they are relevant to your use case, as this reduces unnecessary data transfer.
- When searching for events, start with broad criteria and refine them to handle large result sets efficiently.
- Validate all IDs (e.g., member, tag, event) before sending requests by querying relevant endpoints if needed.
- Handle responses gracefully in your application, checking for success codes and preparing for error cases to improve user experience.