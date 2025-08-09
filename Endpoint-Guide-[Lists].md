## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a List](#1-create-a-list)
  - [2. Update a List](#2-update-a-list)
  - [3. Delete a List](#3-delete-a-list)
  - [4. Search for Lists](#4-search-for-lists)
  - [5. Create a List Item](#5-create-a-list-item)
  - [6. Sort List Items](#6-sort-list-items)
  - [7. Search for List Items](#7-search-for-list-items)
  - [8. Update a List Item](#8-update-a-list-item)
  - [9. Delete a List Item](#9-delete-a-list-item)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Lists API based on the last three commits that affected the API and related schemas. Changes are presented in reverse chronological order, focusing on how they impact API usage.

- **August 9, 2025**:
  - Added automatic sort order handling when creating new list items in manual sort mode, improving user experience for custom ordering.
  - Enhanced the search for list items to apply sorting based on list settings, ensuring consistent results.
  - **Breaking Change:** Added a new `sort_ascending` field to list schemas; users must update their requests and responses to handle this optional boolean field, which affects sorting behavior.

- **August 8, 2025**:
  - Added a new endpoint for sorting list items, allowing users to specify a custom order for items in a list.
  - Added a new endpoint for searching list items, enabling filtered queries within a specific list.

- **August 3, 2025**:
  - **Breaking Change:** Updated endpoint paths to consistently include trailing slashes (e.g., changed from `/list/{list_id}` to `/list/{list_id}/`); users must update their API calls to use the new paths to avoid errors.

## Overview
The Lists API allows users to manage shared lists and their items within a household, facilitating collaboration for tasks like shopping or planning. It provides endpoints for creating, updating, deleting, and searching lists and items, with features like custom sorting to enhance organization and efficiency.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]). All endpoints require proper authentication to ensure data security.

## Endpoints
This section details the available endpoints for interacting with lists and list items. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create a List
- **Description**: Creates a new list associated with the user's household. The list includes details like title and optional settings for privacy and sorting.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list
  ```
- **Request Body Example**: A JSON payload is required. The example below shows all possible attributes with comments indicating if they are required or optional and any constraints.
  ```jsonc
  {
    "title":            "Shopping List",       // Required: The title of the list, must be a non-empty string
    "private":          false,                 // Optional: Whether the list is private, default is false
    "item_sort_order":  "ALPHABETICAL",        // Optional: Sort order for items (e.g., "MANUAL", "ALPHABETICAL", "DATE_ADDED"), default is "ALPHABETICAL"
    "insert_new_items": "TOP",                 // Optional: Position for inserting new items (e.g., "TOP", "BOTTOM"), default is "TOP"
    "description":      "List for groceries",  // Optional: Description of the list, must be a non-empty string if provided
    "passcode":         null,                  // Optional: Passcode for private lists, must be a non-empty string if provided
    "categories":       ["Food", "Drinks"],    // Optional: List of categories for items, must be an array of non-empty strings
    "sort_ascending":   true                   // Optional: Whether sorting is ascending, default is true
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List was successfully created |
  | 400  | Bad Request   | Invalid input data provided |
  | 403  | Forbidden     | Not authorized to create a list |
  | 404  | Not Found     | Household not found or not selected |
  | 500  | Internal Server Error | An unexpected server error occurred |

### 2. Update a List
- **Description**: Updates an existing list's details, such as title or sorting options. Only provided fields are changed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}
  ```
- **Request Body Example**: A JSON payload is required, but all fields are optional for partial updates.
  ```jsonc
  {
    "title":            "Updated Shopping List", // Optional: The title of the list, must be a non-empty string if provided
    "private":          true,                    // Optional: Whether the list is private
    "item_sort_order":  "MANUAL",                // Optional: Sort order for items (e.g., "MANUAL", "ALPHABETICAL", "DATE_ADDED")
    "insert_new_items": "BOTTOM",                // Optional: Position for inserting new items (e.g., "TOP", "BOTTOM")
    "description":      "Updated description",   // Optional: Description of the list, must be a non-empty string if provided
    "passcode":         "secret",                // Optional: Passcode for private lists, must be a non-empty string if provided
    "categories":       ["Food"],                // Optional: List of categories for items, must be an array of non-empty strings
    "sort_ascending":   false                    // Optional: Whether sorting is ascending
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List was successfully updated |
  | 400  | Bad Request   | Invalid input data provided |
  | 403  | Forbidden     | Not authorized to update the list |
  | 404  | Not Found     | List not found or not in the user's household |
  | 500  | Internal Server Error | An unexpected server error occurred |

### 3. Delete a List
- **Description**: Permanently deletes a list from the system. This action is restricted to the list's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List was successfully deleted |
  | 403  | Forbidden     | Not authorized to delete the list |
  | 404  | Not Found     | List not found or not in the user's household |
  | 500  | Internal Server Error | An unexpected server error occurred |

### 4. Search for Lists
- **Description**: Searches for lists within the user's household based on provided filters. Returns all lists if no filters are specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/search
  ```
- **Request Body Example**: A JSON payload is required, but all fields are optional.
  ```jsonc
  {
    "id":        123,          // Optional: The ID of a specific list to retrieve
    "title":     "Shopping",   // Optional: Filter by list title, must be a non-empty string
    "private":   true,         // Optional: Filter by privacy status
    "author_id": 456           // Optional: Filter by the ID of the list author
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Lists matching the search criteria were returned |
  | 400  | Bad Request   | Invalid search criteria provided |
  | 403  | Forbidden     | Not authorized to perform the search |
  | 404  | Not Found     | No lists found matching the criteria |
  | 500  | Internal Server Error | An unexpected server error occurred |

### 5. Create a List Item
- **Description**: Adds a new item to a specific list. The item includes details like name and optional attributes.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items
  ```
- **Request Body Example**: A JSON payload is required. The example below shows all possible attributes based on the schema.
  ```jsonc
  {
    "name":       "Milk",          // Required: The name of the list item, must be a non-empty string
    "quantity":   2,               // Optional: The quantity of the item, typically a number
    "checked":    false,           // Optional: Whether the item is checked off, default is false
    "notes":      "Low-fat milk",  // Optional: Additional notes for the item, must be a non-empty string if provided
    "due_date":   "2025-09-01T00:00:00Z", // Optional: Due date for the item, must be a valid ISO 8601 datetime string
    "category":   "Food"           // Optional: Category of the item, must be a non-empty string if provided
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List item was successfully created |
  | 400  | Bad Request   | Invalid input data provided |
  | 403  | Forbidden     | Not authorized to add items to the list |
  | 404  | Not Found     | List not found or not in the user's household |
  | 500  | Internal Server Error | An unexpected server error occurred |

### 6. Sort List Items
- **Description**: Updates the custom sort order of items within a specific list by providing a list of item IDs in the desired order.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/sort
  ```
- **Request Body Example**: A JSON payload is required with a list of item IDs.
  ```jsonc
  {
    "item_ids": [101, 102, 103] // Required: Array of item IDs in the desired sort order
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Sort order was successfully updated |
  | 400  | Bad Request   | Invalid item IDs provided or mismatch with list items |
  | 403  | Forbidden     | Not authorized to sort items in the list |
  | 404  | Not Found     | List not found or not in the user's household |
  | 500  | Internal Server Error | An unexpected server error occurred |

### 7. Search for List Items
- **Description**: Searches for items within a specific list based on filters. Returns all items if no filters are provided, sorted according to the list's settings.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/search
  ```
- **Request Body Example**: A JSON payload is required, but all fields are optional.
  ```jsonc
  {
    "id":       101,          // Optional: The ID of a specific item to retrieve
    "name":     "Milk",       // Optional: Filter by item name, must be a non-empty string
    "checked":  true,         // Optional: Filter by checked status
    "category": "Food"        // Optional: Filter by item category, must be a non-empty string
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List items matching the search criteria were returned |
  | 400  | Bad Request   | Invalid search criteria provided |
  | 403  | Forbidden     | Not authorized to search items in the list |
  | 404  | Not Found     | List or item not found |
  | 500  | Internal Server Error | An unexpected server error occurred |

### 8. Update a List Item
- **Description**: Updates an existing item's details within a specific list. Only provided fields are changed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/{item_id}
  ```
- **Request Body Example**: A JSON payload is required, but all fields are optional for partial updates.
  ```jsonc
  {
    "name":       "Updated Milk",  // Optional: The name of the item, must be a non-empty string if provided
    "quantity":   3,               // Optional: The quantity of the item
    "checked":    true,            // Optional: Whether the item is checked off
    "notes":      "Whole milk",    // Optional: Additional notes, must be a non-empty string if provided
    "due_date":   "2025-09-15T00:00:00Z", // Optional: Due date, must be a valid ISO 8601 datetime string if provided
    "category":   "Dairy"          // Optional: Category of the item, must be a non-empty string if provided
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List item was successfully updated |
  | 400  | Bad Request   | Invalid input data provided |
  | 403  | Forbidden     | Not authorized to update the item |
  | 404  | Not Found     | List or item not found |
  | 500  | Internal Server Error | An unexpected server error occurred |

### 9. Delete a List Item
- **Description**: Permanently deletes an item from a specific list. This action is restricted to the list's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/items/{item_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List item was successfully deleted |
  | 403  | Forbidden     | Not authorized to delete the item |
  | 404  | Not Found     | List or item not found |
  | 500  | Internal Server Error | An unexpected server error occurred |

## Error Handling
When using the Lists API, common errors may occur due to authentication issues, invalid data, or resource not found. Here are some typical errors and troubleshooting steps:

- **403 Forbidden**: This indicates a lack of authorization, such as attempting to modify a list or item not owned by the user. Ensure the user is logged in, has a household selected, and is the author of the resource. Check authentication tokens and household context.
- **404 Not Found**: Occurs when a list or item does not exist or is not accessible in the user's household. Verify the ID provided in the path and ensure it belongs to the correct household by reviewing household settings or using search endpoints first.
- **400 Bad Request**: Results from invalid input, such as missing required fields or incorrect data types. Validate the request body against the schema examples and ensure all constraints (e.g., non-empty strings) are met before sending the request.
- **401 Unauthorized**: May occur if authentication fails; refer to the [Security Guide](Endpoint-Guide-[Security]) for token validation and refresh steps.
- **500 Internal Server Error**: Indicates a server-side issue. Retry the request after a short delay, and if persistent, report the error with details like the endpoint and input data for further investigation.

## Tips and Tricks
To make the most of the Lists API, consider the following best practices:

- Use the search endpoints for efficient querying of lists and items, especially with filters, to reduce unnecessary data retrieval.
- When creating or updating lists, leverage sorting options (e.g., "MANUAL" or "ALPHABETICAL") to maintain organized data, and test sort behavior with the `sort_ascending` field.
- For collaborative scenarios, ensure only authorized users modify lists by checking authorship and household membership before operations.
- Handle partial updates wisely by including only changed fields in the request body to minimize data transfer and potential errors.
- When sorting items manually, provide a complete list of item IDs in the correct order to avoid validation errors.