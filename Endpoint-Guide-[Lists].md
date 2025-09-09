## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create List](#1-create-list)
  - [2. Update List](#2-update-list)
  - [3. Delete List](#3-delete-list)
  - [4. Search Lists](#4-search-lists)
  - [5. Create List Item](#5-create-list-item)
  - [6. Sort List Items](#6-sort-list-items)
  - [7. Search List Items](#7-search-list-items)
  - [8. Update List Item](#8-update-list-item)
  - [9. Delete List Item](#9-delete-list-item)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes the key changes to the Lists API based on the last three commits that modified the relevant files. Changes are presented in reverse chronological order, focusing on impacts to endpoint usage, request/response schemas, and behaviors.

- **August 09, 2025**:
  - Added automatic sort order handling when creating new list items in manually sorted lists.
  - Introduced a new endpoint for custom sorting of list items.
  - Enhanced the search functionality for list items to support different sorting preferences.
  - **Breaking Change:** Added a new 'sort_ascending' field to list schemas, requiring updates to requests for creating or updating lists to handle ascending/descending order options.
  - Improved error handling and validation in several endpoints for better user feedback.

- **August 08, 2025**:
  - Added new endpoints for sorting and searching list items, expanding capabilities for managing list contents.
  - Updated authentication logic in search endpoints to ensure household context is properly enforced.

- **August 03, 2025**:
  - **Breaking Change:** Updated endpoint paths to consistently include trailing slashes (e.g., /list/{list_id}/), which may require adjustments to client requests to avoid 404 errors.
  - Minor updates to endpoint definitions for consistency in path handling.

## Overview
The Lists endpoint enables users to create, manage, and interact with lists such as shopping lists or to-do lists within a household context. This feature supports organizing items, searching, and customizing sort orders, making it easier to handle shared tasks and collections. Benefits include improved collaboration, efficient item tracking, and flexible filtering options.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for the Lists API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create List
- **Description**: Creates a new list associated with the user's household. The list includes details like title and optional attributes such as privacy or description.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "title":          "Groceries",          // Required: The title of the list, must be a non-empty string
    "private":        false,                // Optional: Whether the list is private, boolean default is false
    "description":    "Weekly shopping list",// Optional: Description of the list, string
    "passcode":       null,                 // Optional: Passcode for private lists, string or null
    "categories":     ["Food", "Household"],// Optional: List of categories for items, array of strings or null
    "item_sort_order": "ALPHABETICAL",      // Optional: Sort order for items, enum value (e.g., "MANUAL", "ALPHABETICAL", "DATE_ADDED"), default is "ALPHABETICAL"
    "insert_new_items":"TOP",               // Optional: Position to insert new items, enum value (e.g., "TOP", "BOTTOM"), default is "TOP"
    "sort_ascending": true                  // Optional: Whether sorting is ascending, boolean default is true
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List was successfully created. |
  | 400  | Bad Request   | Invalid input in the request body. |
  | 403  | Forbidden     | User is not authorized to create a list. |
  | 404  | Not Found     | Household not found or invalid context. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 2. Update List
- **Description**: Updates an existing list's details, such as title or sort order, based on the provided fields. Only specified fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "title":          null,                 // Optional: New title for the list, string or null to omit update
    "private":        true,                 // Optional: New privacy status, boolean or null
    "description":    "Updated description",// Optional: New description, string or null
    "passcode":       "newpass",            // Optional: New passcode, string or null
    "categories":     ["Updated Category"], // Optional: New categories, array of strings or null
    "item_sort_order": null,                // Optional: New sort order, enum value or null
    "insert_new_items":null,                // Optional: New insertion position, enum value or null
    "sort_ascending": false                 // Optional: New ascending sort flag, boolean or null
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List was successfully updated. |
  | 400  | Bad Request   | Invalid input or update data. |
  | 403  | Forbidden     | User is not the author of the list. |
  | 404  | Not Found     | List does not exist or not in user's household. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 3. Delete List
- **Description**: Permanently deletes a specified list. This action is restricted to the list's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as all necessary data is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List was successfully deleted. |
  | 403  | Forbidden     | User is not the author of the list. |
  | 404  | Not Found     | List does not exist or not in user's household. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 4. Search Lists
- **Description**: Searches for lists within the user's household based on provided filters, such as ID or title. Returns matching lists or all lists if no filters are specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/search
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "id":        null,                      // Optional: Specific list ID to search for, integer or null
    "title":     "Groceries",               // Optional: Filter by list title, string or null
    "private":   true,                      // Optional: Filter by privacy status, boolean or null
    "author_id": null                       // Optional: Filter by author ID, integer or null
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Lists matching the search criteria were returned. |
  | 400  | Bad Request   | Invalid search criteria provided. |
  | 404  | Not Found     | No lists found matching the criteria, especially if searching by ID. |
  | 403  | Forbidden     | User is not authorized to access the household lists. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 5. Create List Item
- **Description**: Adds a new item to a specified list. The item includes details like name and can be sorted based on list settings.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "name":       "Milk",                   // Required: The name of the list item, must be a non-empty string
    "quantity":   2,                        // Optional: Quantity of the item, integer or null
    "checked":    false,                    // Optional: Whether the item is checked, boolean default is false
    "description": null,                    // Optional: Description of the item, string or null
    "sort_order": null                      // Optional: Custom sort order, integer or null (handled automatically in some modes)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List item was successfully created. |
  | 400  | Bad Request   | Invalid input or list sort mode conflict. |
  | 403  | Forbidden     | User is not the author of the list. |
  | 404  | Not Found     | List does not exist or not in user's household. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 6. Sort List Items
- **Description**: Updates the custom sort order of items within a specified list by providing a list of item IDs in the desired order.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/sort
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "item_ids": [1, 2, 3]                   // Required: Array of item IDs in the desired sort order, must match all items in the list
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Sort order was successfully updated. |
  | 400  | Bad Request   | Provided item IDs do not match the list's items. |
  | 403  | Forbidden     | User is not the author of the list. |
  | 404  | Not Found     | List does not exist or not in user's household. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 7. Search List Items
- **Description**: Searches for items within a specific list based on filters like name or checked status, with results ordered according to list settings.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/search
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "id":        null,                      // Optional: Specific item ID to search for, integer or null
    "name":      "Milk",                    // Optional: Filter by item name, string or null
    "checked":   true,                      // Optional: Filter by checked status, boolean or null
    "quantity":  null                       // Optional: Filter by quantity, integer or null
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List items matching the search criteria were returned. |
  | 400  | Bad Request   | Invalid search criteria provided. |
  | 404  | Not Found     | List or item does not exist or not in user's household. |
  | 403  | Forbidden     | User is not authorized to access the list. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 8. Update List Item
- **Description**: Updates an existing item's details in a specified list, such as name or checked status. Only provided fields are changed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/{item_id}
  ```
- **Request Body Example** (JSON format with comments indicating required/optional fields and constraints):
  ```jsonc
  {
    "name":       "Updated Milk",           // Optional: New name for the item, string or null
    "quantity":   3,                        // Optional: New quantity, integer or null
    "checked":    true,                     // Optional: New checked status, boolean or null
    "description": null                     // Optional: New description, string or null
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List item was successfully updated. |
  | 400  | Bad Request   | Invalid update data provided. |
  | 403  | Forbidden     | User is not the author of the list. |
  | 404  | Not Found     | List or item does not exist or not in user's household. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 9. Delete List Item
- **Description**: Permanently deletes a specified item from a list. This action is restricted to the list's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/items/{item_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as all necessary data is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List item was successfully deleted. |
  | 403  | Forbidden     | User is not the author of the list. |
  | 404  | Not Found     | List or item does not exist or not in user's household. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

## Error Handling
When using the Lists API, common errors may occur due to invalid inputs, authorization issues, or resource not found. Here are some typical errors and troubleshooting steps:

- **400 Bad Request**: This indicates invalid data in the request body or parameters. Check that all required fields are provided and match the expected formats (e.g., strings for titles, integers for IDs). Validate your input against the schema examples in the endpoint descriptions.
- **403 Forbidden**: This means the user lacks permission, often because they are not the author of the list. Ensure the user is authenticated and has the correct household selected. Verify user roles and access rights before making requests.
- **404 Not Found**: This occurs when the specified list or item does not exist or is not accessible in the user's household. Confirm that the ID provided in the path is correct and that the resource belongs to the current household context.
- **500 Internal Server Error**: This suggests an unexpected server-side issue. Retry the request after a short delay, and if the problem persists, check for any recent changes or contact support for assistance.
- General Troubleshooting: Always include proper authentication headers and ensure the household is selected. Use the search endpoints to verify resource existence before performing updates or deletions.

## Tips and Tricks
- Use the search endpoints for efficient filtering of lists and items, reducing the need to fetch and process large datasets manually.
- When creating or updating lists, leverage the sort order options to customize how items are displayed, improving user experience in applications.
- For bulk operations like sorting multiple items, ensure the item IDs are provided in the exact desired order to avoid inconsistencies.
- Handle partial updates wisely by only including changed fields in the request body to minimize data transfer and potential errors.
- Always check response status codes and handle errors gracefully in your client application to provide better feedback to users.