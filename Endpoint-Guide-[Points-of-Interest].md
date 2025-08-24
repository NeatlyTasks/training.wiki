## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a New Point of Interest](#1-create-a-new-point-of-interest)
  - [2. Search for Points of Interest](#2-search-for-points-of-interest)
  - [3. Edit a Point of Interest](#3-edit-a-point-of-interest)
  - [4. Delete a Point of Interest](#4-delete-a-point-of-interest)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes the most recent changes to the `Points_of_interest` API based on the last three commits that modified relevant files. Changes are presented in reverse chronological order, focusing on user-facing impacts such as endpoint modifications, schema updates, or behaviors that affect API usage.

- **August 3, 2025**: 
  - **Breaking Change:** Updated the paths for the update and delete endpoints to include a trailing slash (e.g., `/points_of_interest/{id}/`). Clients must update their API calls to use the new paths to avoid 404 errors.
- **July 11, 2025**: 
  - Minor documentation updates to the search endpoint description; no changes to functionality, schemas, or endpoints.
- **July 11, 2025**: 
  - Minor documentation updates to the search endpoint description; no changes to functionality, schemas, or endpoints.

## Overview
The `Points_of_interest` endpoint allows users to manage locations or destinations, such as event sites or map points, associated with their household. This feature supports creating, searching, updating, and deleting points of interest, enabling efficient organization and retrieval of location-based data. It is particularly useful for applications involving events, tasks, or projects that require geographical context.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with points of interest. Each endpoint is listed with a description, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create a New Point of Interest
- **Description**: Creates a new point of interest entry for the user's household. This endpoint is used to add locations with details like name, address, and coordinates.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest
  ```
- **Request Body Example**: The request body must include required fields. Use the following JSON structure:
  ```jsonc
  {
    "title":      "Central Park",         // Required: String, name of the point of interest
    "place_id":   "ChIJsomething123",   // Required: String, Google Maps Place ID
    "address":    "123 Park Ave, City",  // Required: String, formatted address
    "latitude":   40.785091,             // Required: Float, latitude coordinate
    "longitude":  -73.968285,            // Required: Float, longitude coordinate
    "visibility": "PUBLIC"               // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), defaults if not provided
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Point of interest created successfully |
  | 400  | Bad Request   | Invalid input data provided |
  | 401  | Unauthorized  | Authentication failed |
  | 403  | Forbidden     | User not authorized to perform the action |
  | 404  | Not Found     | Resource not found |

### 2. Search for Points of Interest
- **Description**: Searches for points of interest within the user's household based on provided criteria. If an ID is specified, it returns a single point; otherwise, it returns all matching points.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest/search
  ```
- **Request Body Example**: The request body contains optional search filters. Use the following JSON structure:
  ```jsonc
  {
    "id":         123,                   // Optional: Integer, specific ID to retrieve a single point
    "title":      "Park",                // Optional: String, filter by title
    "place_id":   "ChIJsomething123",    // Optional: String, filter by Google Maps Place ID
    "address":    "Park Ave",            // Optional: String, filter by address
    "author_id":  456,                   // Optional: Integer, filter by author ID
    "project_id": 789,                   // Optional: Integer, filter by associated project ID
    "visibility": "PUBLIC",              // Optional: Enum value, filter by visibility
    "active":     true                   // Optional: Boolean, filter by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Search completed successfully, returning matching points |
  | 400  | Bad Request   | Invalid search criteria provided |
  | 401  | Unauthorized  | Authentication failed |
  | 403  | Forbidden     | User not authorized to perform the action |
  | 404  | Not Found     | No points found for the specified ID or criteria |

### 3. Edit a Point of Interest
- **Description**: Updates an existing point of interest. Only the author can make changes, and the endpoint supports partial updates to specific fields.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /points_of_interest/{id}
  ```
- **Request Body Example**: The request body contains optional fields to update. Use the following JSON structure:
  ```jsonc
  {
    "title":      "Updated Park Name",   // Optional: String, new title for the point
    "place_id":   "ChIJnewID456",       // Optional: String, new Google Maps Place ID
    "address":    "456 New Ave, City",   // Optional: String, new formatted address
    "author_id":  789,                   // Optional: Integer, new author ID (if permitted)
    "project_id": 101,                   // Optional: Integer, new associated project ID
    "visibility": "PRIVATE",             // Optional: Enum value, new visibility setting
    "active":     false,                 // Optional: Boolean, new active status
    "tags":       [1, 2, 3]              // Optional: Array of integers, list of tag IDs to associate
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Point of interest updated successfully |
  | 400  | Bad Request   | Invalid update data provided (e.g., invalid tags) |
  | 401  | Unauthorized  | Authentication failed |
  | 403  | Forbidden     | User not authorized to edit the point |
  | 404  | Not Found     | Point of interest not found |

### 4. Delete a Point of Interest
- **Description**: Deletes an existing point of interest. Only the author can perform this action, and it may fail if the point is associated with other entities.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /points_of_interest/{id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as it operates on the ID in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Point of interest deleted successfully |
  | 400  | Bad Request   | Deletion failed due to associations (e.g., linked to events) |
  | 401  | Unauthorized  | Authentication failed |
  | 403  | Forbidden     | User not authorized to delete the point |
  | 404  | Not Found     | Point of interest not found |

## Error Handling
When using the `Points_of_interest` endpoints, common errors may occur due to authentication issues, invalid data, or authorization restrictions. Here are some troubleshooting steps:
- **401 Unauthorized**: Ensure the user is logged in and a valid household is selected. Check the [Security Guide](Endpoint-Guide-[Security]) for authentication requirements.
- **403 Forbidden**: Verify that the user is the author of the point of interest for edit or delete operations. Only the creator can modify or remove points.
- **404 Not Found**: Confirm that the point of interest ID exists and belongs to the user's household. For search operations, refine criteria to match existing data.
- **400 Bad Request**: Review the request body for missing required fields, invalid data types, or constraints (e.g., invalid tag IDs). Ensure all inputs conform to the schema examples.
- If persistent errors occur, test with minimal requests to isolate issues, such as creating a point with only required fields.

## Tips and Tricks
- Use the search endpoint efficiently by specifying filters to reduce data returned, improving performance for large datasets.
- When creating or updating points, provide complete location data (e.g., Google Maps Place ID) to ensure accuracy and avoid validation errors.
- Leverage the optional visibility field to control access within households, enhancing privacy for sensitive locations.
- Always handle potential errors in your application code, such as checking for 404 responses before attempting updates or deletes.
- For bulk operations, consider using the search endpoint first to retrieve IDs, then perform targeted edits or deletes for better control.