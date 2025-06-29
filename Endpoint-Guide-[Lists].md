## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a New List](#1-create-a-new-list)
  - [2. Update an Existing List](#2-update-an-existing-list)
  - [3. Delete an Existing List](#3-delete-an-existing-list)
  - [4. Search for Lists](#4-search-for-lists)
  - [5. Create a New List Item](#5-create-a-new-list-item)
  - [6. Update an Existing List Item](#6-update-an-existing-list-item)
  - [7. Delete an Existing List Item](#7-delete-an-existing-list-item)
  - [8. Search for List Items](#8-search-for-list-items)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Lists endpoint group in the Neatly backend API allows users to manage lists and list items, such as shopping lists or task lists, within a household context. This feature helps organize and share items efficiently, promoting collaboration among household members. All endpoints require proper authentication; for details on how to authenticate, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for managing lists and list items. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create a New List

- **Description**: This endpoint enables users to create a new list associated with their household. The list includes details like title and optional attributes.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list
  ```
- **Request Body Example**: The request body must conform to the list creation schema. All attributes are based on the defined schema.
  ```jsonc
  {
    "title":            "My Shopping List",       // Required: String, minimum length 1
    "private":          false,                    // Optional: Boolean, default is false
    "item_sort_order":  "ALPHABETICAL",           // Optional: Enum (e.g., "ALPHABETICAL", "MANUAL"), default is "ALPHABETICAL"
    "insert_new_items": "TOP",                    // Optional: Enum (e.g., "TOP", "BOTTOM"), default is "TOP"
    "description":      "List for groceries",     // Optional: String, minimum length 1 if provided
    "passcode":         null,                     // Optional: String, can be null
    "categories":       "Food,Groceries"          // Optional: String, can be null
  }
  ```
- **HTTP Responses**:
  | Code | Name       | Description                          |
  |------|------------|--------------------------------------|
  | 201  | Created    | The list was successfully created.   |
  | 400  | Bad Request | Invalid request body or data.        |
  | 403  | Forbidden   | User is not authorized to perform the action. |
  | 404  | Not Found   | Resource not found due to household mismatch. |

### 2. Update an Existing List

- **Description**: This endpoint allows users to update specific attributes of an existing list, such as its title or privacy settings. Only provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}
  ```
- **Request Body Example**: The request body supports partial updates based on the list update schema. All fields are optional.
  ```jsonc
  {
    "title":            "Updated Shopping List",  // Optional: String, minimum length 1 if provided
    "private":          true,                     // Optional: Boolean
    "item_sort_order":  "MANUAL",                 // Optional: Enum (e.g., "ALPHABETICAL", "MANUAL")
    "insert_new_items": "BOTTOM",                 // Optional: Enum (e.g., "TOP", "BOTTOM")
    "description":      "Updated description",    // Optional: String, minimum length 1 if provided
    "passcode":         "1234",                   // Optional: String
    "categories":       "Food,Household"          // Optional: String
  }
  ```
- **HTTP Responses**:
  | Code | Name       | Description                          |
  |------|------------|--------------------------------------|
  | 200  | OK         | The list was successfully updated.   |
  | 400  | Bad Request | Invalid request body or data.        |
  | 403  | Forbidden   | User is not authorized to update the list. |
  | 404  | Not Found   | The specified list does not exist or is inaccessible. |

### 3. Delete an Existing List

- **Description**: This endpoint permits users to permanently delete a list from the system.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}
  ```
- **Request Body**: No request body is required for this endpoint, as all necessary information is provided in the URL path.
- **HTTP Responses**:
  | Code | Name       | Description                          |
  |------|------------|--------------------------------------|
  | 204  | No Content | The list was successfully deleted.   |
  | 403  | Forbidden   | User is not authorized to delete the list. |
  | 404  | Not Found   | The specified list does not exist or is inaccessible. |

### 4. Search for Lists

- **Description**: This endpoint allows users to search for lists within their household based on optional filter criteria, such as ID or title. If no filters are provided, all lists in the household are returned.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/search
  ```
- **Request Body Example**: The request body contains optional search criteria based on the list search schema.
  ```jsonc
  {
    "id":        null,                          // Optional: Integer, specifies a list ID to search for a single list
    "title":     "Shopping",                    // Optional: String, filters lists by title
    "private":   true,                          // Optional: Boolean, filters lists by privacy status
    "author_id": null                           // Optional: Integer, filters lists by author ID
  }
  ```
- **HTTP Responses**:
  | Code | Name       | Description                          |
  |------|------------|--------------------------------------|
  | 200  | OK         | The search returned matching lists.  |
  | 400  | Bad Request | Invalid request body or data.        |
  | 403  | Forbidden   | User is not authorized to perform the search. |
  | 404  | Not Found   | No lists match the search criteria, especially if searching by ID. |

### 5. Create a New List Item

- **Description**: This endpoint enables users to add a new item to a specific existing list within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items
  ```
- **Request Body Example**: The request body must conform to the list item creation schema. Attributes are based on the defined schema (not fully provided, but inferred from context).
  ```jsonc
  {
    "name":     "Milk",                         // Required: String, minimum length 1
    "quantity": 2,                              // Optional: Integer or string, represents item quantity
    "checked":  false,                          // Optional: Boolean, indicates if the item is completed
    "notes":    "Low-fat milk"                  // Optional: String, additional notes about the item
  }
  ```
- **HTTP Responses**:
  | Code | Name       | Description                          |
  |------|------------|--------------------------------------|
  | 201  | Created    | The list item was successfully created. |
  | 400  | Bad Request | Invalid request body or data.        |
  | 403  | Forbidden   | User is not authorized to add items to the list. |
  | 404  | Not Found   | The specified list does not exist or is inaccessible. |

### 6. Update an Existing List Item

- **Description**: This endpoint allows users to modify specific attributes of an existing list item within a list, supporting partial updates.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/{item_id}
  ```
- **Request Body Example**: The request body supports partial updates based on the list item update schema. All fields are optional.
  ```jsonc
  {
    "name":     "Updated Milk Item",            // Optional: String, minimum length 1 if provided
    "quantity": 3,                              // Optional: Integer or string
    "checked":  true,                           // Optional: Boolean
    "notes":    "Whole milk instead"            // Optional: String
  }
  ```
- **HTTP Responses**:
  | Code | Name       | Description                          |
  |------|------------|--------------------------------------|
  | 200  | OK         | The list item was successfully updated. |
  | 400  | Bad Request | Invalid request body or data.        |
  | 403  | Forbidden   | User is not authorized to update the list item. |
  | 404  | Not Found   | The specified list or item does not exist or is inaccessible. |

### 7. Delete an Existing List Item

- **Description**: This endpoint permits users to permanently delete a specific list item from a list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/items/{item_id}
  ```
- **Request Body**: No request body is required for this endpoint, as all necessary information is provided in the URL path.
- **HTTP Responses**:
  | Code | Name       | Description                          |
  |------|------------|--------------------------------------|
  | 204  | No Content | The list item was successfully deleted. |
  | 403  | Forbidden   | User is not authorized to delete the list item. |
  | 404  | Not Found   | The specified list or item does not exist or is inaccessible. |

### 8. Search for List Items

- **Description**: This endpoint allows users to search for items within a specific list based on optional filter criteria, such as item name or status. If no filters are provided, all items in the list are returned.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/search
  ```
- **Request Body Example**: The request body contains optional search criteria based on the list item search schema.
  ```jsonc
  {
    "id":       null,                           // Optional: Integer, specifies an item ID to search for a single item
    "name":     "Milk",                         // Optional: String, filters items by name
    "checked":  false,                          // Optional: Boolean, filters items by completion status
    "quantity": null                            // Optional: Integer or string, filters items by quantity
  }
  ```
- **HTTP Responses**:
  | Code | Name       | Description                          |
  |------|------------|--------------------------------------|
  | 200  | OK         | The search returned matching list items. |
  | 400  | Bad Request | Invalid request body or data.        |
  | 403  | Forbidden   | User is not authorized to perform the search. |
  | 404  | Not Found   | The specified list or item does not exist or no items match the criteria. |

## Error Handling

When using the Lists endpoints, common HTTP error codes may occur due to various issues. Here's a guide to understanding and troubleshooting them:

- **400 Bad Request**: This typically indicates an invalid request body, such as missing required fields or incorrect data types. To troubleshoot, verify the request payload against the schema and ensure all constraints (e.g., minimum string length) are met.
- **403 Forbidden**: This error means the user lacks permission to perform the action, often because they are not the author of the list or item. Ensure the user is authenticated correctly and has the necessary household context.
- **404 Not Found**: This occurs when the specified resource (e.g., list or item ID) does not exist or is not accessible within the user's household. Check that the ID is correct and that the resource belongs to the current household.
- **Other Errors**: Less common errors, such as 500 Internal Server Error, may arise from server-side issues. In such cases, review API logs or contact support for assistance. Always handle errors gracefully in your application by checking response codes and providing user-friendly messages.

## Tips and Tricks

To make the most of the Lists endpoints, consider the following best practices:

- **Use Search Endpoints Efficiently**: Leverage the search functionality to filter results dynamically, reducing the need for multiple requests. For example, specify an ID for precise lookups or use other filters to narrow down results.
- **Handle Partial Updates**: When updating lists or items, only include the fields that need to change. This minimizes data transfer and avoids overwriting unintended attributes.
- **Authentication Management**: Ensure your application maintains a valid session and household selection to avoid repeated authentication errors. Refer to the Security Guide for optimal authentication strategies.
- **Data Validation**: Always validate input data client-side before sending requests to prevent 400 errors. Use the provided schema details to guide your implementation.
- **Idempotency**: For DELETE operations, note that they are idempotent—attempting to delete a non-existent resource should not cause issues beyond a 404 response, allowing safe retries if needed.