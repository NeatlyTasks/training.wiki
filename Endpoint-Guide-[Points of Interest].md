## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a New Point of Interest](#1-create-a-new-point-of-interest)
  - [2. Search for Points of Interest](#2-search-for-points-of-interest)
  - [3. Update an Existing Point of Interest](#3-update-an-existing-point-of-interest)
  - [4. Delete a Point of Interest](#4-delete-a-point-of-interest)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes changes to the Points of Interest API based on the last three commits. Only one commit affected the API, with no changes to the schema files.

- **July 11, 2025**
  - Updated the docstring for the search endpoint to improve readability and correctness.

## Overview
The Points of Interest endpoint enables users to manage and interact with locations or significant places associated with their household. This feature supports creating, searching, updating, and deleting points to help organize and access relevant information efficiently, such as for family events or daily activities.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for the Points of Interest API. Each endpoint is designed for specific operations, with examples and response information provided.

### 1. Create a New Point of Interest
- **Description**: Creates a new point of interest entry linked to the user's household, including details like location and visibility.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest
  ```
- **Request Body Example**: The request body must include all required fields based on the schema. All fields are required except visibility, which is optional.
  ```jsonc
  {
    "title":      "Central Park",       // Required string, minimum length of 1 character
    "place_id":   "place123456",        // Required string, minimum length of 1 character
    "address":    "123 Park Ave",       // Required string, minimum length of 1 character
    "latitude":   40.785091,            // Required float, represents geographic coordinate
    "longitude":  -73.968285,           // Required float, represents geographic coordinate
    "visibility": "PUBLIC"              // Optional, must be a valid visibility value (e.g., PUBLIC or PRIVATE)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Successfully created a new point of interest. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 403  | Forbidden     | User is not authorized to create a point of interest. |
  | 500  | Internal Server Error | An unexpected error occurred during processing. |

### 2. Search for Points of Interest
- **Description**: Searches for points of interest within the user's household based on optional filter criteria. If an ID is specified, it returns a single point if found; otherwise, it returns all matching points.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest/search
  ```
- **Request Body Example**: All fields are optional, allowing flexible filtering. Provide values to filter results accordingly.
  ```jsonc
  {
    "id":         123,                  // Optional, positive integer; specifies a single point ID to retrieve
    "title":      "Park",               // Optional, string with minimum length of 1 character
    "place_id":   "place123456",        // Optional, string with minimum length of 1 character
    "address":    "123 Park Ave",       // Optional, string with minimum length of 1 character
    "author_id":  456,                  // Optional, positive integer; filters by author ID
    "project_id": 789,                  // Optional, positive integer; filters by associated project ID
    "visibility": "PUBLIC",             // Optional, must be a valid visibility value (e.g., PUBLIC or PRIVATE)
    "active":     true                  // Optional, boolean; filters by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Returns a list of matching points of interest. |
  | 400  | Bad Request   | Invalid filter criteria provided. |
  | 403  | Forbidden     | User is not authorized to perform the search. |
  | 404  | Not Found     | Specified point ID not found. |
  | 500  | Internal Server Error | An unexpected error occurred during the search. |

### 3. Update an Existing Point of Interest
- **Description**: Updates specific fields of an existing point of interest. Only the author of the point can make changes, and updates are applied partially based on the provided data.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /points_of_interest/{id}
  ```
- **Request Body Example**: All fields are optional, allowing partial updates. Include only the fields that need to be changed.
  ```jsonc
  {
    "title":      "Updated Park Name",  // Optional, string with minimum length of 1 character
    "place_id":   "updated_place789",   // Optional, string with minimum length of 1 character
    "address":    "456 New Ave",        // Optional, string with minimum length of 1 character
    "author_id":  123,                  // Optional, positive integer; changes the author ID if permitted
    "project_id": 456,                  // Optional, positive integer; associates with a different project
    "visibility": "PRIVATE",            // Optional, must be a valid visibility value (e.g., PUBLIC or PRIVATE)
    "active":     false,                // Optional, boolean; toggles the active status
    "tags":       [1, 2, 3]             // Optional, list of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Successfully updated the point of interest. |
  | 400  | Bad Request   | Invalid input data, such as non-existent tag IDs. |
  | 403  | Forbidden     | User is not authorized to update this point. |
  | 404  | Not Found     | The specified point ID does not exist. |
  | 500  | Internal Server Error | An unexpected error occurred during the update. |

### 4. Delete a Point of Interest
- **Description**: Deletes a specific point of interest. Only the author can perform this action, and it removes the point permanently.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /points_of_interest/{id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the operation is based solely on the ID in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Successfully deleted the point of interest. |
  | 403  | Forbidden     | User is not authorized to delete this point. |
  | 404  | Not Found     | The specified point ID does not exist. |
  | 500  | Internal Server Error | An unexpected error occurred during deletion. |

## Error Handling
When using the Points of Interest endpoints, handle potential errors to ensure a smooth user experience. Common errors include:
- **404 Not Found**: This occurs when attempting to access, update, or delete a non-existent point of interest. Check that the ID is valid and belongs to the user's household before making the request.
- **403 Forbidden**: Happens if the user lacks permission, such as not being the author of the point. Verify user authentication and authorization status, ensuring the user is logged in and has the correct household selected.
- **400 Bad Request**: Arises from invalid input, like incorrect data types, missing required fields in create operations, or invalid tag IDs during updates. Validate input data against the schema before sending requests.
- **500 Internal Server Error**: Indicates an unexpected issue on the server side. Retry the request after a short delay or contact support if the error persists.

## Tips and Tricks
- Use the search endpoint with specific filters (e.g., by title or visibility) to retrieve targeted results efficiently, reducing unnecessary data transfer.
- When creating or updating points, ensure geographic coordinates (latitude and longitude) are accurate for better integration with mapping services.
- Leverage optional fields like visibility to control access within the household, promoting privacy and organization.
- For bulk operations, consider using the search endpoint first to identify IDs, then perform updates or deletes in sequence for better control.
- Always handle authentication errors gracefully by prompting users to log in or select a household before proceeding.