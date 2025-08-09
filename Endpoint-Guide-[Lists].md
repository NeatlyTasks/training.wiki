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

This section summarizes the key changes to the Lists API based on the last three commits that affected the API and related schemas. Changes are listed in reverse chronological order, focusing on how they impact API usage.

- **August 09, 2025**:
  - Added support for ascending and descending sort orders in list and item operations, including new optional parameters in request bodies.
  - **Breaking Change:** Updated schemas for list creation, update, and response to include a `sort_ascending` field, which may require adjustments to requests and handling of responses.
  - Improved automatic sort order handling when creating new list items based on list settings.
  
- **August 08, 2025**:
  - Added new endpoints for manually sorting list items and searching list items with filtering and sorting capabilities.
  
- **August 03, 2025**:
  - **Breaking Change:** Modified endpoint paths to consistently include trailing slashes (e.g., `/list/{list_id}/`), requiring updates to all API calls that reference these paths.

## Overview

The Lists API enables users to create, manage, and organize custom lists and their items within a household context. This feature is useful for tasks such as shopping lists, to-do items, or any grouped collections, promoting better organization and collaboration. For details on authentication, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for interacting with lists and list items. Each endpoint is designed for standard HTTP usage, with requirements for authentication, request formats, and expected responses.

### 1. Create a List

- **Description**: This endpoint allows users to create a new list associated with their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list
  ```
- **Request Body Example** (JSONC format, required for creating a list):
  ```jsonc
  {
    "title":            "Shopping List",          // Required: String, minimum length 1
    "private":          false,                    // Optional: Boolean, defaults to false
    "item_sort_order":  "ALPHABETICAL",           // Optional: Enum string, defaults to "ALPHABETICAL"
    "insert_new_items": "TOP",                    // Optional: Enum string, defaults to "TOP"
    "description":      "List for weekly shopping",// Optional: String, minimum length 1
    "passcode":         null,                     // Optional: String, minimum length 1 (for private lists)
    "categories":       ["Food", "Household"],    // Optional: Array of strings
    "sort_ascending":   true                      // Optional: Boolean, defaults to true
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | The list was successfully created. |
  | 400  | Bad Request   | Invalid input data, such as missing required fields or incorrect types. |
  | 403  | Forbidden     | The user is not authorized to perform this action. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 2. Update a List

- **Description**: This endpoint allows users to update an existing list's details, such as its title or privacy settings.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}
  ```
- **Request Body Example** (JSONC format, optional fields for partial updates):
  ```jsonc
  {
    "title":            "Updated Shopping List",  // Optional: String, minimum length 1
    "private":          true,                     // Optional: Boolean
    "item_sort_order":  "MANUAL",                 // Optional: Enum string
    "insert_new_items": "BOTTOM",                 // Optional: Enum string
    "description":      "Revised description",    // Optional: String, minimum length 1
    "passcode":         "newpass",                // Optional: String, minimum length 1
    "categories":       ["Food"],                 // Optional: Array of strings
    "sort_ascending":   false                     // Optional: Boolean
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The list was successfully updated. |
  | 400  | Bad Request   | Invalid input data. |
  | 403  | Forbidden     | The user is not the author of the list. |
  | 404  | Not Found     | The specified list does not exist or is not accessible. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 3. Delete a List

- **Description**: This endpoint allows users to permanently delete a list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | The list was successfully deleted. |
  | 403  | Forbidden     | The user is not the author of the list. |
  | 404  | Not Found     | The specified list does not exist or is not accessible. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 4. Search for Lists

- **Description**: This endpoint allows users to search for lists within their household based on various filters.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/search
  ```
- **Request Body Example** (JSONC format, all fields optional):
  ```jsonc
  {
    "id":        123,                            // Optional: Positive integer, filters by specific list ID
    "title":     "Shopping",                     // Optional: String, minimum length 1
    "private":   true,                           // Optional: Boolean
    "author_id": 456                              // Optional: Positive integer
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | A list of matching lists is returned. If no filters are provided, all lists in the household are returned. |
  | 400  | Bad Request   | Invalid input data. |
  | 404  | Not Found     | No lists match the search criteria, especially if filtering by ID. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 5. Create a List Item

- **Description**: This endpoint allows users to add a new item to a specific list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items
  ```
- **Request Body Example** (JSONC format, required for creating an item):
  ```jsonc
  {
    "name":      "Milk",                         // Required: String, minimum length 1
    "quantity":  2,                              // Optional: Integer or string, represents item quantity
    "checked":   false,                          // Optional: Boolean, indicates if the item is completed
    "notes":     "Low-fat milk",                 // Optional: String
    "category":  "Food"                          // Optional: String, must match a category in the list if defined
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | The list item was successfully created. |
  | 400  | Bad Request   | Invalid input data or sort order conflicts. |
  | 403  | Forbidden     | The user is not the author of the list. |
  | 404  | Not Found     | The specified list does not exist or is not accessible. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 6. Sort List Items

- **Description**: This endpoint allows users to manually set the sort order of items within a list by providing a sequence of item IDs.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/sort
  ```
- **Request Body Example** (JSONC format, required for sorting):
  ```jsonc
  {
    "item_ids":  [101, 102, 103]                 // Required: Array of positive integers, representing item IDs in desired order
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | The sort order was successfully updated. |
  | 400  | Bad Request   | The provided item IDs do not match the list's items. |
  | 403  | Forbidden     | The user is not the author of the list. |
  | 404  | Not Found     | The specified list does not exist or is not accessible. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 7. Search for List Items

- **Description**: This endpoint allows users to search for items within a specific list based on filters, with automatic sorting applied.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/search
  ```
- **Request Body Example** (JSONC format, all fields optional):
  ```jsonc
  {
    "id":       101,                             // Optional: Positive integer, filters by specific item ID
    "name":     "Milk",                          // Optional: String, minimum length 1
    "checked":  true,                            // Optional: Boolean
    "category": "Food"                           // Optional: String
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | A list of matching items is returned, sorted according to list settings. |
  | 400  | Bad Request   | Invalid input data. |
  | 404  | Not Found     | The specified list or item does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 8. Update a List Item

- **Description**: This endpoint allows users to update an existing item's details within a list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/{item_id}
  ```
- **Request Body Example** (JSONC format, optional fields for partial updates):
  ```jsonc
  {
    "name":      "Updated Milk",                 // Optional: String, minimum length 1
    "quantity":  3,                              // Optional: Integer or string
    "checked":   true,                           // Optional: Boolean
    "notes":     "Whole milk now",               // Optional: String
    "category":  "Dairy"                         // Optional: String
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The list item was successfully updated. |
  | 400  | Bad Request   | Invalid input data. |
  | 403  | Forbidden     | The user is not the author of the list. |
  | 404  | Not Found     | The specified list or item does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 9. Delete a List Item

- **Description**: This endpoint allows users to permanently delete an item from a specific list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/items/{item_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | The list item was successfully deleted. |
  | 403  | Forbidden     | The user is not the author of the list. |
  | 404  | Not Found     | The specified list or item does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

## Error Handling

When using the Lists API, common errors can occur due to authentication issues, invalid data, or resource not found scenarios. Here are some typical errors and troubleshooting steps:

- **403 Forbidden**: This indicates a lack of authorization, often because the user is not the author of the list. Ensure the user is logged in with the correct household selected and has ownership of the resource.
- **404 Not Found**: This error occurs if the specified list or item ID does not exist or is not accessible within the user's household. Verify the ID is correct and the resource belongs to the current household.
- **400 Bad Request**: This is triggered by invalid input, such as missing required fields or incorrect data types. Check the request body against the schema examples and ensure all constraints are met.
- **General Troubleshooting**: Always include proper authentication headers. If errors persist, review the response details for specific messages and test with minimal requests to isolate issues.

## Tips and Tricks

- Use the search endpoints to efficiently filter and retrieve specific lists or items, reducing the need for multiple API calls.
- When creating or updating lists, leverage optional fields like `categories` to organize items effectively.
- For manual sorting of list items, provide item IDs in the exact desired order to avoid errors.
- Handle partial updates wisely by only including changed fields in the request body to minimize data transfer.
- Monitor response codes closely; a 204 status often indicates success with no content, so check for it in delete or sort operations.