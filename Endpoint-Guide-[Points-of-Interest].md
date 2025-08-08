## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Point of Interest](#1-create-point-of-interest)
  - [2. Search Points of Interest](#2-search-points-of-interest)
  - [3. Edit Point of Interest](#3-edit-point-of-interest)
  - [4. Delete Point of Interest](#4-delete-point-of-interest)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes the key changes to the Points of Interest API based on the last three commits that modified the relevant API and schema files. Changes are listed in reverse chronological order, focusing on impacts to endpoint usage, schemas, or behaviors. Breaking changes that require updates to client applications are marked explicitly.

- **August 03, 2025**:
  - **Breaking Change:** Updated paths for the edit and delete endpoints to include a trailing slash (e.g., from `/id` to `/id/`), requiring clients to adjust their requests to avoid errors.
  - Minor updates to endpoint docstrings for clarity, with no changes to functionality or schemas.

- **July 11, 2025**:
  - Minor updates to docstrings in the search endpoint for improved readability, with no impact on API behavior, schemas, or required updates.

- **July 11, 2025**:
  - Minor updates to docstrings in the search endpoint, providing better descriptions without altering functionality, schemas, or usage.

## Overview
The Points of Interest endpoint allows users to manage locations such as event destinations or map points, integrated with mapping services. This feature supports creating, searching, updating, and deleting points within a household context, enabling better organization and sharing of location-based data. Benefits include streamlined management of places for events or projects, with household-specific access control.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with points of interest. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Point of Interest
- **Description**: Creates a new point of interest associated with the user's household, such as a location for events or projects.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest
  ```
- **Request Body Example**: A JSON object with the required and optional attributes based on the schema. All fields must be provided for required attributes.
  ```jsonc
  {
    "title":     "Central Park",          // Required: String, minimum length 1
    "place_id":  "ChIJsomething",        // Required: String, represents a unique map place identifier
    "address":   "123 Park Ave, City",    // Required: String
    "latitude":  40.785091,               // Required: Float, geographic coordinate
    "longitude": -73.968285,              // Required: Float, geographic coordinate
    "visibility": "PUBLIC"                // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), defaults to PUBLIC if omitted
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Point of interest was successfully created. |
  | 400  | Bad Request   | Invalid input data, such as missing required fields or invalid values. |
  | 401  | Unauthorized  | Authentication failed or user is not logged in. |
  | 403  | Forbidden     | User is not authorized, e.g., no household selected. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 2. Search Points of Interest
- **Description**: Searches for points of interest within the user's household based on provided filters, returning a list of matching points or a single point if an ID is specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest/search
  ```
- **Request Body Example**: A JSON object with optional filter attributes. Only provided fields are used for filtering.
  ```jsonc
  {
    "id":         123,                    // Optional: Positive integer, filters by specific point ID
    "title":      "Park",                 // Optional: String, minimum length 1, filters by title
    "place_id":   "ChIJsomething",        // Optional: String, filters by map place identifier
    "address":    "123 Park Ave",         // Optional: String, filters by address
    "author_id":  456,                    // Optional: Positive integer, filters by creator ID
    "project_id": 789,                    // Optional: Positive integer, filters by associated project ID
    "visibility": "PUBLIC",               // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), filters by visibility
    "active":     true                    // Optional: Boolean, filters by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Successfully returned a list of matching points of interest. |
  | 400  | Bad Request   | Invalid filter data provided. |
  | 401  | Unauthorized  | Authentication failed or user is not logged in. |
  | 403  | Forbidden     | User is not authorized, e.g., no household selected. |
  | 404  | Not Found     | No points found matching the criteria, especially if filtering by ID. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 3. Edit Point of Interest
- **Description**: Updates an existing point of interest, allowing changes to attributes like title or visibility, with authorization checks to ensure only the creator can modify it.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /points_of_interest/{id}
  ```
- **Request Body Example**: A JSON object with optional attributes to update. Only the provided fields are changed.
  ```jsonc
  {
    "title":      "Updated Park Name",    // Optional: String, minimum length 1, updates the title
    "place_id":   "ChIJnewid",            // Optional: String, updates the map place identifier
    "address":    "456 New Ave",          // Optional: String, updates the address
    "author_id":  456,                    // Optional: Positive integer, updates the creator ID (if authorized)
    "project_id": 789,                    // Optional: Positive integer, updates the associated project ID
    "visibility": "PRIVATE",              // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), updates visibility
    "active":     false,                  // Optional: Boolean, updates active status
    "tags":       [1, 2, 3]               // Optional: List of positive integers, updates associated tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Point of interest was successfully updated. |
  | 400  | Bad Request   | Invalid update data, such as non-existent tags or invalid values. |
  | 401  | Unauthorized  | Authentication failed or user is not logged in. |
  | 403  | Forbidden     | User is not authorized to edit the point, e.g., not the creator. |
  | 404  | Not Found     | The specified point of interest does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 4. Delete Point of Interest
- **Description**: Deletes a specific point of interest, with authorization restricted to the creator, and checks for any associations that might prevent deletion.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /points_of_interest/{id}
  ```
- **Request Body**: No request body is needed for this endpoint, as the ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Point of interest was successfully deleted. |
  | 400  | Bad Request   | Deletion failed due to associations, e.g., linked to events. |
  | 401  | Unauthorized  | Authentication failed or user is not logged in. |
  | 403  | Forbidden     | User is not authorized to delete the point, e.g., not the creator. |
  | 404  | Not Found     | The specified point of interest does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

## Error Handling
When using the Points of Interest endpoints, common errors may occur due to authentication issues, invalid data, or authorization restrictions. Here are some typical errors and troubleshooting steps:
- **401 Unauthorized**: This indicates a login issue. Ensure the user is authenticated and has a valid session. Check for cookie or token problems and refer to the Security Guide for authentication setup.
- **403 Forbidden**: Occurs when the user lacks permission, such as not being the creator of a point or not having a household selected. Verify the user's role and household context before making requests.
- **404 Not Found**: Happens if the specified point ID does not exist or no results match search criteria. Confirm the ID is correct and that the point belongs to the user's household.
- **400 Bad Request**: Indicates invalid input, like missing required fields or incorrect data types. Review the request body against the schema and ensure all constraints are met, such as string lengths or numeric values.
- For any **500 Internal Server Error**, retry the request after a short delay, as it may be a temporary server issue. If persistent, contact support with details of the request.

## Tips and Tricks
- Use the search endpoint with specific filters to efficiently retrieve points without fetching all data, reducing unnecessary network load.
- When creating or updating points, provide complete and accurate location data to avoid validation errors and ensure integration with mapping services works seamlessly.
- Handle optional fields carefully; omit them if not needed to keep requests concise, but always include required fields to prevent 400 errors.
- For updates, only send changed attributes in the request body to minimize data transfer and potential conflicts.
- Test endpoints with different user roles and household contexts to understand authorization behaviors and avoid runtime errors in production.