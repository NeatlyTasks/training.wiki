## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create an Event](#1-create-an-event)
  - [2. Update an Event](#2-update-an-event)
  - [3. Delete an Event](#3-delete-an-event)
  - [4. Search for Events](#4-search-for-events)
  - [5. Add Attendee to Event](#5-add-attendee-to-event)
  - [6. Remove Attendee from Event](#6-remove-attendee-from-event)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Events endpoint allows users to manage events within the Neatly system, facilitating scheduling, sharing, and organization of activities across households. This includes creating, updating, deleting, searching, and managing attendees for events, which helps improve coordination and productivity in group settings.

For details on authentication, see the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create an Event
- **Description**: This endpoint is used to create a new event associated with the user's household. It supports adding details like title, time, recurrence, and optional attributes such as attendees and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body Example**: The request body must include required fields. All possible attributes are shown below in JSON format. Dates should be in ISO 8601 format (e.g., "2023-10-01T10:00:00").
  ```jsonc
  {
    "title":               "Example Event",          // Required: The title of the event (string, minimum length 1)
    "start_time":          "2023-10-01T10:00:00",    // Required: The start time of the event (datetime)
    "recurrence_unit":     "NONE",                   // Optional: The recurrence unit (e.g., "DAILY", "WEEKLY"), default is "NONE"
    "visibility":          "PUBLIC",                 // Optional: The visibility of the event (e.g., "PUBLIC", "PRIVATE"), default is "PUBLIC"
    "description":         "Event description",      // Optional: A description of the event (string, minimum length 1)
    "project_id":          123,                      // Optional: ID of the associated project (positive integer)
    "recurrence_interval": 1,                        // Optional: Interval for recurrence (positive integer)
    "attendees":           [1, 2],                   // Optional: List of member IDs to attend the event (array of positive integers)
    "tags":                [101, 102],               // Optional: List of tag IDs associated with the event (array of positive integers)
    "end_time":            "2023-10-01T12:00:00",    // Optional: The end time of the event (datetime)
    "point_of_interest_id": 456                      // Optional: ID of the point of interest (positive integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 201  | Created       | Event was successfully created. |
  | 400  | Bad Request   | Invalid input data, such as invalid attendee or tag IDs. |

### 2. Update an Event
- **Description**: This endpoint allows updating an existing event's details. Only the provided fields are modified, supporting partial updates for attributes like title, time, or relationships such as attendees and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body Example**: All fields are optional to allow partial updates. Provide only the fields that need to be changed.
  ```jsonc
  {
    "title":               "Updated Event Title",    // Optional: The title of the event (string, minimum length 1)
    "description":         "Updated description",    // Optional: A description of the event (string, minimum length 1)
    "start_time":          "2023-10-01T11:00:00",    // Optional: The start time of the event (datetime)
    "end_time":            "2023-10-01T13:00:00",    // Optional: The end time of the event (datetime)
    "project_id":          124,                      // Optional: ID of the associated project (positive integer)
    "recurrence_interval": 2,                        // Optional: Interval for recurrence (positive integer)
    "attendees":           [3, 4],                   // Optional: List of member IDs to attend the event (array of positive integers)
    "tags":                [103, 104],               // Optional: List of tag IDs associated with the event (array of positive integers)
    "recurrence_unit":     "DAILY",                  // Optional: The recurrence unit (e.g., "DAILY", "WEEKLY")
    "visibility":          "PRIVATE",                // Optional: The visibility of the event (e.g., "PUBLIC", "PRIVATE")
    "point_of_interest_id": 457                      // Optional: ID of the point of interest (positive integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Event was successfully updated. |
  | 400  | Bad Request   | Invalid input data, such as invalid attendee or tag IDs. |
  | 403  | Forbidden     | User is not authorized to edit the event. |
  | 404  | Not Found     | Event does not exist or is not in the user's household. |

### 3. Delete an Event
- **Description**: This endpoint is used to delete an existing event from the system. Only the event's author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the event ID is provided in the path.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Event was successfully deleted. |
  | 403  | Forbidden     | User is not authorized to delete the event. |
  | 404  | Not Found     | Event does not exist or is not in the user's household. |

### 4. Search for Events
- **Description**: This endpoint enables searching for events within the user's household based on various criteria. It returns a list of matching events or a single event if an ID is specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search
  ```
- **Request Body Example**: All fields are optional, allowing flexible filtering. Provide only the criteria needed for the search. Dates should be in ISO 8601 format.
  ```jsonc
  {
    "title":               "Event Title",            // Optional: Filter by event title (string, minimum length 1)
    "description":         "Event description",      // Optional: Filter by event description (string, minimum length 1)
    "id":                  123,                      // Optional: Filter by specific event ID (positive integer)
    "author_id":           456,                      // Optional: Filter by author ID (positive integer)
    "household_id":        789,                      // Optional: Filter by household ID (positive integer)
    "project_id":          101,                      // Optional: Filter by project ID (positive integer)
    "start_time":          "2023-10-01T10:00:00",    // Optional: Filter by start time (datetime)
    "recurrence_unit":     "DAILY",                  // Optional: Filter by recurrence unit (e.g., "DAILY", "WEEKLY")
    "visibility":          "PUBLIC",                 // Optional: Filter by visibility (e.g., "PUBLIC", "PRIVATE")
    "end_time":            "2023-10-01T12:00:00",    // Optional: Filter by end time (datetime)
    "point_of_interest_id": 102,                     // Optional: Filter by point of interest ID (positive integer)
    "recurrence_interval": 1,                        // Optional: Filter by recurrence interval (positive integer)
    "attendees":           [{"id": 1, "name": "User1"}], // Optional: Filter by list of attendees (array of member objects)
    "tags":                [103, 104]                // Optional: Filter by list of tag IDs (array of positive integers)
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Events matching the search criteria were successfully returned. |
  | 404  | Not Found     | No events match the search criteria, or a specific event ID was not found. |

### 5. Add Attendee to Event
- **Description**: This endpoint adds a member as an attendee to an existing event. Only the event's author or the attendee themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body Example**: The request body must include the member ID to add.
  ```jsonc
  {
    "member_id": 123                               // Required: ID of the member to add as an attendee (positive integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 201  | Created       | Attendee was successfully added to the event. |
  | 400  | Bad Request   | Member is already an attendee or invalid input. |
  | 403  | Forbidden     | User is not authorized to add attendees to this event. |
  | 404  | Not Found     | Event or member does not exist. |

### 6. Remove Attendee from Event
- **Description**: This endpoint removes a member from an event's attendee list. Only the event's author or the attendee themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the event ID and member ID are provided in the path.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Attendee was successfully removed from the event. |
  | 400  | Bad Request   | Member is not an attendee or invalid input. |
  | 403  | Forbidden     | User is not authorized to remove attendees from this event. |
  | 404  | Not Found     | Event or member does not exist. |

## Error Handling
- **401 Unauthorized**: Occurs if the user is not logged in. Ensure authentication is properly set up and credentials are valid.
- **403 Forbidden**: Happens when the user lacks permission, such as not being the event author. Verify user roles and household association.
- **404 Not Found**: Returned when the requested resource (e.g., event or member) does not exist. Check that IDs are correct and belong to the user's household.
- **400 Bad Request**: Indicates invalid input data, such as non-existent IDs or incorrect formats. Validate all input fields against the schema before sending requests.
- **Troubleshooting Steps**: 
  - Review authentication status and ensure a household is selected.
  - Use the response details to identify specific errors (e.g., invalid IDs).
  - Test with minimal required fields first to isolate issues.
  - Consult API logs or debug tools for additional context if available.

## Tips and Tricks
- Use ISO 8601 format (e.g., "2023-10-01T10:00:00") for all datetime fields to ensure compatibility and avoid parsing errors.
- For updates, provide only the fields that need to change to minimize data transfer and reduce the risk of unintended modifications.
- When searching, start with broad criteria and refine gradually to understand how filters work.
- Validate IDs for related entities (e.g., members, tags) before making requests to avoid common 400 or 404 errors.
- Consider the household context; all operations are restricted to the selected household, so ensure the correct one is active.