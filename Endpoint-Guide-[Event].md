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

The Events endpoint enables users to manage events within their household, facilitating schedule organization, activity tracking, and coordination among members. This includes creating, updating, searching, and modifying event details and attendees, which helps streamline daily planning and improve collaboration.

For details on authentication, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Event

- **Description**: This endpoint allows users to create a new event associated with their household. It supports adding details such as title, time, recurrence, and optional attributes like attendees and tags.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events
  ```
- **Request Body Example**: The request body must include all required fields. Below is an example in JSON format with all possible attributes, including example values and comments on whether they are required or optional, along with any constraints. Dates should be in ISO 8601 format.

  ```jsonc
  {
    "title":               "Family Gathering",      // Required: String with minimum length of 1
    "start_time":          "2023-12-25T18:00:00Z",   // Required: ISO 8601 datetime string
    "recurrence_unit":     "NONE",                   // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY"), default is "NONE"
    "visibility":          "PUBLIC",                 // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), default is "PUBLIC"
    "description":         "Annual family meetup",   // Optional: String
    "project_id":          123,                      // Optional: Positive integer representing project ID
    "recurrence_interval": 1,                        // Optional: Positive integer for recurrence interval
    "attendees":           [1, 2, 3],                // Optional: List of member IDs (positive integers)
    "tags":                [101, 102],               // Optional: List of tag IDs (positive integers)
    "end_time":            "2023-12-25T20:00:00Z",   // Optional: ISO 8601 datetime string for end time
    "location":            "Home"                    // Optional: String for event location
  }
  ```

- **HTTP Responses**:

  | Code | Name         | Description |
  |------|--------------|-------------|
  | 201  | Created      | Event successfully created. |
  | 400  | Bad Request  | Invalid input data, such as non-existent attendee or tag IDs. |

### 2. Edit Event

- **Description**: This endpoint allows users to update an existing event's details. Only the provided fields are modified, supporting partial updates for attributes like title, time, or attendees.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /events/{event_id}
  ```
- **Request Body Example**: All fields are optional to allow partial updates. Below is an example in JSON format with all possible attributes, including example values and comments on whether they are required or optional, along with any constraints.

  ```jsonc
  {
    "title":               "Updated Gathering",     // Optional: String with minimum length of 1
    "description":         "Revised annual meetup",  // Optional: String
    "start_time":          "2023-12-26T18:00:00Z",   // Optional: ISO 8601 datetime string
    "end_time":            "2023-12-26T20:00:00Z",   // Optional: ISO 8601 datetime string for end time
    "project_id":          124,                      // Optional: Positive integer representing project ID
    "recurrence_interval": 2,                        // Optional: Positive integer for recurrence interval
    "attendees":           [1, 4],                   // Optional: List of member IDs (positive integers)
    "tags":                [101],                    // Optional: List of tag IDs (positive integers)
    "recurrence_unit":     "WEEKLY",                 // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY")
    "visibility":          "PRIVATE",                // Optional: Enum value (e.g., "PUBLIC", "PRIVATE")
    "location":            "Park"                    // Optional: String for event location
  }
  ```

- **HTTP Responses**:

  | Code | Name         | Description |
  |------|--------------|-------------|
  | 200  | OK           | Event successfully updated. |
  | 400  | Bad Request  | Invalid input data, such as non-existent attendee or tag IDs. |
  | 403  | Forbidden    | User is not authorized to edit the event. |
  | 404  | Not Found    | Event does not exist or is not in the user's household. |

### 3. Delete Event

- **Description**: This endpoint allows users to delete an existing event from their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the event ID is provided in the path.
- **HTTP Responses**:

  | Code | Name         | Description |
  |------|--------------|-------------|
  | 204  | No Content   | Event successfully deleted. |
  | 403  | Forbidden    | User is not authorized to delete the event. |
  | 404  | Not Found    | Event does not exist or is not in the user's household. |

### 4. Search Events

- **Description**: This endpoint allows users to search for events within their household based on various filters. It returns a list of matching events or a single event if an ID is specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/search/
  ```
- **Request Body Example**: All fields are optional to allow flexible filtering. Below is an example in JSON format with all possible attributes, including example values and comments on whether they are required or optional, along with any constraints.

  ```jsonc
  {
    "title":               "Gathering",             // Optional: String to filter by title
    "description":         "Meetup",                // Optional: String to filter by description
    "id":                  1,                       // Optional: Positive integer to filter by event ID
    "author_id":           123,                     // Optional: Positive integer to filter by author ID
    "household_id":        456,                     // Optional: Positive integer to filter by household ID (note: restricted to user's household)
    "project_id":          124,                     // Optional: Positive integer to filter by project ID
    "start_time":          "2023-12-25T18:00:00Z",  // Optional: ISO 8601 datetime string to filter by start time
    "recurrence_unit":     "NONE",                  // Optional: Enum value (e.g., "NONE", "DAILY", "WEEKLY") to filter by recurrence unit
    "visibility":          "PUBLIC",                // Optional: Enum value (e.g., "PUBLIC", "PRIVATE") to filter by visibility
    "end_time":            "2023-12-25T20:00:00Z",  // Optional: ISO 8601 datetime string to filter by end time
    "location":            "Home",                  // Optional: String to filter by location
    "recurrence_interval": 1,                       // Optional: Positive integer to filter by recurrence interval
    "attendees":           [{"id": 1, "name": "John"}], // Optional: List of attendee objects (typically includes ID and other details)
    "tags":                [101, 102]               // Optional: List of tag IDs (positive integers)
  }
  ```

- **HTTP Responses**:

  | Code | Name         | Description |
  |------|--------------|-------------|
  | 200  | OK           | Events successfully retrieved. |
  | 404  | Not Found    | Specified event ID not found. |

### 5. Add Attendee to Event

- **Description**: This endpoint allows users to add a member as an attendee to an existing event.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /events/{event_id}/attendees
  ```
- **Request Body Example**: The request body requires the member ID. Below is an example in JSON format with the attribute, including an example value and comments on whether it is required or optional, along with any constraints.

  ```jsonc
  {
    "member_id": 123                          // Required: Positive integer representing the member ID
  }
  ```

- **HTTP Responses**:

  | Code | Name         | Description |
  |------|--------------|-------------|
  | 201  | Created      | Attendee successfully added to the event. |
  | 400  | Bad Request  | Member is already an attendee or invalid input. |
  | 403  | Forbidden    | User is not authorized to add attendees (must be event author or the member). |
  | 404  | Not Found    | Event or member does not exist. |

### 6. Delete Attendee from Event

- **Description**: This endpoint allows users to remove a member from an event's attendees list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /events/{event_id}/attendees/{member_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the event ID and member ID are provided in the path.
- **HTTP Responses**:

  | Code | Name         | Description |
  |------|--------------|-------------|
  | 204  | No Content   | Attendee successfully removed from the event. |
  | 400  | Bad Request  | Member is not an attendee or invalid input. |
  | 403  | Forbidden    | User is not authorized to remove attendees (must be event author or the member). |
  | 404  | Not Found    | Event or member does not exist. |

## Error Handling

Common errors when using the Events endpoint include:

- **400 Bad Request**: Occurs when input data is invalid, such as providing non-existent IDs for attendees or tags. To troubleshoot, verify that all IDs are correct and exist within the household context.
- **403 Forbidden**: Happens when the user lacks permission, such as not being the event author or the relevant member. Ensure the user has the appropriate role and access.
- **404 Not Found**: Triggered when the specified event or related resource (e.g., member) does not exist. Check that the IDs in the request match existing records.
- **Other Errors**: General HTTP errors may occur due to authentication issues or server problems. Always refer to the response details for specific error messages and consult the [Security Guide](Endpoint-Guide-[Security]) for authentication troubleshooting.

## Tips and Tricks

- Use ISO 8601 format (e.g., "2023-12-25T18:00:00Z") for all date and time fields to ensure compatibility and avoid parsing errors.
- When searching for events, start with broad filters and refine them to efficiently narrow down results.
- For endpoints that support optional fields, such as creating or updating events, only include necessary attributes to keep requests concise.
- Handle all possible error responses in your application code to provide user-friendly messages, improving the overall experience.
- Validate IDs and data locally before sending requests to reduce the likelihood of 400 or 404 errors.