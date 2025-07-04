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
The Events endpoint allows users to manage events within the Neatly backend API, facilitating scheduling, updates, and searches for events associated with households. This feature supports organizing activities, tracking attendees, and applying tags for better categorization, enhancing collaboration and time management in a household setting.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Event
- **Description**: This endpoint is used to create a new event associated with the user's household. It supports adding details like title, time, recurrence, and optional attributes such as attendees and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /events
  ```
- **Request body example**: The request body must include required fields and can include optional fields. Below is an example in JSON format with all possible attributes. Dates should be in ISO 8601 format.
  ```jsonc
  {
    "title":               "Family Gathering",          // Required: String, minimum length 1
    "start_time":          "2023-10-01T14:00:00Z",      // Required: ISO 8601 datetime format
    "recurrence_unit":     "NONE",                      // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY", "MONTHLY"), default "NONE"
    "visibility":          "PUBLIC",                    // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), default "PUBLIC"
    "description":         "A fun family event",        // Optional: String, minimum length 1
    "project_id":          123,                         // Optional: Positive integer, ID of a project
    "recurrence_interval": 1,                           // Optional: Positive integer, interval for recurrence
    "attendees":           [1, 2, 3],                   // Optional: List of positive integers, member IDs
    "tags":                [101, 102],                  // Optional: List of positive integers, tag IDs
    "end_time":            "2023-10-01T16:00:00Z",      // Optional: ISO 8601 datetime format
    "point_of_interest_id": 456                         // Optional: Positive integer, ID of a point of interest
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Event successfully created |
  | 400  | Bad Request   | Invalid attendee or tag IDs provided |

### 2. Edit Event
- **Description**: This endpoint allows updating an existing event's details, such as title, time, or associated attendees and tags. Only the event's author can make changes, and updates are partial based on provided fields.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request body example**: All fields are optional to support partial updates. Below is an example with all possible attributes.
  ```jsonc
  {
    "title":               "Updated Gathering",         // Optional: String, minimum length 1
    "description":         "Revised event details",     // Optional: String, minimum length 1
    "start_time":          "2023-10-02T14:00:00Z",      // Optional: ISO 8601 datetime format
    "end_time":            "2023-10-02T16:00:00Z",      // Optional: ISO 8601 datetime format
    "project_id":          124,                         // Optional: Positive integer, ID of a project
    "recurrence_interval": 2,                           // Optional: Positive integer, interval for recurrence
    "attendees":           [1, 4],                      // Optional: List of positive integers, member IDs
    "tags":                [101],                       // Optional: List of positive integers, tag IDs
    "recurrence_unit":     "WEEKLY",                    // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY", "MONTHLY")
    "visibility":          "PRIVATE",                   // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "point_of_interest_id": 457                         // Optional: Positive integer, ID of a point of interest
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Event successfully updated |
  | 400  | Bad Request   | Invalid attendee or tag IDs provided |
  | 403  | Forbidden     | User is not authorized to edit the event |
  | 404  | Not Found     | Event does not exist or is not in the user's household |

### 3. Delete Event
- **Description**: This endpoint is used to delete an existing event from the system. Only the event's author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request body example**: No request body is needed for this endpoint, as the event ID is provided in the path.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Event successfully deleted |
  | 403  | Forbidden     | User is not authorized to delete the event |
  | 404  | Not Found     | Event does not exist or is not in the user's household |

### 4. Search Events
- **Description**: This endpoint enables searching for events within the user's household based on various criteria. It returns a list of matching events or a single event if an ID is specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /events/search
  ```
- **Request body example**: All fields are optional to allow flexible filtering. Below is an example with all possible attributes.
  ```jsonc
  {
    "title":               "Gathering",                 // Optional: String, minimum length 1, for title matching
    "description":         "Fun event",                 // Optional: String, minimum length 1, for description matching
    "id":                  123,                         // Optional: Positive integer, specific event ID to retrieve
    "author_id":           1,                           // Optional: Positive integer, ID of the event author
    "household_id":        456,                         // Optional: Positive integer, ID of the household (typically restricted to current household)
    "project_id":          124,                         // Optional: Positive integer, ID of a project
    "start_time":          "2023-10-01T00:00:00Z",      // Optional: ISO 8601 datetime format, for start time filtering
    "recurrence_unit":     "WEEKLY",                    // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY", "MONTHLY")
    "visibility":          "PUBLIC",                    // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "end_time":            "2023-10-31T23:59:59Z",      // Optional: ISO 8601 datetime format, for end time filtering
    "point_of_interest_id": 457,                        // Optional: Positive integer, ID of a point of interest
    "recurrence_interval": 1,                           // Optional: Positive integer, interval for recurrence
    "attendees":           [{"id": 1, "name": "User1"}], // Optional: List of attendee objects, but typically use IDs for filtering
    "tags":                [101, 102]                   // Optional: List of positive integers, tag IDs
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of events matching the search criteria returned |
  | 404  | Not Found     | Specified event ID not found |

### 5. Add Attendee to Event
- **Description**: This endpoint allows adding a member as an attendee to an existing event. Only the event's author or the member themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request body example**: The request body contains the member ID to add. Below is an example.
  ```jsonc
  {
    "member_id": 2                                // Required: Positive integer, ID of the member to add as attendee
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Attendee successfully added to the event |
  | 400  | Bad Request   | Member is already an attendee or invalid member ID |
  | 403  | Forbidden     | User is not authorized to add attendees |
  | 404  | Not Found     | Event or member does not exist |

### 6. Delete Attendee from Event
- **Description**: This endpoint is used to remove a member from an event's attendees list. Only the event's author or the member themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request body example**: No request body is needed, as the event ID and member ID are provided in the path.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Attendee successfully removed from the event |
  | 400  | Bad Request   | Member is not an attendee |
  | 403  | Forbidden     | User is not authorized to remove attendees |
  | 404  | Not Found     | Event or member does not exist |

## Error Handling
- **400 Bad Request**: Occurs when invalid data is submitted, such as non-existent IDs for attendees or tags. Troubleshooting: Verify that all IDs are correct and exist in the system by checking related endpoints or data sources.
- **403 Forbidden**: Happens when the user lacks permission, for example, if they are not the event author. Troubleshooting: Ensure the user is authenticated and has the necessary role or ownership.
- **404 Not Found**: Triggered when a specified resource, like an event or member, does not exist. Troubleshooting: Confirm the ID is valid and belongs to the user's household, and use search endpoints to verify existence.
- **401 Unauthorized**: May occur due to authentication issues. Troubleshooting: Refer to the [Security Guide](Endpoint-Guide-[Security]) for proper authentication setup.
- General advice: Always check the response body for detailed error messages, and handle date formats correctly to avoid parsing errors.

## Tips and Tricks
- Use ISO 8601 format (e.g., "2023-10-01T14:00:00Z") for all date and time fields to ensure compatibility.
- When working with IDs (e.g., for members, tags, or projects), first retrieve valid IDs using search or list endpoints to avoid common errors.
- For partial updates in the Edit Event endpoint, only include the fields that need to be changed to minimize data transfer and reduce error risks.
- Leverage the Search Events endpoint for efficient filtering; start with broad criteria and refine as needed.
- Always handle optional fields carefully; omitting them can default to system values, which may be suitable for many use cases.
- Test endpoints with minimal required fields first to understand baseline behavior before adding complexity.