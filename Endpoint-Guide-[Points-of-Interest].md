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
This section summarizes the key changes to the Points of Interest API based on the last three commits that modified the relevant API and schema files. Changes are presented in reverse chronological order, focusing on user-facing impacts such as endpoint modifications, schema updates, or behavioral changes. Breaking changes that require frontend updates are explicitly marked.

- **August 03, 2025**
  - **Breaking Change:** The paths for updating and deleting points of interest endpoints have been changed to include a trailing slash (e.g., PUT /points_of_interest/{id}/). Clients must update their API calls to use the new paths to avoid 404 errors.
- **July 11, 2025**
  - Minor documentation updates to the search endpoint description; no changes to functionality or user experience.

## Overview
The Points of Interest endpoint allows users to manage location-based data associated with their household, such as event locations or favorite places. This feature supports creating, searching, updating, and deleting points of interest, facilitating better organization and sharing of geographical information within a household context.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Points of Interest API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Point of Interest
- **Description**: Creates a new point of interest for the user's selected household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest
  ```
- **Request Body Example**: The request body must include all required fields based on the schema. Below is an example in JSON with comments indicating required or optional attributes and constraints.
  ```jsonc
  {
    "title":     "Central Park",          // Required: String, minimum length 1
    "place_id":  "ChIJsomethingunique", // Required: String, minimum length 1
    "address":   "Central Park, New York, NY", // Required: String, minimum length 1
    "latitude":  40.785091,              // Required: Float
    "longitude": -73.968285,             // Required: Float
    "visibility": "PUBLIC"               // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), defaults to PUBLIC if omitted
  }
  ```
- **HTTP Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 201  | Created    | Successfully created a new point of interest |
  | 400  | Bad Request | Invalid input data, such as missing required fields |
  | 403  | Forbidden  | User is not authorized to perform the action |
  | 404  | Not Found  | Household not found or not selected |

### 2. Search Points of Interest
- **Description**: Searches for points of interest within the user's household based on provided criteria. If an ID is specified, it returns a single point; otherwise, it returns all matching points.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest/search
  ```
- **Request Body Example**: The request body allows optional fields for filtering. Below is an example in JSON with comments indicating required or optional attributes and constraints.
  ```jsonc
  {
    "id":         123,                   // Optional: Positive integer, filters by specific ID if provided
    "title":      "Park",                // Optional: String, minimum length 1, filters by title
    "place_id":   "ChIJsomething",       // Optional: String, minimum length 1, filters by Google Place ID
    "address":    "New York",            // Optional: String, minimum length 1, filters by address
    "author_id":  456,                   // Optional: Positive integer, filters by author ID
    "project_id": 789,                   // Optional: Positive integer, filters by associated project ID
    "visibility": "PUBLIC",              // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), filters by visibility
    "active":     true                   // Optional: Boolean, filters by active status
  }
  ```
  Note: No fields are required; an empty body returns all points of interest for the household.
- **HTTP Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK         | Successfully returned the list of points of interest |
  | 400  | Bad Request | Invalid search criteria provided |
  | 403  | Forbidden  | User is not authorized to perform the search |
  | 404  | Not Found  | No points of interest match the search criteria |

### 3. Edit Point of Interest
- **Description**: Updates an existing point of interest. Only the author of the point can make changes, and updates are applied to the provided fields.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /points_of_interest/{id}
  ```
- **Request Body Example**: The request body allows partial updates with optional fields. Below is an example in JSON with comments indicating required or optional attributes and constraints.
  ```jsonc
  {
    "title":      "Updated Park Name",   // Optional: String, minimum length 1, updates the title if provided
    "place_id":   "ChIJnewID",          // Optional: String, minimum length 1, updates the Google Place ID if provided
    "address":    "Updated Address",     // Optional: String, minimum length 1, updates the address if provided
    "author_id":  456,                   // Optional: Positive integer, updates the author ID if provided (rarely used)
    "project_id": 789,                   // Optional: Positive integer, updates the associated project ID if provided
    "visibility": "PRIVATE",             // Optional: Enum value (e.g., "PUBLIC", "PRIVATE"), updates visibility if provided
    "active":     false,                 // Optional: Boolean, updates the active status if provided
    "tags":       [1, 2, 3]              // Optional: List of positive integers, updates associated tag IDs if provided
  }
  ```
  Note: The ID is specified in the URL path, not the body.
- **HTTP Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK         | Successfully updated the point of interest |
  | 400  | Bad Request | Invalid update data, such as non-existent tags |
  | 403  | Forbidden  | User is not the author and not authorized to edit |
  | 404  | Not Found  | Point of interest not found |

### 4. Delete Point of Interest
- **Description**: Deletes an existing point of interest. Only the author can delete it, and it may fail if associated with other entities.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /points_of_interest/{id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the ID is provided in the URL path.
- **HTTP Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 204  | No Content | Successfully deleted the point of interest |
  | 400  | Bad Request | Point of interest cannot be deleted due to associations (e.g., with events) |
  | 403  | Forbidden  | User is not the author and not authorized to delete |
  | 404  | Not Found  | Point of interest not found |

## Error Handling
Common errors when using the Points of Interest endpoints include authentication issues, invalid input, and authorization failures. Here are some troubleshooting steps:
- **403 Forbidden**: Ensure the user is logged in and has a household selected. Check the security token and verify household association.
- **404 Not Found**: Confirm that the point of interest ID exists and belongs to the user's household. Use the search endpoint to verify IDs before updating or deleting.
- **400 Bad Request**: Validate input data against the schema, such as ensuring strings meet minimum length requirements or that tag IDs are valid. Review the response detail for specific error messages.
- **General Network Errors**: If requests fail due to connectivity, check API endpoint paths for correctness, especially after any path changes, and ensure the client handles redirects if necessary.

## Tips and Tricks
- Use the search endpoint efficiently by providing specific filters to reduce data transfer and improve performance.
- When creating or updating points of interest, include visibility settings to control access within the household.
- Leverage the optional fields in update requests to make partial changes without resending all data.
- Always handle potential errors gracefully in your application, such as catching 404 responses to inform users when a point of interest is not found.
- For bulk operations, consider using the search endpoint first to retrieve IDs, then perform updates or deletes in batches if supported by your client.