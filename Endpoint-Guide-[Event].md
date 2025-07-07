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
The Events endpoint allows users to manage events within the Neatly backend API. Events are used to organize schedules, share activities, and coordinate with household members. This feature helps users stay on top of personal and shared commitments by supporting creation, updating, searching, and managing event details like attendees and tags.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Event
This endpoint is used to create a new event. It supports specifying details such as title, time, and optional attributes like attendees or tags.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body Example**: A JSON object is required to provide event details. Below is an example with all possible attributes:
  ```jsonc
  {
    "title":               "Example Event",          // Required: string, minimum length 1
    "start_time":          "2023-10-01T10:00:00",    // Required: datetime in ISO 8601 format
    "recurrence_unit":     "NONE",                   // Optional: string, recurrence unit (e.g., "NONE", "DAILY", "WEEKLY", "MONTHLY", "YEARLY")
    "visibility":          "PUBLIC",                 // Optional: string, visibility level (e.g., "PUBLIC", "PRIVATE")
    "description":         "Event description",      // Optional: string, minimum length 1
    "project_id":          123,                      // Optional: positive integer, ID of the associated project
    "recurrence_interval": 1,                        // Optional: positive integer, interval for recurrence
    "households":          [1, 2],                   // Optional: list of positive integers, household IDs; if empty, defaults to current household
    "attendees":           [3, 4],                   // Optional: list of positive integers, member IDs
    "tags":                [5, 6],                   // Optional: list of positive integers, tag IDs
    "end_time":            "2023-10-01T12:00:00",    // Optional: datetime in ISO 8601 format
    "point_of_interest_id": 7                        // Optional: positive integer, ID of the point of interest
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Event was successfully created. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 403  | Forbidden     | User lacks permission to create the event. |

### 2. Edit Event
This endpoint allows updating an existing event's details, such as changing the title or adding/removing attendees.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body Example**: A JSON object is required, but all fields are optional for partial updates. Below is an example with all possible attributes:
  ```jsonc
  {
    "title":               "Updated Event",          // Optional: string, minimum length 1
    "description":         "Updated description",    // Optional: string, minimum length 1
    "start_time":          "2023-10-01T11:00:00",    // Optional: datetime in ISO 8601 format
    "end_time":            "2023-10-01T13:00:00",    // Optional: datetime in ISO 8601 format
    "project_id":          124,                      // Optional: positive integer, ID of the associated project
    "recurrence_interval": 2,                        // Optional: positive integer, interval for recurrence
    "households":          [1, 3],                   // Optional: list of positive integers, household IDs
    "attendees":           [3, 5],                   // Optional: list of positive integers, member IDs
    "tags":                [5, 7],                   // Optional: list of positive integers, tag IDs
    "recurrence_unit":     "WEEKLY",                 // Optional: string, recurrence unit (e.g., "NONE", "DAILY", "WEEKLY", "MONTHLY", "YEARLY")
    "visibility":          "PRIVATE",                // Optional: string, visibility level (e.g., "PUBLIC", "PRIVATE")
    "point_of_interest_id": 8                        // Optional: positive integer, ID of the point of interest
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Event was successfully updated. |
  | 400  | Bad Request   | Invalid input data or constraints violated. |
  | 403  | Forbidden     | User is not authorized to edit the event. |
  | 404  | Not Found     | The specified event does not exist or is inaccessible. |

### 3. Delete Event
This endpoint is used to delete an existing event.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body**: No request body is needed, as the event ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Event was successfully deleted. |
  | 403  | Forbidden     | User is not authorized to delete the event. |
  | 404  | Not Found     | The specified event does not exist or is inaccessible. |

### 4. Search Events
This endpoint allows searching for events based on various criteria, returning a list of matching events.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search
  ```
- **Request Body Example**: A JSON object is required, but all fields are optional for flexible filtering. Below is an example with all possible attributes:
  ```jsonc
  {
    "title":               "Search Term",            // Optional: string, minimum length 1
    "description":         "Description filter",     // Optional: string, minimum length 1
    "id":                  123,                      // Optional: positive integer, specific event ID
    "author_id":           456,                      // Optional: positive integer, ID of the author
    "project_id":          789,                      // Optional: positive integer, ID of the project
    "start_time":          "2023-10-01T10:00:00",    // Optional: datetime in ISO 8601 format
    "recurrence_unit":     "WEEKLY",                 // Optional: string, recurrence unit (e.g., "NONE", "DAILY", "WEEKLY", "MONTHLY", "YEARLY")
    "visibility":          "PUBLIC",                 // Optional: string, visibility level (e.g., "PUBLIC", "PRIVATE")
    "end_time":            "2023-10-01T12:00:00",    // Optional: datetime in ISO 8601 format
    "point_of_interest_id": 10,                      // Optional: positive integer, ID of the point of interest
    "recurrence_interval": 1,                        // Optional: positive integer, interval for recurrence
    "households":          [1, 2],                   // Optional: list of positive integers, household IDs
    "attendees":           [3, 4],                   // Optional: list of positive integers, member IDs
    "tags":                [5, 6]                    // Optional: list of positive integers, tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching events returned. |
  | 400  | Bad Request   | Invalid search criteria provided. |
  | 404  | Not Found     | No events match the search, or a specific event ID was not found. |

### 5. Add Attendee to Event
This endpoint adds a member as an attendee to an existing event.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body Example**: A JSON object is required with the member ID. Below is an example:
  ```jsonc
  {
    "member_id": 123                               // Required: positive integer, ID of the member to add
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Attendee was successfully added. |
  | 400  | Bad Request   | The member is already an attendee or invalid data. |
  | 403  | Forbidden     | User is not authorized to add the attendee. |
  | 404  | Not Found     | The event or member does not exist. |

### 6. Delete Attendee from Event
This endpoint removes a member from an event's attendee list.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body**: No request body is needed, as the event ID and member ID are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Attendee was successfully removed. |
  | 400  | Bad Request   | The member is not an attendee. |
  | 403  | Forbidden     | User is not authorized to remove the attendee. |
  | 404  | Not Found     | The event or member does not exist. |

## Error Handling
Common errors when using the Events endpoint can often be resolved with the following troubleshooting steps:
- **400 Bad Request**: This occurs due to invalid input, such as missing required fields or incorrect data types. Check the request body for completeness and ensure all IDs are valid and correctly formatted.
- **403 Forbidden**: This indicates a permission issue, such as attempting to access or modify an event not associated with your households. Verify your household membership and ensure you are the event author where required.
- **404 Not Found**: This means the specified resource (e.g., event or member) does not exist or is not accessible. Confirm the IDs in your request and ensure you have access to the relevant households.
- For any error, review the response details for specific messages that can guide corrections. If issues persist, ensure your authentication is valid and up to date.

## Tips and Tricks
- Use ISO 8601 format (e.g., "2023-10-01T10:00:00") for all datetime fields to ensure compatibility.
- When providing lists of IDs (e.g., for households or attendees), validate them beforehand using the search endpoint to avoid common errors.
- For partial updates in the Edit Event endpoint, only include the fields you want to change to minimize data transfer.
- Leverage the Search Events endpoint for efficient querying; start with broad criteria and refine as needed.
- Always handle potential errors in your application code by checking response codes and messages for better user experience.