## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a List](#1-create-a-list)
  - [2. Update a List](#2-update-a-list)
  - [3. Delete a List](#3-delete-a-list)
  - [4. Search for Lists](#4-search-for-lists)
  - [5. Create a List Item](#5-create-a-list-item)
  - [6. Update a List Item](#6-update-a-list-item)
  - [7. Delete a List Item](#7-delete-a-list-item)
  - [8. Search for List Items](#8-search-for-list-items)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Lists endpoint in the Neatly backend API enables users to manage lists, such as shopping lists, within their household. This functionality supports creating, updating, deleting, and searching lists and their items, promoting organization and collaboration among household members. All endpoints require authentication; for details, refer to the [Authentication Guide](authentication-guide.md).

## Endpoints

This section details the available endpoints for managing lists and list items. Each endpoint is designed for specific operations, and all require the user to be authenticated with a household selected.

### 1. Create a List

- **Description**: This endpoint allows users to create a new list associated with their household. The list includes details like title and optional attributes for customization.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list
  ```
- **Request Body Example**: The request body must conform to the schema for creating a list. All possible attributes are shown below with example values and constraints.

  ```jsonc
  {
    "title":            "Groceries",          // Required: String, minimum length 1
    "private":          false,                // Optional: Boolean, default false
    "item_sort_order":  "alphabetical",       // Optional: Enum, default "alphabetical"; possible values: "alphabetical", "manual"
    "insert_new_items": "top",                // Optional: Enum, default "top"; possible values: "top", "bottom"
    "description":      "Weekly shopping list", // Optional: String, minimum length 1 or null
    "passcode":         null,                 // Optional: String, minimum length 1 or null
    "categories":       "food, essentials"    // Optional: String or null
  }
  ```

- **HTTP Responses**:

  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | List was successfully created. |
  | 400  | Bad Request       | Invalid input data provided. |
  | 403  | Forbidden         | User is not authorized to perform the action. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 2. Update a List

- **Description**: This endpoint enables users to update an existing list's details, such as its title or privacy settings. Only the provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}
  ```
- **Request Body Example**: The request body allows partial updates based on the schema. All possible attributes are optional.

  ```jsonc
  {
    "title":            null,                 // Optional: String, minimum length 1 or null
    "private":          null,                 // Optional: Boolean or null
    "item_sort_order":  null,                 // Optional: Enum or null; possible values: "alphabetical", "manual"
    "insert_new_items": null,                 // Optional: Enum or null; possible values: "top", "bottom"
    "description":      null,                 // Optional: String, minimum length 1 or null
    "passcode":         null,                 // Optional: String, minimum length 1 or null
    "categories":       null                  // Optional: String or null
  }
  ```

- **HTTP Responses**:

  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List was successfully updated. |
  | 400  | Bad Request       | Invalid input data provided. |
  | 403  | Forbidden         | User is not authorized to update the list. |
  | 404  | Not Found         | The specified list does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 3. Delete a List

- **Description**: This endpoint allows users to permanently delete a list from their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the operation is based solely on the list ID in the path.
- **HTTP Responses**:

  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | List was successfully deleted. |
  | 403  | Forbidden         | User is not authorized to delete the list. |
  | 404  | Not Found         | The specified list does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 4. Search for Lists

- **Description**: This endpoint supports searching for lists within the user's household based on provided criteria, such as ID or title. If no criteria are specified, it returns all lists in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/search/
  ```
- **Request Body Example**: The request body uses optional search criteria. All possible attributes are shown below.

  ```jsonc
  {
    "id":        null,              // Optional: Positive integer or null
    "title":     null,              // Optional: String, minimum length 1 or null
    "private":   null,              // Optional: Boolean or null
    "author_id": null               // Optional: Positive integer or null
  }
  ```

- **HTTP Responses**:

  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Lists matching the search criteria were successfully returned. |
  | 400  | Bad Request       | Invalid search criteria provided. |
  | 403  | Forbidden         | User is not authorized to perform the search. |
  | 404  | Not Found         | No lists found matching the criteria (e.g., specific ID not found). |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 5. Create a List Item

- **Description**: This endpoint allows users to add a new item to a specific list within their household. The item includes details like name and optional attributes.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/
  ```
- **Request Body Example**: The request body must conform to the schema for creating a list item. Based on typical attributes, an example is provided with constraints.

  ```jsonc
  {
    "name":    "Milk",          // Required: String, minimum length 1
    "quantity": null,           // Optional: String or integer (e.g., "2 liters" or 2) or null
    "checked": false            // Optional: Boolean, indicates if item is completed; default false
  }
  ```

- **HTTP Responses**:

  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | List item was successfully created. |
  | 400  | Bad Request       | Invalid input data provided. |
  | 403  | Forbidden         | User is not authorized to add items to the list. |
  | 404  | Not Found         | The specified list does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 6. Update a List Item

- **Description**: This endpoint enables users to update an existing list item's details within a specific list. Only the provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/{item_id}
  ```
- **Request Body Example**: The request body allows partial updates. All possible attributes are optional.

  ```jsonc
  {
    "name":     null,           // Optional: String, minimum length 1 or null
    "quantity": null,           // Optional: String or integer (e.g., "2 liters" or 2) or null
    "checked":  null            // Optional: Boolean or null
  }
  ```

- **HTTP Responses**:

  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List item was successfully updated. |
  | 400  | Bad Request       | Invalid input data provided. |
  | 403  | Forbidden         | User is not authorized to update the item. |
  | 404  | Not Found         | The specified list or item does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 7. Delete a List Item

- **Description**: This endpoint allows users to permanently delete a list item from a specific list within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/items/{item_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the operation is based solely on the list and item IDs in the path.
- **HTTP Responses**:

  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | List item was successfully deleted. |
  | 403  | Forbidden         | User is not authorized to delete the item. |
  | 404  | Not Found         | The specified list or item does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 8. Search for List Items

- **Description**: This endpoint supports searching for items within a specific list based on provided criteria, such as name or status. If no criteria are specified, it returns all items in the list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/search
  ```
- **Request Body Example**: The request body uses optional search criteria. All possible attributes are shown below.

  ```jsonc
  {
    "id":      null,            // Optional: Positive integer or null
    "name":    null,            // Optional: String, minimum length 1 or null
    "checked": null             // Optional: Boolean or null
  }
  ```

- **HTTP Responses**:

  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List items matching the search criteria were successfully returned. |
  | 400  | Bad Request       | Invalid search criteria provided. |
  | 403  | Forbidden         | User is not authorized to perform the search. |
  | 404  | Not Found         | The specified list or item does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

## Error Handling

When using the Lists endpoints, common HTTP error codes may occur due to various issues. Here are some frequent errors and troubleshooting steps:

- **400 Bad Request**: This indicates invalid input, such as missing required fields or incorrect data types. To troubleshoot, verify the request body against the schema and ensure all required attributes are provided with valid values.
- **403 Forbidden**: This means the user lacks permission, often because they are not the author of the list or item. Ensure the user is authenticated and has the correct household selected, and confirm ownership of the resource.
- **404 Not Found**: This occurs when the specified resource (e.g., list or item ID) does not exist or is not accessible in the user's household. Check that the IDs are correct and that the resource belongs to the current household.
- **500 Internal Server Error**: This suggests a server-side issue. If this persists, contact support or check for any API usage errors, as it may indicate a temporary system problem.

Always review the response details for specific error messages, which can provide additional context for debugging.

## Tips and Tricks

To make the most of the Lists endpoints, consider the following best practices:

- Use the search endpoints for efficient querying when retrieving specific or filtered lists and items, rather than fetching all data unnecessarily.
- When updating resources, provide only the fields that need to change to minimize data transfer and avoid overwriting unintended values.
- Ensure that list and item IDs are accurately tracked in your application to avoid common 404 errors.
- For collaborative environments, leverage the private attribute to control access, and use categories for better organization when creating or updating lists.
- Test endpoints with minimal required fields first to understand default behaviors, then add optional attributes as needed.