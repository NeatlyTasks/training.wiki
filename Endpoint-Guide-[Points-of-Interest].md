## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Point of Interest](#1-create-a-point-of-interest)
  - [2. Search for Points of Interest](#2-search-for-points-of-interest)
  - [3. Update a Point of Interest](#3-update-a-point-of-interest)
  - [4. Delete a Point of Interest](#4-delete-a-point-of-interest)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes the key changes to the `Points_of_interest` API and related schemas from the last three commits that affected these components. Changes are presented in reverse chronological order, focusing on how they impact API usage. If a change requires updates to client-side code, it is marked as a breaking change.

- **September 09, 2025**:
  - Added field validators in the search and update schemas to handle empty string inputs more robustly, ensuring better data consistency when submitting requests.
- **August 24, 2025**:
  - Updated comments in the model definitions for relationships; this is a documentation change with no impact on API behavior or usage.
- **August 03, 2025**:
  - **Breaking Change:** Modified endpoint paths for updating and deleting points of interest to include a trailing slash (e.g., PUT /{id}/), which may require updates to request URLs in client applications to avoid 404 errors.
  - Minor update to model definitions; no functional changes affecting API usage.

## Overview
The `Points_of_interest` endpoint allows users to manage locations or destinations, such as event venues or map points, within their household. This feature supports creating, searching, updating, and deleting these points, making it easier to organize and reference locations in applications like event planning. Benefits include streamlined data management for household-specific contexts and integration with other features for enhanced usability.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the `Points_of_interest` API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create a Point of Interest
- **Description**: Creates a new point of interest associated with the user's household, such as a location for events.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest
  ```
- **Request Body Example**: A JSON object based on the create schema. All required fields must be provided, with optional fields included for completeness.
  ```jsonc
  {
    "title":      "Central Park",       // Required: String, name of the point of interest
    "place_id":   "ChIJN1...",         // Required: String, unique identifier for the location (e.g., from mapping services)
    "address":    "59th St & 5th Ave",  // Required: String, formatted address of the location
    "latitude":   40.785091,            // Required: Float, latitude coordinate
    "longitude":  -73.968285,           // Required: Float, longitude coordinate
    "visibility": "public"              // Optional: Enum (e.g., "public", "private"), defaults to public if not provided
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Point of interest was successfully created. |
  | 400  | Bad Request   | Invalid input data, such as missing required fields. |
  | 403  | Forbidden     | User is not authorized to perform this action. |
  | 404  | Not Found     | Household not found or other resource issues. |

### 2. Search for Points of Interest
- **Description**: Searches for points of interest within the user's household based on provided filters. If an ID is specified, it returns a single point; otherwise, it returns all matching points.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest/search
  ```
- **Request Body Example**: A JSON object based on the search schema. All fields are optional, allowing flexible filtering.
  ```jsonc
  {
    "id":         123,                  // Optional: Positive integer, ID of a specific point of interest
    "title":      "Park",               // Optional: String, partial or exact match for the title
    "place_id":   "ChIJN1...",          // Optional: String, filter by place ID
    "address":    "59th St",            // Optional: String, filter by address
    "author_id":  456,                  // Optional: Positive integer, filter by creator ID
    "project_id": 789,                  // Optional: Positive integer, filter by associated project ID
    "visibility": "public",             // Optional: Enum (e.g., "public", "private"), filter by visibility
    "active":     true                  // Optional: Boolean, filter by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Search completed successfully, returning a list of points. |
  | 400  | Bad Request   | Invalid filter criteria provided. |
  | 403  | Forbidden     | User is not authorized to access the household data. |
  | 404  | Not Found     | No points found matching the criteria, especially if filtering by ID. |

### 3. Update a Point of Interest
- **Description**: Updates an existing point of interest, but only if the user is the original creator. Allows partial updates to fields.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /points_of_interest/{id}
  ```
- **Request Body Example**: A JSON object based on the update schema. All fields are optional, but only provided fields are updated.
  ```jsonc
  {
    "title":      "Updated Park Name",  // Optional: String, new title for the point of interest
    "place_id":   "ChIJN1...",          // Optional: String, new place ID
    "address":    "Updated Address",    // Optional: String, new address
    "author_id":  456,                  // Optional: Positive integer, new author ID (rarely used)
    "project_id": 789,                  // Optional: Positive integer, new associated project ID
    "visibility": "private",            // Optional: Enum (e.g., "public", "private"), new visibility setting
    "active":     false,                // Optional: Boolean, set active status
    "tags":       [1, 2, 3]             // Optional: List of positive integers, IDs of tags to associate
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Point of interest was successfully updated. |
  | 400  | Bad Request   | Invalid data, such as non-existent tag IDs. |
  | 403  | Forbidden     | User is not the author and cannot update. |
  | 404  | Not Found     | Point of interest with the specified ID does not exist. |

### 4. Delete a Point of Interest
- **Description**: Deletes an existing point of interest, but only if the user is the original creator. This action is permanent.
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
  | 400  | Bad Request   | Deletion failed due to associations (e.g., linked to events). |
  | 403  | Forbidden     | User is not the author and cannot delete. |
  | 404  | Not Found     | Point of interest with the specified ID does not exist. |

## Error Handling
When using the `Points_of_interest` endpoints, common errors may occur due to authentication issues, invalid data, or resource conflicts. Here are some typical errors and troubleshooting steps:
- **403 Forbidden**: This indicates the user is not authorized, often because they are not the creator of the point. Ensure the user is logged in with the correct household selected and has ownership rights.
- **404 Not Found**: The specified point of interest ID does not exist or is not accessible within the household. Verify the ID is correct and that the point belongs to the user's household.
- **400 Bad Request**: Invalid input was provided, such as missing required fields in create requests or invalid tag IDs in updates. Check the request body for completeness and ensure all data meets schema constraints, like non-empty strings for required fields.
- **General Authentication Errors**: If authentication fails, refer to the [Security Guide](Endpoint-Guide-[Security]) for details on login and household selection. Always handle token expiration or invalid credentials by re-authenticating.

## Tips and Tricks
- Use the search endpoint with optional filters to efficiently retrieve specific points without fetching all data, reducing unnecessary network traffic.
- When creating or updating points, provide complete location data (e.g., latitude and longitude) for better integration with mapping services.
- Handle partial updates carefully with the update endpoint; only include fields that need changing to avoid overwriting unintended data.
- Always check response status codes and error details to gracefully handle failures, such as informing users about authorization issues.
- For bulk operations, consider using the search endpoint first to identify IDs, then perform updates or deletes in batches if supported by your application logic.