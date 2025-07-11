## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Point of Interest](#1-create-point-of-interest)
  - [2. Search Points of Interest](#2-search-points-of-interest)
  - [3. Update Point of Interest](#3-update-point-of-interest)
  - [4. Delete Point of Interest](#4-delete-point-of-interest)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
No recent changes to the `Points_of_interest` API in the last 3 commits.

## Overview
The `Points_of_interest` endpoint allows users to manage locations or landmarks associated with their household, such as favorite places or events. This feature helps in organizing and retrieving relevant data efficiently, enhancing user experience in applications involving location-based tracking.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Point of Interest
- **Description**: This endpoint is used to add a new point of interest to the user's household, including details like title, location, and visibility settings.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest
  ```
- **Request Body Example**:
  ```jsonc
  {
    "title":      "Central Park",         // Required: String with minimum length of 1
    "place_id":   "place123456",          // Required: String with minimum length of 1
    "address":    "123 Park Ave, City",   // Required: String with minimum length of 1
    "latitude":   40.785091,              // Required: Float representing geographic coordinate
    "longitude":  -73.968285,             // Required: Float representing geographic coordinate
    "visibility": "public"                // Optional: String enum value, e.g., "public" or "private"
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Point of interest successfully created |
  | 400  | Bad Request   | Invalid input data provided          |
  | 401  | Unauthorized  | Authentication failed                 |
  | 403  | Forbidden     | User not authorized to perform action |
  | 404  | Not Found     | Resource not found (if applicable)   |

### 2. Search Points of Interest
- **Description**: This endpoint enables searching for points of interest within the user's household based on various filters. If an ID is specified, it returns a single point; otherwise, it returns all matching points.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest/search
  ```
- **Request Body Example**:
  ```jsonc
  {
    "id":          123,                   // Optional: Positive integer for specific point ID
    "title":       "Park",                // Optional: String with minimum length of 1 for title filter
    "place_id":    "place123456",         // Optional: String with minimum length of 1 for place ID filter
    "address":     "123 Main St",         // Optional: String with minimum length of 1 for address filter
    "author_id":   456,                   // Optional: Positive integer for author ID filter
    "project_id":  789,                   // Optional: Positive integer for project ID filter
    "visibility":  "public",              // Optional: String enum value, e.g., "public" or "private"
    "active":      true                   // Optional: Boolean indicating active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | List of matching points of interest returned |
  | 400  | Bad Request   | Invalid input data provided          |
  | 401  | Unauthorized  | Authentication failed                 |
  | 403  | Forbidden     | User not authorized to perform action |
  | 404  | Not Found     | Specified point of interest not found |

### 3. Update Point of Interest
- **Description**: This endpoint allows updating an existing point of interest, such as changing its title, location, or associated tags. Only the author of the point can make changes.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /points_of_interest/{id}
  ```
- **Request Body Example**:
  ```jsonc
  {
    "title":       "Updated Park Name",   // Optional: String with minimum length of 1
    "place_id":    "updated_place789",    // Optional: String with minimum length of 1
    "address":     "456 New Ave",         // Optional: String with minimum length of 1
    "author_id":   456,                   // Optional: Positive integer
    "project_id":  789,                   // Optional: Positive integer
    "visibility":  "private",             // Optional: String enum value, e.g., "public" or "private"
    "active":      false,                 // Optional: Boolean
    "tags":        [1, 2, 3]              // Optional: List of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Point of interest successfully updated |
  | 400  | Bad Request   | Invalid input data or invalid tags   |
  | 401  | Unauthorized  | Authentication failed                 |
  | 403  | Forbidden     | User not authorized to perform action |
  | 404  | Not Found     | Point of interest not found          |

### 4. Delete Point of Interest
- **Description**: This endpoint is used to remove an existing point of interest. Only the author can delete it, and it may fail if the point is associated with other data.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /points_of_interest/{id}
  ```
- **Request Body**: No request body is needed for this endpoint, as the ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Point of interest successfully deleted |
  | 400  | Bad Request   | Deletion failed due to associations  |
  | 401  | Unauthorized  | Authentication failed                 |
  | 403  | Forbidden     | User not authorized to perform action |
  | 404  | Not Found     | Point of interest not found          |

## Error Handling
- **401 Unauthorized**: Occurs if the user is not logged in. Ensure authentication is properly set up and credentials are valid.
- **403 Forbidden**: Happens when the user lacks permission, such as trying to edit or delete a point not authored by them. Verify user ownership or roles before attempting actions.
- **404 Not Found**: Returned if the specified point of interest ID does not exist in the household. Double-check the ID and ensure it belongs to the correct household.
- **400 Bad Request**: Indicates invalid input, such as missing required fields in create/update requests or invalid tag IDs. Validate data against schema constraints before sending requests.
- **General Troubleshooting**: For persistent errors, check the request payload for completeness and correctness. If issues continue, review authentication status or contact support for further assistance.

## Tips and Tricks
- Use the search endpoint effectively by providing specific filters to narrow results, reducing unnecessary data transfer.
- When creating or updating points, ensure geographic coordinates are accurate to avoid location-based errors.
- For updates, only include fields that need changing to minimize data sent and potential validation issues.
- Regularly test endpoints with different authentication scenarios to handle permission-related errors proactively.