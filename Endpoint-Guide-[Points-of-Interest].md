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
This section summarizes key changes to the Points of Interest API based on the last three commits that modified relevant files. Changes are listed in reverse chronological order, focusing on aspects that affect API usage.

- **August 3, 2025**:
  - **Breaking Change:** Modified the endpoint paths for updating and deleting points of interest to include a trailing slash (e.g., changed from `/points_of_interest/{id}` to `/points_of_interest/{id}/`). Clients must update their requests to use the new paths to avoid errors.
  - Updated documentation for the search endpoint, including minor corrections to descriptions.
- **July 11, 2025**:
  - Corrected documentation in the search endpoint, improving clarity without affecting functionality.
- **July 11, 2025**:
  - Fixed a documentation typo in the search endpoint, with no changes to API behavior.

## Overview
The Points of Interest API enables users to manage locations or destinations associated with their households, such as event venues or favorite places. This feature supports creating, searching, updating, and deleting points of interest, facilitating efficient organization and retrieval of location data for applications like event planning or mapping.

For authentication details, see the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Points of Interest API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create a Point of Interest
- **Description:** Adds a new point of interest to the user's household, such as a location for events or other references.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP Method and Path:**
  ```http
  POST /points_of_interest
  ```
- **Request Body:** A JSON object is required to provide the details of the point of interest. The following example includes all possible attributes with comments indicating whether they are required or optional and any constraints.
  ```jsonc
  {
    "title":      "Example Place",       // Required: String, name of the point of interest
    "place_id":   "ChIJN...abc",         // Required: String, unique identifier for the location (e.g., from a mapping service)
    "address":    "123 Main St",         // Required: String, formatted address of the location
    "latitude":   37.7749,               // Required: Float, latitude coordinate
    "longitude":  -122.4194,             // Required: Float, longitude coordinate
    "visibility": "PUBLIC"               // Optional: String enum (e.g., "PUBLIC", "PRIVATE"), controls who can view the point
  }
  ```
- **HTTP Responses:**
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Point of interest successfully created. |
  | 400  | Bad Request   | Invalid input provided in the request body. |
  | 401  | Unauthorized  | User is not authenticated. |
  | 403  | Forbidden     | User does not have a household selected or lacks permission. |

### 2. Search for Points of Interest
- **Description:** Searches for points of interest within the user's household based on provided criteria. If an ID is specified, it returns a single point; otherwise, it returns all matching points.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP Method and Path:**
  ```http
  POST /search
  ```
- **Request Body:** A JSON object is required to specify search filters. All attributes are optional, allowing flexible querying. The example includes all possible attributes with comments.
  ```jsonc
  {
    "id":          123,                  // Optional: Integer, specific ID of a point to retrieve (positive integer)
    "title":       "Example Place",      // Optional: String, filters by point name
    "place_id":    "ChIJN...abc",        // Optional: String, filters by location identifier
    "address":     "123 Main St",        // Optional: String, filters by address
    "author_id":   456,                  // Optional: Integer, filters by the ID of the creator (positive integer)
    "project_id":  789,                  // Optional: Integer, filters by associated project ID (positive integer)
    "visibility":  "PUBLIC",             // Optional: String enum (e.g., "PUBLIC", "PRIVATE"), filters by visibility setting
    "active":      true                  // Optional: Boolean, filters by active status (true or false)
  }
  ```
- **HTTP Responses:**
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching points of interest returned. |
  | 400  | Bad Request   | Invalid search criteria provided. |
  | 401  | Unauthorized  | User is not authenticated. |
  | 403  | Forbidden     | User does not have a household selected or lacks permission. |
  | 404  | Not Found     | No points of interest match the search criteria, especially if an ID is specified. |

### 3. Update a Point of Interest
- **Description:** Modifies an existing point of interest in the user's household. Only the author of the point can make changes.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP Method and Path:**
  ```http
  PUT /points_of_interest/{id}
  ```
- **Request Body:** A JSON object is required to specify the fields to update. All attributes are optional, allowing partial updates. The example includes all possible attributes with comments.
  ```jsonc
  {
    "title":       "Updated Place",      // Optional: String, new name of the point
    "place_id":    "ChIJN...def",        // Optional: String, new location identifier
    "address":     "456 New St",         // Optional: String, new formatted address
    "author_id":   789,                  // Optional: Integer, new author ID (positive integer, rarely used)
    "project_id":  101,                  // Optional: Integer, new associated project ID (positive integer)
    "visibility":  "PRIVATE",            // Optional: String enum (e.g., "PUBLIC", "PRIVATE"), new visibility setting
    "active":      false,                // Optional: Boolean, new active status
    "tags":        [1, 2, 3]             // Optional: Array of integers, list of tag IDs to associate with the point
  }
  ```
- **HTTP Responses:**
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Point of interest successfully updated. |
  | 400  | Bad Request   | Invalid update data or invalid tag IDs provided. |
  | 401  | Unauthorized  | User is not authenticated. |
  | 403  | Forbidden     | User is not the author or lacks permission. |
  | 404  | Not Found     | The specified point of interest does not exist. |

### 4. Delete a Point of Interest
- **Description:** Removes an existing point of interest from the user's household. Only the author can delete it.
- **Authentication:** Requires the user to be logged in and have a household selected.
- **HTTP Method and Path:**
  ```http
  DELETE /points_of_interest/{id}
  ```
- **Request Body:** No request body is needed for this endpoint, as the ID in the path is sufficient to identify the resource.
- **HTTP Responses:**
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Point of interest successfully deleted. |
  | 400  | Bad Request   | The point cannot be deleted due to associations (e.g., linked to events). |
  | 401  | Unauthorized  | User is not authenticated. |
  | 403  | Forbidden     | User is not the author or lacks permission. |
  | 404  | Not Found     | The specified point of interest does not exist. |

## Error Handling
When using the Points of Interest API, common errors may occur due to authentication issues, invalid input, or resource conflicts. Here are some typical errors and troubleshooting steps:
- **401 Unauthorized:** This indicates the user is not logged in. Ensure authentication is handled correctly by following the Security Guide, and verify that login credentials are valid.
- **403 Forbidden:** This means the user lacks permission, often because they are not the author or no household is selected. Confirm the user has an active household and ownership of the resource before making requests.
- **404 Not Found:** The requested point of interest does not exist. Check the ID or search criteria for accuracy, and use the search endpoint to verify available resources.
- **400 Bad Request:** Invalid data was provided, such as missing required fields or incorrect formats. Review the request body against the schema examples and ensure all constraints (e.g., positive integers) are met.
- For any error, inspect the response detail for specific messages, which can guide corrections. If persistent issues arise, ensure the API endpoint paths are current, especially after recent changes.

## Tips and Tricks
To make the most of the Points of Interest API, consider the following best practices:
- Use the search endpoint with specific filters to efficiently retrieve data, reducing unnecessary full-list queries.
- When creating or updating points, provide complete location details (e.g., latitude and longitude) for better integration with mapping services.
- Handle optional fields carefully; omit them if not needed to keep requests concise.
- Always verify authentication status before making requests to avoid common 401 or 403 errors.
- For bulk operations, leverage the search functionality to first identify resources, then update or delete as needed for optimized workflows.