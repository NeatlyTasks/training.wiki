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
The following summarizes changes to the Points of Interest API based on the last 4 relevant commits (as fewer than 5 commits affected the API or schema files). Changes are presented in reverse chronological order by date, focusing on impacts to API usage. No breaking changes were identified in these commits.

- **July 11, 2025**:
  - Minor documentation update in the schema for the create point of interest model.
  - Minor documentation correction in the search endpoint.
  - Another minor documentation fix in the search endpoint.
- **July 3, 2025**:
  - Added the Points of Interest API with endpoints for creating, searching, updating, and deleting points of interest.

## Overview
The Points of Interest endpoint enables users to manage and interact with location-based data associated with their household, such as favorite places or events. This feature helps in organizing, searching, and maintaining relevant geographical points, improving user experience in location tracking and personalization.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for the Points of Interest API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and expected HTTP responses.

### 1. Create Point of Interest
- **Description**: Creates a new point of interest for the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest
  ```
- **Request Body Example**:
  ```jsonc
  {
    "title":      "Central Park",         // Required: String with at least 1 character
    "place_id":   "place.789012",         // Required: String with at least 1 character
    "address":    "123 Park Ave",         // Required: String with at least 1 character
    "latitude":   40.785091,              // Required: Float value representing geographical latitude
    "longitude":  -73.968285,             // Required: Float value representing geographical longitude
    "visibility": "public"                // Optional: Enum value, e.g., "public" or "private", defaults to none if omitted
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Point of interest successfully created |
  | 400  | Bad Request       | Invalid input data provided |
  | 403  | Forbidden         | Not authorized to perform the action |

### 2. Search Points of Interest
- **Description**: Searches for points of interest within the user's household based on provided filters. If an ID is specified, it returns a single point; otherwise, it returns all matching points.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest/search
  ```
- **Request Body Example**:
  ```jsonc
  {
    "id":          123,                   // Optional: Positive integer for specific point ID
    "title":       "Park",                // Optional: String with at least 1 character for title filter
    "place_id":    "place.789012",        // Optional: String with at least 1 character for place ID filter
    "address":     "Park Ave",            // Optional: String with at least 1 character for address filter
    "author_id":   456,                   // Optional: Positive integer for author ID filter
    "project_id":  789,                   // Optional: Positive integer for project ID filter
    "visibility":  "public",              // Optional: Enum value, e.g., "public" or "private", for visibility filter
    "active":      true                   // Optional: Boolean value for active status filter
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of matching points of interest returned |
  | 400  | Bad Request       | Invalid search criteria provided |
  | 403  | Forbidden         | Not authorized to perform the action |
  | 404  | Not Found         | Specified point ID not found |

### 3. Update Point of Interest
- **Description**: Updates an existing point of interest. Only the author can make changes, and only provided fields are updated.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /points_of_interest/{id}
  ```
- **Request Body Example**:
  ```jsonc
  {
    "title":       "Updated Park Name",   // Optional: String with at least 1 character to update title
    "place_id":    "place.updated123",    // Optional: String with at least 1 character to update place ID
    "address":     "Updated Address",     // Optional: String with at least 1 character to update address
    "author_id":   456,                   // Optional: Positive integer to update author ID
    "project_id":  789,                   // Optional: Positive integer to update project ID
    "visibility":  "private",             // Optional: Enum value, e.g., "public" or "private", to update visibility
    "active":      false,                 // Optional: Boolean value to update active status
    "tags":        [1, 2, 3]              // Optional: List of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Point of interest successfully updated |
  | 400  | Bad Request       | Invalid update data, such as non-existent tag IDs |
  | 403  | Forbidden         | Not authorized to edit the point of interest |
  | 404  | Not Found         | Point of interest with specified ID not found |

### 4. Delete Point of Interest
- **Description**: Deletes an existing point of interest. Only the author can delete it.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /points_of_interest/{id}
  ```
- **Request Body**: No request body is needed, as the endpoint uses the ID in the path for identification.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Point of interest successfully deleted |
  | 403  | Forbidden         | Not authorized to delete the point of interest |
  | 404  | Not Found         | Point of interest with specified ID not found |

## Error Handling
Common errors when using the Points of Interest endpoints can often be resolved with the following troubleshooting steps:
- **404 Not Found**: This occurs when the specified point of interest ID does not exist. Verify the ID is correct and belongs to the user's household.
- **403 Forbidden**: This happens if the user is not the author of the point. Ensure the user is logged in as the creator or check household permissions.
- **400 Bad Request**: This is triggered by invalid input, such as missing required fields in create requests or invalid tag IDs in updates. Validate all data against the schema before sending the request.
- **Authentication Errors**: If access is denied due to login issues, confirm the user is authenticated and has a household selected, as per the security guide.

## Tips and Tricks
- Use the search endpoint with specific filters (e.g., by title or ID) to retrieve targeted results efficiently, reducing unnecessary data transfer.
- When creating or updating points, provide complete and accurate geographical data (latitude and longitude) for better integration with mapping services.
- Leverage optional fields in update requests to only modify changed attributes, which can help in maintaining data integrity and minimizing errors.
- Regularly search for points to ensure they are active and visible as needed, especially in shared household scenarios.