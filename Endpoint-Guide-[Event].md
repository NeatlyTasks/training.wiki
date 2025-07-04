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

The Events endpoint allows users to manage events within their household, such as creating, updating, searching, and deleting events. This feature helps in organizing activities, scheduling, and collaborating with household members by associating events with attendees, tags, and other attributes. Benefits include improved coordination, reminders, and visibility control for shared events.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for managing events. Each endpoint requires proper authentication to ensure data security and relevance to the user's household.

### 1. Create Event

- **Description**: This endpoint is used to create a new event associated with the user's household. It supports adding details like title, start time, recurrence, visibility, and optional attributes such as attendees and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body Example**: The request body must conform to the event creation schema. All required fields must be provided, while optional fields can be omitted or set to null.

  ```jsonc
  {
    "title":               "Family Gathering",          // Required: String, minimum length 1
    "start_time":          "2023-10-01T10:00:00Z",      // Required: ISO 8601 datetime format
    "recurrence_unit":     "NONE",                      // Optional: String, default is "NONE", must be a valid recurrence unit (e.g., "NONE", "DAILY")
    "visibility":          "PUBLIC",                    // Optional: String, default is "PUBLIC", must be a valid visibility level (e.g., "PUBLIC", "PRIVATE")
    "description":         "A fun family event",        // Optional: String, minimum length 1 if provided
    "project_id":          123,                         // Optional: Positive integer, ID of an associated project
    "recurrence_interval": 1,                           // Optional: Positive integer, interval for recurrence if applicable
    "attendees":           [1, 2, 3],                   // Optional: Array of positive integers, IDs of members to attend
    "tags":                [101, 102],                  // Optional: Array of positive integers, IDs of tags to associate
    "end_time":            "2023-10-01T12:00:00Z",      // Optional: ISO 8601 datetime format, end time of the event
    "point_of_interest_id": 456                         // Optional: Positive integer, ID of a point of interest
  }
  ```

- **HTTP Responses**:

  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Event was successfully created. |
  | 400  | Bad Request       | Invalid input, such as non-existent attendee or tag IDs. |

### 2. Update Event

- **Description**: This endpoint allows updating an existing event's details. Only the provided fields are modified, supporting partial updates for attributes like title, time, or associated entities.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body Example**: The request body follows the update schema, where all fields are optional to enable partial updates.

  ```jsonc
  {
    "title":               "Updated Event Name",        // Optional: String, minimum length 1 if provided
    "description":         "Revised description",       // Optional: String, minimum length 1 if provided
    "start_time":          "2023-10-02T11:00:00Z",      // Optional: ISO 8601 datetime format
    "end_time":            "2023-10-02T13:00:00Z",      // Optional: ISO 8601 datetime format
    "project_id":          124,                         // Optional: Positive integer, ID of an associated project
    "recurrence_interval": 2,                           // Optional: Positive integer
    "attendees":           [2, 3],                      // Optional: Array of positive integers, IDs of members to update
    "tags":                [102, 103],                  // Optional: Array of positive integers, IDs of tags to update
    "recurrence_unit":     "DAILY",                     // Optional: String, must be a valid recurrence unit (e.g., "NONE", "DAILY")
    "visibility":          "PRIVATE",                   // Optional: String, must be a valid visibility level (e.g., "PUBLIC", "PRIVATE")
    "point_of_interest_id": 457                         // Optional: Positive integer, ID of a point of interest
  }
  ```

- **HTTP Responses**:

  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Event was successfully updated. |
  | 400  | Bad Request       | Invalid input, such as non-existent attendee or tag IDs. |
  | 403  | Forbidden         | User is not authorized to update the event (e.g., not the author). |
  | 404  | Not Found         | The specified event does not exist or is not in the user's household. |

### 3. Delete Event

- **Description**: This endpoint is used to delete an existing event from the system. It permanently removes the event and its associations.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body**: No request body is needed, as the event ID is provided in the path for identification.
- **HTTP Responses**:

  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Event was successfully deleted. |
  | 403  | Forbidden         | User is not authorized to delete the event (e.g., not the author). |
  | 404  | Not Found         | The specified event does not exist or is not in the user's household. |

### 4. Search Events

- **Description**: This endpoint enables searching for events within the user's household based on various filters. It returns a list of matching events or a single event if an ID is specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search
  ```
- **Request Body Example**: The request body uses a search schema with optional fields for flexible filtering.

  ```jsonc
  {
    "title":               "Search Term",               // Optional: String, minimum length 1 if provided, for title matching
    "description":         "Event description",         // Optional: String, minimum length 1 if provided, for description matching
    "id":                  123,                         // Optional: Positive integer, specific event ID to retrieve
    "author_id":           456,                         // Optional: Positive integer, ID of the event author
    "household_id":        789,                         // Optional: Positive integer, ID of the household (typically the user's own)
    "project_id":          124,                         // Optional: Positive integer, ID of an associated project
    "start_time":          "2023-10-01T10:00:00Z",      // Optional: ISO 8601 datetime format, for start time filtering
    "recurrence_unit":     "DAILY",                     // Optional: String, must be a valid recurrence unit (e.g., "NONE", "DAILY")
    "visibility":          "PUBLIC",                    // Optional: String, must be a valid visibility level (e.g., "PUBLIC", "PRIVATE")
    "end_time":            "2023-10-01T12:00:00Z",      // Optional: ISO 8601 datetime format, for end time filtering
    "point_of_interest_id": 458,                        // Optional: Positive integer, ID of a point of interest
    "recurrence_interval": 1,                           // Optional: Positive integer, for recurrence interval filtering
    "attendees":           [{"id": 1, "name": "John"}], // Optional: Array of attendee objects, for attendee-based filtering (use full attendee schema if available)
    "tags":                [101, 102]                   // Optional: Array of positive integers, IDs of tags to filter by
  }
  ```

- **HTTP Responses**:

  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Events matching the search criteria were successfully returned. |
  | 404  | Not Found         | No events match the search criteria, such as when a specific ID is provided and not found. |

### 5. Add Attendee to Event

- **Description**: This endpoint adds a specific member as an attendee to an existing event. It is useful for updating event participation dynamically.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body Example**: The request body specifies the member to add as an attendee.

  ```jsonc
  {
    "member_id": 123                               // Required: Positive integer, ID of the member to add as an attendee
  }
  ```

- **HTTP Responses**:

  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Attendee was successfully added to the event. |
  | 400  | Bad Request       | The member is already an attendee or invalid input. |
  | 403  | Forbidden         | User is not authorized to add attendees (e.g., not the author or the attendee themselves). |
  | 404  | Not Found         | The specified event or member does not exist. |

### 6. Delete Attendee from Event

- **Description**: This endpoint removes a specific member from an event's attendee list. It supports managing event participation.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body**: No request body is needed, as the event ID and member ID are provided in the path for identification.
- **HTTP Responses**:

  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Attendee was successfully removed from the event. |
  | 400  | Bad Request       | The member is not an attendee or invalid input. |
  | 403  | Forbidden         | User is not authorized to remove attendees (e.g., not the author or the attendee themselves). |
  | 404  | Not Found         | The specified event or member does not exist. |

## Error Handling

- **Authentication Errors**: If authentication fails, such as not being logged in or lacking a household, the API may return a 401 Unauthorized or 403 Forbidden status. Ensure you are authenticated and have selected a household before making requests. Check the [Security Guide](Endpoint-Guide-[Security]) for troubleshooting authentication issues.
- **Not Found Errors (404)**: Occur when the specified event, member, or other resources do not exist. Verify the IDs used in the request path or body are correct and belong to your household.
- **Bad Request Errors (400)**: Result from invalid input, such as non-existent IDs for attendees or tags. Validate all data against the schema constraints before sending the request, ensuring IDs are positive integers and dates are in ISO 8601 format.
- **Forbidden Errors (403)**: Happen when the user lacks permission, such as not being the event author. Confirm your user role and ensure you are authorized to perform the action.
- **General Troubleshooting**: Always check response details for specific error messages. Use tools like API testing software to validate request bodies and review logs for additional context.

## Tips and Tricks

- **Date and Time Handling**: Use ISO 8601 format (e.g., "2023-10-01T10:00:00Z") for all datetime fields to ensure compatibility and avoid parsing errors.
- **Optional Fields**: When creating or updating events, only include necessary fields to keep requests concise. Review the schema to understand defaults and constraints.
- **ID Validation**: Before using IDs for attendees, tags, or other entities, confirm they exist in the system by querying relevant endpoints to prevent 400 errors.
- **Search Efficiency**: For the search endpoint, start with broad queries and refine filters to avoid unnecessary requests. If searching by ID, use it directly for faster results.
- **Error Prevention**: Implement client-side validation based on the provided schemas to catch issues early, reducing the need for trial-and-error API calls.
- **Response Handling**: Parse response data carefully, as it may include related entities like attendees. Use the returned data to update your application state accurately.