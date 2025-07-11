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
No recent changes to the `Events` API in the last 3 commits.

## Overview
The Events API enables users to manage events within their households, facilitating schedule organization, coordination of activities, and sharing of details with attendees. It provides endpoints for creating, updating, deleting, searching, and modifying event participants, making it easier to handle recurring events, visibility settings, and related metadata.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Event
This endpoint allows users to create a new event associated with one or more households.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body**: A JSON object based on the event creation schema. All required fields must be provided, and optional fields can be included as needed.
  ```jsonc
  {
    "title":               "Family Gathering",          // Required: String with minimum length of 1
    "start_time":          "2024-10-01T10:00:00",       // Required: ISO 8601 datetime format
    "recurrence_unit":     "NONE",                      // Optional: String enum (e.g., "NONE", "DAILY", "WEEKLY"), defaults to "NONE"
    "visibility":          "PUBLIC",                    // Optional: String enum (e.g., "PUBLIC", "PRIVATE"), defaults to "PUBLIC"
    "description":         "A fun family event",        // Optional: String with minimum length of 1
    "project_id":          123,                         // Optional: Positive integer representing a project ID
    "recurrence_interval": 1,                           // Optional: Positive integer for recurrence frequency
    "households":          [1, 2],                      // Optional: List of positive integers for household IDs, defaults to empty list
    "attendees":           [101, 102],                  // Optional: List of positive integers for member IDs, defaults to empty list
    "tags":                [201, 202],                  // Optional: List of positive integers for tag IDs, defaults to empty list
    "end_time":            "2024-10-01T12:00:00",       // Optional: ISO 8601 datetime format for end time
    "point_of_interest_id": 301                         // Optional: Positive integer for point of interest ID
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Event successfully created. |
  | 400  | Bad Request       | Invalid input data, such as missing required fields or invalid IDs. |
  | 403  | Forbidden         | User is not authorized to create the event for the specified households. |
  | 404  | Not Found         | Resource not found, though less common for creation. |

### 2. Edit Event
This endpoint allows users to update an existing event's details.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body**: A JSON object based on the event update schema. All fields are optional, allowing partial updates.
  ```jsonc
  {
    "title":               "Updated Gathering",        // Optional: String with minimum length of 1
    "description":         "Revised event details",     // Optional: String with minimum length of 1
    "start_time":          "2024-10-02T11:00:00",       // Optional: ISO 8601 datetime format
    "end_time":            "2024-10-02T13:00:00",       // Optional: ISO 8601 datetime format
    "project_id":          124,                         // Optional: Positive integer representing a project ID
    "recurrence_interval": 2,                           // Optional: Positive integer for recurrence frequency
    "households":          [2],                         // Optional: List of positive integers for household IDs
    "attendees":           [102],                       // Optional: List of positive integers for member IDs
    "tags":                [202],                       // Optional: List of positive integers for tag IDs
    "recurrence_unit":     "WEEKLY",                    // Optional: String enum (e.g., "NONE", "DAILY", "WEEKLY")
    "visibility":          "PRIVATE",                   // Optional: String enum (e.g., "PUBLIC", "PRIVATE")
    "point_of_interest_id": 302                         // Optional: Positive integer for point of interest ID
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Event successfully updated. |
  | 400  | Bad Request       | Invalid input data or attempt to assign invalid IDs. |
  | 403  | Forbidden         | User is not authorized to edit the event. |
  | 404  | Not Found         | The specified event does not exist or is not accessible. |

### 3. Delete Event
This endpoint allows users to delete an existing event.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body**: No request body is needed, as the event ID is provided in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Event successfully deleted. |
  | 403  | Forbidden         | User is not authorized to delete the event. |
  | 404  | Not Found         | The specified event does not exist or is not accessible. |

### 4. Search Events
This endpoint allows users to search for events based on various filters.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search
  ```
- **Request Body**: A JSON object based on the event search schema. All fields are optional for flexible filtering.
  ```jsonc
  {
    "title":               "Gathering",                // Optional: String with minimum length of 1 for title filter
    "description":         "Fun event",                // Optional: String with minimum length of 1 for description filter
    "id":                  123,                        // Optional: Positive integer for specific event ID
    "author_id":           101,                        // Optional: Positive integer for author ID filter
    "project_id":          124,                        // Optional: Positive integer for project ID filter
    "start_time":          "2024-10-01T10:00:00",      // Optional: ISO 8601 datetime format for start time filter
    "recurrence_unit":     "WEEKLY",                   // Optional: String enum (e.g., "NONE", "DAILY", "WEEKLY") for recurrence filter
    "visibility":          "PUBLIC",                   // Optional: String enum (e.g., "PUBLIC", "PRIVATE") for visibility filter
    "end_time":            "2024-10-01T12:00:00",      // Optional: ISO 8601 datetime format for end time filter
    "point_of_interest_id": 301,                       // Optional: Positive integer for point of interest ID filter
    "recurrence_interval": 1,                          // Optional: Positive integer for recurrence interval filter
    "households":          [1],                        // Optional: List of positive integers for household ID filter
    "attendees":           [101],                      // Optional: List of positive integers for attendee ID filter
    "tags":                [201]                       // Optional: List of positive integers for tag ID filter
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of matching events returned. |
  | 400  | Bad Request       | Invalid input data in the search criteria. |
  | 404  | Not Found         | No events found for the specified criteria, such as a specific event ID. |

### 5. Add Attendee to Event
This endpoint allows users to add an attendee to an existing event.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body**: A JSON object based on the attendee add schema.
  ```jsonc
  {
    "member_id": 102                                  // Required: Positive integer representing the member ID to add
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Attendee successfully added to the event. |
  | 400  | Bad Request       | The member is already an attendee or invalid data provided. |
  | 403  | Forbidden         | User is not authorized to add the attendee. |
  | 404  | Not Found         | The event or member does not exist or is not accessible. |

### 6. Delete Attendee from Event
This endpoint allows users to remove an attendee from an existing event.

- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body**: No request body is needed, as the event ID and member ID are provided in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Attendee successfully removed from the event. |
  | 400  | Bad Request       | The member is not an attendee of the event. |
  | 403  | Forbidden         | User is not authorized to remove the attendee. |
  | 404  | Not Found         | The event or member does not exist or is not accessible. |

## Error Handling
Common errors when using the Events API include authentication issues, invalid input, and authorization failures. Here are some troubleshooting steps tailored to event management:

- **Authentication Errors (e.g., 401 Unauthorized)**: Ensure the user is logged in and has a household selected. Check the [Security Guide](Endpoint-Guide-[Security]) for proper authentication setup.
- **Bad Request (400)**: Verify that all required fields are provided in the request body and that values meet constraints, such as using valid ISO 8601 datetime formats or positive integers for IDs. Review the request body example for each endpoint.
- **Forbidden (403)**: Confirm that the user has the necessary permissions, such as being the event author or a member of the specified households. Avoid attempting to access or modify events not associated with the user's households.
- **Not Found (404)**: Ensure that the event ID, member ID, or other referenced IDs exist and are accessible to the user. Use the search endpoint to verify IDs before performing actions.
- **General Troubleshooting**: Always include complete and valid data in requests. If errors persist, test with minimal payloads to isolate issues, and refer to response descriptions for specific error details in the `detail` field.

## Tips and Tricks
- Use the search endpoint with optional filters to efficiently retrieve events without fetching all data, reducing unnecessary API calls.
- When creating or updating events, specify datetime fields in ISO 8601 format to avoid parsing errors and ensure cross-compatibility.
- Leverage optional fields like `households` and `attendees` to customize event scope, but validate IDs beforehand using search or other queries to prevent 400 errors.
- For recurring events, set `recurrence_unit` and `recurrence_interval` carefully to match intended scheduling needs.
- Handle partial updates with the edit endpoint by only including changed fields in the request body to minimize data transfer and potential errors.