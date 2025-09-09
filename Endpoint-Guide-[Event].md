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
This section summarizes the key changes to the Events API based on the last three commits that modified the relevant API and schema files. Changes are listed in reverse chronological order, focusing on aspects that affect API usage.

- **September 09, 2025**:
  - Added field validators in event schemas to handle empty string inputs for description fields, ensuring consistent data handling.
  - Updated response schemas to include validation logic, which may improve error messages but does not alter existing endpoints.

- **August 24, 2025**:
  - Corrected the order of relationship comments in the event model for clarity; this is a documentation update with no impact on API behavior or usage.

- **August 03, 2025**:
  - **Breaking Change:** Updated endpoint paths to include trailing slashes (e.g., changed from `/events/{event_id}` to `/events/{event_id}/`) for URL consistency, requiring updates to client requests.
  - Added a commented-out middleware for handling trailing slashes globally, which is not active and does not affect current usage.

## Overview
The Events API allows users to manage events within a household context, such as creating schedules, inviting attendees, and searching for events. This feature helps organize activities, track recurrences, and control visibility, making it easier to coordinate group tasks and personal reminders.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Events API. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body examples (if applicable), and possible HTTP responses.

### 1. Create Event
- **Description**: Creates a new event associated with one or more households. If no households are specified, it defaults to the current household. Attendees and tags can be included for validation.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body Example**: The request body must conform to the event creation schema. All attributes are provided with example values and comments indicating if they are required or optional, along with any constraints.
  ```jsonc
  {
    "title":               "Team Meeting",          // Required: String, minimum length 1
    "start_time":          "2023-10-01T10:00:00Z",  // Required: ISO 8601 datetime string in UTC
    "recurrence_unit":     "DAILY",                 // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY"), default is "NONE"
    "visibility":          "PUBLIC",                // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), default is "PUBLIC"
    "description":         "Discuss project updates",// Optional: String, minimum length 1 if provided
    "project_id":          123,                     // Optional: Positive integer, ID of an associated project
    "recurrence_interval": 7,                       // Optional: Positive integer, number of recurrence units (e.g., every 7 days)
    "households":          [1, 2],                  // Optional: List of positive integers, household IDs (defaults to current household if empty)
    "attendees":           [101, 102],              // Optional: List of positive integers, member IDs to invite
    "tags":                [201, 202],              // Optional: List of positive integers, tag IDs for categorization
    "end_time":            "2023-10-01T11:00:00Z",  // Optional: ISO 8601 datetime string in UTC for event end time
    "point_of_interest_id": 301                     // Optional: Positive integer, ID of a point of interest
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Event successfully created. |
  | 400  | Bad Request       | Invalid input, such as missing required fields or invalid IDs. |
  | 403  | Forbidden         | User is not authorized, e.g., not a member of the specified households. |
  | 404  | Not Found         | Resource not found, though less common for creation. |

### 2. Edit Event
- **Description**: Updates an existing event. Only the fields provided in the request are modified, with validation for relationships like households and attendees.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body Example**: The request body follows the event update schema, with all fields optional to allow partial updates.
  ```jsonc
  {
    "title":               "Updated Meeting",       // Optional: String, minimum length 1 if provided
    "description":         "Revised agenda",        // Optional: String, minimum length 1 if provided
    "start_time":          "2023-10-02T10:00:00Z",  // Optional: ISO 8601 datetime string in UTC
    "end_time":            "2023-10-02T11:00:00Z",  // Optional: ISO 8601 datetime string in UTC
    "project_id":          124,                     // Optional: Positive integer, ID of an associated project
    "recurrence_interval": 14,                      // Optional: Positive integer, number of recurrence units
    "households":          [2],                     // Optional: List of positive integers, household IDs (must not be empty if provided)
    "attendees":           [101],                   // Optional: List of positive integers, member IDs to update
    "tags":                [202],                   // Optional: List of positive integers, tag IDs to update
    "recurrence_unit":     "WEEKLY",                // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY")
    "visibility":          "PRIVATE",               // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "point_of_interest_id": 302                     // Optional: Positive integer, ID of a point of interest
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Event successfully updated. |
  | 400  | Bad Request       | Invalid input, such as invalid IDs or empty households list. |
  | 403  | Forbidden         | User is not the author or not authorized for the households. |
  | 404  | Not Found         | Event does not exist or is not accessible. |

### 3. Delete Event
- **Description**: Deletes an existing event. Only the event author can perform this action if the event is associated with their households.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as it operates on the event ID in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Event successfully deleted. |
  | 403  | Forbidden         | User is not the author or not authorized. |
  | 404  | Not Found         | Event does not exist or is not accessible. |

### 4. Search Events
- **Description**: Searches for events based on provided criteria, returning a list of matching events accessible to the user within their households. If an event ID is specified, it returns a single event or an error if not found.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search
  ```
- **Request Body Example**: The request body uses the search schema, with all fields optional for flexible filtering.
  ```jsonc
  {
    "title":               "Meeting",               // Optional: String, minimum length 1 for exact match
    "description":         "Project update",        // Optional: String, minimum length 1 for exact match
    "id":                  123,                     // Optional: Positive integer, specific event ID to search
    "author_id":           101,                     // Optional: Positive integer, ID of the event author
    "project_id":          124,                     // Optional: Positive integer, ID of an associated project
    "start_time":          "2023-10-01T10:00:00Z",  // Optional: ISO 8601 datetime string in UTC for exact match
    "recurrence_unit":     "DAILY",                 // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY")
    "visibility":          "PUBLIC",                // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "end_time":            "2023-10-01T11:00:00Z",  // Optional: ISO 8601 datetime string in UTC for exact match
    "point_of_interest_id": 301,                    // Optional: Positive integer, ID of a point of interest
    "recurrence_interval": 7,                       // Optional: Positive integer, number of recurrence units
    "households":          [1],                     // Optional: List of positive integers, household IDs to filter by
    "attendees":           [101],                   // Optional: List of positive integers, member IDs to filter by
    "tags":                [201]                    // Optional: List of positive integers, tag IDs to filter by
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of matching events returned. |
  | 404  | Not Found         | No events match the search criteria, especially if a specific ID is provided. |

### 5. Add Attendee to Event
- **Description**: Adds a member as an attendee to an existing event. Only the event author or the attendee themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body Example**: The request body specifies the member ID to add.
  ```jsonc
  {
    "member_id": 101                              // Required: Positive integer, ID of the member to add as attendee
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Attendee successfully added to the event. |
  | 400  | Bad Request       | Member is already an attendee or invalid input. |
  | 403  | Forbidden         | User is not authorized (not the author or attendee). |
  | 404  | Not Found         | Event or member does not exist or is not accessible. |

### 6. Delete Attendee from Event
- **Description**: Removes a member from the attendees of an existing event. Only the event author or the attendee themselves can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body**: No request body is needed, as the event ID and member ID are in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Attendee successfully removed from the event. |
  | 400  | Bad Request       | Member is not an attendee or invalid input. |
  | 403  | Forbidden         | User is not authorized (not the author or attendee). |
  | 404  | Not Found         | Event or member does not exist or is not accessible. |

## Error Handling
When using the Events API, common errors may occur due to invalid input, authorization issues, or resource conflicts. Here are some typical scenarios and troubleshooting steps:

- **400 Bad Request**: This often results from invalid data, such as missing required fields, invalid IDs, or incorrect formats (e.g., non-ISO datetime strings). Ensure all required fields are provided and IDs reference existing resources. Check the response detail for specific error messages.
- **403 Forbidden**: Indicates a lack of permission, such as attempting to modify an event in a household you are not a member of or editing an event you did not author. Verify your authentication and household association before retrying.
- **404 Not Found**: Occurs when the specified event, member, household, or other resource does not exist or is not accessible. Confirm resource IDs are correct and that you have access rights.
- **General Troubleshooting**: Always include complete request bodies and use UTC for datetime fields. If errors persist, review the authentication token and ensure a household is selected in your session.

## Tips and Tricks
To make the most of the Events API, consider the following best practices:

- Use the search endpoint with optional filters to efficiently retrieve specific events, reducing the need for multiple requests.
- When creating or updating events, specify datetime fields in ISO 8601 format with UTC to avoid timezone-related issues.
- Leverage optional fields like tags and attendees to add context, but validate IDs beforehand to minimize 400 errors.
- For recurring events, carefully set recurrence_unit and recurrence_interval to match your intended schedule.
- Handle partial updates with the edit endpoint by only including changed fields to keep requests concise and efficient.