## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Point of Interest](#1-create-point-of-interest)
  - [2. Search Points of Interest](#2-search-points-of-interest)
  - [3. Edit Point of Interest](#3-edit-point-of-interest)
  - [4. Delete Point of Interest](#4-delete-point-of-interest)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Points of Interest endpoint allows users to manage locations or points relevant to their household, such as favorite places or landmarks. This feature helps in organizing and accessing location-based data efficiently within a shared household context. For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with points of interest. Each endpoint requires proper authentication to ensure data privacy and security.

### 1. Create Point of Interest
- **Description**: This endpoint is used to create a new point of interest associated with the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest
  ```
- **Request Body Example**: A JSON object is required. Below is an example with all possible attributes, including comments on requirements and constraints.
  ```jsonc
  {
    "title":      "Example Title",      // Required: String with at least 1 character
    "place_id":   "place123",           // Required: String with at least 1 character
    "address":    "123 Main St",        // Required: String with at least 1 character
    "latitude":   37.7749,              // Required: Float value representing geographic coordinate
    "longitude":  -122.4194,            // Required: Float value representing geographic coordinate
    "visibility": "public"              // Optional: String enum value, e.g., "public" or "private"
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | The point of interest was created successfully. |
  | 400  | Bad Request   | Invalid input data provided in the request body. |
  | 401  | Unauthorized  | Authentication failed; user must be logged in. |
  | 403  | Forbidden     | User does not have a household selected or lacks permission. |

### 2. Search Points of Interest
- **Description**: This endpoint allows searching for points of interest within the user's household, with optional filtering criteria. If an ID is provided, it returns a specific point; otherwise, it returns all matching points.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /points_of_interest/search/
  ```
- **Request Body Example**: A JSON object is required for search criteria. All fields are optional, allowing flexible filtering.
  ```jsonc
  {
    "id":          123,                 // Optional: Positive integer for specific point ID
    "title":       "Example Title",     // Optional: String with at least 1 character for title filter
    "place_id":    "place123",          // Optional: String with at least 1 character for place ID filter
    "address":     "123 Main St",       // Optional: String with at least 1 character for address filter
    "author_id":   456,                 // Optional: Positive integer for author ID filter
    "project_id":  789,                 // Optional: Positive integer for project ID filter
    "visibility":  "public",            // Optional: String enum value, e.g., "public" or "private" for visibility filter
    "active":      true                 // Optional: Boolean value for active status filter
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Returns the list of matching points of interest. |
  | 400  | Bad Request   | Invalid search criteria provided. |
  | 401  | Unauthorized  | Authentication failed; user must be logged in. |
  | 403  | Forbidden     | User does not have a household selected or lacks permission. |
  | 404  | Not Found     | Specific point of interest not found when an ID is provided. |

### 3. Edit Point of Interest
- **Description**: This endpoint updates an existing point of interest. Only the user who created it can make changes, and only the provided fields are updated.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /points_of_interest/{id}
  ```
- **Request Body Example**: A JSON object is required. All fields are optional, as this is for partial updates.
  ```jsonc
  {
    "title":       "Updated Title",     // Optional: String with at least 1 character
    "place_id":    "updated_place123",  // Optional: String with at least 1 character
    "address":     "Updated Address",   // Optional: String with at least 1 character
    "author_id":   456,                 // Optional: Positive integer (should match the current author for updates)
    "project_id":  789,                 // Optional: Positive integer
    "visibility":  "private",           // Optional: String enum value, e.g., "public" or "private"
    "active":      false,               // Optional: Boolean value
    "tags":        [1, 2, 3]            // Optional: List of positive integers representing tag IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The point of interest was updated successfully. |
  | 400  | Bad Request   | Invalid input data, e.g., invalid tag IDs. |
  | 401  | Unauthorized  | Authentication failed; user must be logged in. |
  | 403  | Forbidden     | Not authorized to edit this point of interest. |
  | 404  | Not Found     | Point of interest not found. |

### 4. Delete Point of Interest
- **Description**: This endpoint deletes an existing point of interest. Only the user who created it can perform the deletion.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /points_of_interest/{id}
  ```
- **Request Body**: No JSON body is needed, as the endpoint uses the ID in the path for identification.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | The point of interest was deleted successfully. |
  | 400  | Bad Request   | Cannot delete due to associations, e.g., with events. |
  | 401  | Unauthorized  | Authentication failed; user must be logged in. |
  | 403  | Forbidden     | Not authorized to delete this point of interest. |
  | 404  | Not Found     | Point of interest not found. |

## Error Handling
- **401 Unauthorized**: This occurs if the user is not logged in. Ensure your session is active and credentials are valid. Check the [Security Guide](Endpoint-Guide-[Security]) for authentication troubleshooting.
- **403 Forbidden**: This indicates a permission issue, such as no household selected or insufficient rights. Verify that a household is selected in your user session and that you are the author for actions like edit or delete.
- **404 Not Found**: This happens when the specified ID or resource does not exist. Double-check the ID and ensure it belongs to your household.
- **400 Bad Request**: This is typically due to invalid input data. Review the request body against the schema requirements and constraints, such as string lengths or valid enum values.

## Tips and Tricks
- Use the search endpoint with specific filters to retrieve targeted results, reducing unnecessary data transfer.
- When updating a point of interest, only include the fields that need to be changed in the request body to minimize errors and improve performance.
- Ensure tag IDs are valid and exist in the system before including them in update requests to avoid 400 errors.
- For creating or updating points, use precise latitude and longitude values for accurate geographic representation.
- Regularly search for points to verify data integrity and handle any inconsistencies promptly.