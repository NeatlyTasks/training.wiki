## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Event](#1-create-event)
  - [2. Edit Event](#2-edit-event)
  - [3. Delete Event](#3-delete-event)
  - [4. Search Events](#4-search-events)
  - [5. Add Attendee](#5-add-attendee)
  - [6. Remove Attendee](#6-remove-attendee)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
Based on the last 5 commits affecting the Events API and schema, the following changes have been made. Summaries focus on user-impacting modifications to endpoints, schemas, or behaviors.

- **July 11, 2025**:
  - Minor updates to documentation in the event schema and API endpoints; no functional changes affect users.
  
- **July 7, 2025**:
  - **Breaking Change:** Added support for events associated with multiple households. The `households` field is now included in create, update, and search request schemas, requiring updates to applications that interact with these endpoints.
  - Minor addition of a development placeholder in the API; no impact on current functionality.

## Overview
The Events API allows users to manage events within their households, enabling features like scheduling, sharing, and coordination of activities. This helps streamline organization and collaboration among household members.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Event
Description: Enables users to create a new event, optionally associating it with multiple households, attendees, and tags.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /events
```

Request body example:
```jsonc
{
  "title":                "Family Gathering",       // Required: The title of the event (string, min length 1)
  "start_time":           "2025-07-15T18:00:00",    // Required: Start time in ISO 8601 format
  "recurrence_unit":      "NONE",                   // Optional: Recurrence unit (e.g., "DAILY", "WEEKLY"), default is "NONE"
  "visibility":           "PUBLIC",                 // Optional: Visibility setting (e.g., "PUBLIC", "PRIVATE"), default is "PUBLIC"
  "description":          "A fun family event",     // Optional: Description of the event (string, min length 1)
  "project_id":           123,                      // Optional: ID of the associated project (positive integer)
  "recurrence_interval":  1,                        // Optional: Interval for recurrence (positive integer)
  "households":           [1, 2],                   // Optional: List of household IDs (positive integers), defaults to current household if not provided
  "attendees":            [101, 102],               // Optional: List of member IDs to attend (positive integers)
  "tags":                 [201, 202],               // Optional: List of tag IDs (positive integers)
  "end_time":             "2025-07-15T20:00:00",    // Optional: End time in ISO 8601 format
  "point_of_interest_id": 301                       // Optional: ID of the point of interest (positive integer)
}
```

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 201  | Created       | Event was successfully created |
| 400  | Bad Request   | Invalid input data, such as non-existent IDs or missing required fields |
| 403  | Forbidden     | User is not authorized to create the event for the specified households |

### 2. Edit Event
Description: Allows users to update an existing event's details, including optional changes to households, attendees, and tags.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
PUT /events/{event_id}
```

Request body example:
```jsonc
{
  "title":                "Updated Gathering",      // Optional: The title of the event (string, min length 1)
  "description":          "Revised description",    // Optional: Description of the event (string, min length 1)
  "start_time":           "2025-07-16T18:00:00",    // Optional: Start time in ISO 8601 format
  "end_time":             "2025-07-16T20:00:00",    // Optional: End time in ISO 8601 format
  "project_id":           124,                      // Optional: ID of the associated project (positive integer)
  "recurrence_interval":  2,                        // Optional: Interval for recurrence (positive integer)
  "households":           [2, 3],                   // Optional: List of household IDs (positive integers)
  "attendees":            [102, 103],               // Optional: List of member IDs to attend (positive integers)
  "tags":                 [202, 203],               // Optional: List of tag IDs (positive integers)
  "recurrence_unit":      "WEEKLY",                 // Optional: Recurrence unit (e.g., "DAILY", "WEEKLY")
  "visibility":           "PRIVATE",                // Optional: Visibility setting (e.g., "PUBLIC", "PRIVATE")
  "point_of_interest_id": 302                       // Optional: ID of the point of interest (positive integer)
}
Note: Only provided fields are updated; all fields are optional for partial updates.

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK            | Event was successfully updated |
| 400  | Bad Request   | Invalid input data, such as non-existent IDs or empty households list |
| 403  | Forbidden     | User is not authorized to edit the event or assign inaccessible households |
| 404  | Not Found     | Event does not exist or is not accessible |

### 3. Delete Event
Description: Enables users to delete an existing event.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
DELETE /events/{event_id}
```

Request body: No request body is needed for this endpoint.

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 204  | No Content    | Event was successfully deleted |
| 403  | Forbidden     | User is not authorized to delete the event |
| 404  | Not Found     | Event does not exist or is not accessible |

### 4. Search Events
Description: Allows users to search for events based on various criteria, returning a list of matching events accessible to the user.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /events/search
```

Request body example:
```jsonc
{
  "title":               "Gathering",              // Optional: Filter by event title (string, min length 1)
  "description":         "Fun event",              // Optional: Filter by event description (string, min length 1)
  "id":                  123,                      // Optional: Filter by specific event ID (positive integer)
  "author_id":           101,                      // Optional: Filter by author ID (positive integer)
  "project_id":          124,                      // Optional: Filter by project ID (positive integer)
  "start_time":          "2025-07-15T18:00:00",    // Optional: Filter by start time in ISO 8601 format
  "recurrence_unit":     "NONE",                   // Optional: Filter by recurrence unit (e.g., "DAILY", "WEEKLY")
  "visibility":          "PUBLIC",                 // Optional: Filter by visibility setting (e.g., "PUBLIC", "PRIVATE")
  "end_time":            "2025-07-15T20:00:00",    // Optional: Filter by end time in ISO 8601 format
  "point_of_interest_id": 301,                     // Optional: Filter by point of interest ID (positive integer)
  "recurrence_interval": 1,                        // Optional: Filter by recurrence interval (positive integer)
  "households":          [1, 2],                   // Optional: Filter by list of household IDs (positive integers)
  "attendees":           [101, 102],               // Optional: Filter by list of attendee IDs (positive integers)
  "tags":                [201, 202]                // Optional: Filter by list of tag IDs (positive integers)
}
Note: All fields are optional; if no filters are provided, it returns all accessible events.

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK            | List of matching events returned |
| 400  | Bad Request   | Invalid input data in search criteria |
| 404  | Not Found     | Specific event ID searched and not found |

### 5. Add Attendee
Description: Allows users to add an attendee to an existing event.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /events/{event_id}/attendees
```

Request body example:
```jsonc
{
  "member_id": 102                               // Required: ID of the member to add as an attendee (positive integer)
}
```

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 201  | Created       | Attendee was successfully added |
| 400  | Bad Request   | Member is already an attendee or invalid input |
| 403  | Forbidden     | User is not authorized to add the attendee |
| 404  | Not Found     | Event or member does not exist |

### 6. Remove Attendee
Description: Enables users to remove an attendee from an existing event.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
DELETE /events/{event_id}/attendees/{member_id}
```

Request body: No request body is needed for this endpoint.

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 204  | No Content    | Attendee was successfully removed |
| 400  | Bad Request   | Member is not an attendee or invalid input |
| 403  | Forbidden     | User is not authorized to remove the attendee |
| 404  | Not Found     | Event or member does not exist |

## Error Handling
Common errors when using the Events API include:
- **400 Bad Request**: Occurs when input data is invalid, such as non-existent IDs, missing required fields, or incorrect formats. Troubleshooting: Verify all IDs and data types in the request body, and ensure dates are in ISO 8601 format.
- **403 Forbidden**: Happens when the user lacks permission, such as trying to access or modify events not associated with their households. Troubleshooting: Confirm the user is logged in, has a household selected, and is authorized for the action (e.g., only the event author can edit or delete).
- **404 Not Found**: Returned when the specified event or related entity (e.g., member, household) does not exist or is inaccessible. Troubleshooting: Check that the event ID or other referenced IDs are correct and that the user has access to the associated households.
Always review the response details for specific error messages to guide corrections.

## Tips and Tricks
- Use the search endpoint with optional filters to efficiently retrieve specific events, reducing the need for multiple requests.
- When creating or updating events, include only necessary fields to keep requests concise, as all fields are optional except for required ones like `title` and `start_time`.
- Handle household associations carefully; if no households are specified in create operations, the event defaults to the current household.
- For attendee management, ensure member IDs are valid and that the user has the right to add or remove attendees to avoid common errors.
- Test requests with minimal data first to understand default behaviors, such as recurrence and visibility settings.