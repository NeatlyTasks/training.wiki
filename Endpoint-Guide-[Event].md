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
The Events endpoint allows users to manage events within the Neatly backend API. This includes creating, updating, searching, and deleting events, as well as managing attendees. Events are useful for organizing schedules, tracking participants, and associating metadata like tags or projects, making it easier to coordinate activities within a household.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Event
- **Description**: This endpoint is used to create a new event associated with the user's household. It supports optional fields for details like attendees, tags, and recurrence.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body Example**: The request body must be in JSON format. All required fields must be provided, while optional fields can be omitted or included as needed.
  ```jsonc
  {
    "title":               "Team Meeting",          // Required: The title of the event (string, minimum length 1)
    "start_time":          "2023-10-01T10:00:00Z",  // Required: Start time in ISO 8601 format (datetime)
    "recurrence_unit":     "NONE",                  // Optional: Recurrence unit (enum: "NONE", "DAILY", "WEEKLY", "MONTHLY", "YEARLY"; default is "NONE")
    "visibility":          "PUBLIC",                // Optional: Event visibility (enum: "PUBLIC", "PRIVATE"; default is "PUBLIC")
    "description":         "Discuss project updates",// Optional: A description of the event (string, minimum length 1)
    "project_id":          123,                     // Optional: ID of the associated project (positive integer)
    "recurrence_interval": 1,                       // Optional: Interval for recurrence (positive integer)
    "attendees":           [1, 2, 3],               // Optional: List of member IDs to attend the event (array of positive integers)
    "tags":                [101, 102],              // Optional: List of tag IDs associated with the event (array of positive integers)
    "end_time":            "2023-10-01T11:00:00Z",  // Optional: End time in ISO 8601 format (datetime)
    "location":            "Conference Room"        // Optional: Location of the event (string)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Event successfully created |
  | 400  | Bad Request   | Invalid input, such as non-existent attendee or tag IDs |

### 2. Edit Event
- **Description**: This endpoint allows updating an existing event's details. Only the fields provided in the request are modified, supporting partial updates.
- **Authentication**: Requires the user to be logged in and have a household selected. Additionally, the user must be the event's author.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body Example**: The request body is optional for fields not being updated. All fields are optional to allow partial changes.
  ```jsonc
  {
    "title":               "Updated Meeting",       // Optional: The title of the event (string, minimum length 1)
    "description":         "Revised agenda",        // Optional: A description of the event (string, minimum length 1)
    "start_time":          "2023-10-01T11:00:00Z",  // Optional: Start time in ISO 8601 format (datetime)
    "end_time":            "2023-10-01T12:00:00Z",  // Optional: End time in ISO 8601 format (datetime)
    "project_id":          124,                     // Optional: ID of the associated project (positive integer)
    "recurrence_interval": 2,                       // Optional: Interval for recurrence (positive integer)
    "attendees":           [2, 3],                  // Optional: List of member IDs to attend the event (array of positive integers)
    "tags":                [102, 103],              // Optional: List of tag IDs associated with the event (array of positive integers)
    "recurrence_unit":     "WEEKLY",                // Optional: Recurrence unit (enum: "NONE", "DAILY", "WEEKLY", "MONTHLY", "YEARLY")
    "visibility":          "PRIVATE",               // Optional: Event visibility (enum: "PUBLIC", "PRIVATE")
    "location":            "New Location"           // Optional: Location of the event (string)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Event successfully updated |
  | 400  | Bad Request   | Invalid input, such as non-existent attendee or tag IDs |
  | 403  | Forbidden     | User is not authorized to edit the event |
  | 404  | Not Found     | Event does not exist or is not in the user's household |

### 3. Delete Event
- **Description**: This endpoint is used to delete an existing event from the system.
- **Authentication**: Requires the user to be logged in and have a household selected. The user must be the event's author.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body**: No request body is needed, as the event ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Event successfully deleted |
  | 403  | Forbidden     | User is not authorized to delete the event |
  | 404  | Not Found     | Event does not exist or is not in the user's household |

### 4. Search Events
- **Description**: This endpoint allows searching for events within the user's household based on various criteria. It returns a list of matching events or a single event if an ID is specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search/
  ```
- **Request Body Example**: All fields are optional, allowing flexible filtering. Provide only the fields you want to use for searching.
  ```jsonc
  {
    "title":               "Meeting",               // Optional: Filter by event title (string, minimum length 1)
    "description":         "Project update",        // Optional: Filter by event description (string, minimum length 1)
    "id":                  123,                     // Optional: Filter by specific event ID (positive integer)
    "author_id":           456,                     // Optional: Filter by author ID (positive integer)
    "household_id":        789,                     // Optional: Filter by household ID (positive integer; typically not needed as it's restricted to the user's household)
    "project_id":          124,                     // Optional: Filter by project ID (positive integer)
    "start_time":          "2023-10-01T10:00:00Z",  // Optional: Filter by start time in ISO 8601 format (datetime)
    "recurrence_unit":     "WEEKLY",                // Optional: Filter by recurrence unit (enum: "NONE", "DAILY", "WEEKLY", "MONTHLY", "YEARLY")
    "visibility":          "PUBLIC",                // Optional: Filter by visibility (enum: "PUBLIC", "PRIVATE")
    "end_time":            "2023-10-01T11:00:00Z",  // Optional: Filter by end time in ISO 8601 format (datetime)
    "location":            "Conference Room",       // Optional: Filter by location (string)
    "recurrence_interval": 1,                       // Optional: Filter by recurrence interval (positive integer)
    "attendees":           [{"id": 1}, {"id": 2}],   // Optional: Filter by list of attendees (array of objects with member details, but typically use IDs)
    "tags":                [101, 102]               // Optional: Filter by list of tag IDs (array of positive integers)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Events successfully retrieved |
  | 404  | Not Found     | Specified event ID not found |

### 5. Add Attendee to Event
- **Description**: This endpoint adds a member as an attendee to an existing event. The user must be the event's author or the attendee being added.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body Example**: The request body contains the member ID to add.
  ```jsonc
  {
    "member_id": 123                               // Required: ID of the member to add as an attendee (positive integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Attendee successfully added |
  | 400  | Bad Request   | Member is already an attendee or invalid input |
  | 403  | Forbidden     | User is not authorized to add attendees |
  | 404  | Not Found     | Event or member does not exist |

### 6. Delete Attendee from Event
- **Description**: This endpoint removes a member from an event's attendees. The user must be the event's author or the attendee being removed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body**: No request body is needed, as the event ID and member ID are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Attendee successfully removed |
  | 400  | Bad Request   | Member is not an attendee |
  | 403  | Forbidden     | User is not authorized to remove attendees |
  | 404  | Not Found     | Event or member does not exist |

## Error Handling
Common errors when using the Events endpoints include authentication issues, invalid input, permission denials, and resource not found errors. For example:
- **400 Bad Request**: Occurs when input data is invalid, such as non-existent IDs for attendees or tags. Troubleshooting: Verify that all IDs are correct and exist in the system by checking related endpoints or data sources.
- **403 Forbidden**: Happens when the user lacks permission, such as not being the event author. Troubleshooting: Ensure the user is logged in with the correct account and has the necessary roles.
- **404 Not Found**: Indicates that the requested event or related entity does not exist. Troubleshooting: Confirm the ID is valid and belongs to the user's household.
- **401 Unauthorized**: May occur due to authentication failures; refer to the [Security Guide](Endpoint-Guide-[Security]) for details on resolving login issues.
Always check the response body for detailed error messages, which provide specific reasons for the failure.

## Tips and Tricks
- Use ISO 8601 format (e.g., "2023-10-01T10:00:00Z") for date and time fields to ensure compatibility and avoid parsing errors.
- For optional fields, only include them in the request body if you intend to set or update them, as this reduces unnecessary data transfer.
- When searching events, start with broad criteria and refine them to efficiently narrow down results.
- Validate IDs for attendees, tags, and projects before sending requests to minimize 400 errors; consider using search endpoints to verify existence first.
- Handle partial updates carefully in the Edit Event endpoint by only providing the fields that need changing.
- If frequently managing events, consider scripting or using API clients that support JSON formatting for easier interaction.