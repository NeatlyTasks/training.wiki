## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a List](#1-create-a-list)
  - [2. Update a List](#2-update-a-list)
  - [3. Delete a List](#3-delete-a-list)
  - [4. Search Lists](#4-search-lists)
  - [5. Create a List Item](#5-create-a-list-item)
  - [6. Update a List Item](#6-update-a-list-item)
  - [7. Delete a List Item](#7-delete-a-list-item)
  - [8. Search List Items](#8-search-list-items)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Lists endpoint enables users to manage lists and associated items within their household, facilitating organization and collaboration for tasks such as shopping or to-do lists. This feature promotes efficient sharing and tracking of items among household members.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create a List
- **Description**: Create a new list associated with the user's household. The list includes details like title and optional attributes for customization.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /list
  ```
- **Request body example**: A JSON object with the following attributes. All fields are based on the API schema, with required fields marked accordingly.
  ```jsonc
  {
    "title":            "Shopping List",            // Required string, minimum length 1
    "private":          false,                      // Optional boolean, indicates if the list is private, default is false
    "item_sort_order":  "alphabetical",             // Optional string, specifies item sorting order, default is "alphabetical". Possible values include "alphabetical", "manual"
    "insert_new_items": "top",                      // Optional string, specifies where new items are inserted, default is "top". Possible values include "top", "bottom"
    "description":      "List for groceries",       // Optional string
    "passcode":         "1234",                     // Optional string, for access control if the list is private
    "categories":       ["groceries", "home"]       // Optional array of strings, for categorizing the list
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | The list was created successfully. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | The user does not have permission to perform the action. |

### 2. Update a List
- **Description**: Update an existing list's details, such as title or privacy settings. Only the provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  PUT /list/{list_id}
  ```
- **Request body example**: A JSON object with optional attributes for partial updates.
  ```jsonc
  {
    "title":            "Updated Shopping List",    // Optional string, minimum length 1 if provided
    "private":          true,                       // Optional boolean
    "item_sort_order":  "manual",                   // Optional string, specifies item sorting order. Possible values include "alphabetical", "manual"
    "insert_new_items": "bottom",                   // Optional string, specifies where new items are inserted. Possible values include "top", "bottom"
    "description":      "Updated description",      // Optional string
    "passcode":         "5678",                     // Optional string
    "categories":       ["groceries"]               // Optional array of strings
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The list was updated successfully. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | The user is not authorized to update the list. |
  | 404  | Not Found     | The specified list does not exist. |

### 3. Delete a List
- **Description**: Permanently delete an existing list from the system.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /list/{list_id}
  ```
- **Request body example**: No request body is needed as the operation is based on the path parameter `list_id`.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | The list was deleted successfully. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | The user is not authorized to delete the list. |
  | 404  | Not Found     | The specified list does not exist. |

### 4. Search Lists
- **Description**: Search for lists within the user's household based on provided filters. Returns all lists if no filters are specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /list/search
  ```
- **Request body example**: A JSON object with optional search criteria.
  ```jsonc
  {
    "id":        123,               // Optional integer, filters by specific list ID
    "title":     "Shopping",        // Optional string, filters by list title
    "private":   true,              // Optional boolean, filters by privacy status
    "author_id": 456                 // Optional integer, filters by author ID
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The search returned matching lists successfully. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | The user does not have permission to perform the search. |
  | 404  | Not Found     | No lists match the search criteria, especially if filtering by ID. |

### 5. Create a List Item
- **Description**: Add a new item to a specific list within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /list/{list_id}/items
  ```
- **Request body example**: A JSON object with the item details. Based on the API schema, with required and optional fields.
  ```jsonc
  {
    "name":    "Milk",              // Required string, minimum length 1
    "quantity": 2,                  // Optional integer, specifies the quantity of the item
    "checked": false                // Optional boolean, indicates if the item is completed
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | The list item was created successfully. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | The user is not authorized to add items to the list. |
  | 404  | Not Found     | The specified list does not exist. |

### 6. Update a List Item
- **Description**: Update an existing item's details within a specific list. Only provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  PUT /list/{list_id}/items/{item_id}
  ```
- **Request body example**: A JSON object with optional attributes for partial updates.
  ```jsonc
  {
    "name":     "Updated Milk",     // Optional string, minimum length 1 if provided
    "quantity": 3,                  // Optional integer
    "checked": true                 // Optional boolean
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The list item was updated successfully. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | The user is not authorized to update the item. |
  | 404  | Not Found     | The specified list or item does not exist. |

### 7. Delete a List Item
- **Description**: Permanently delete an item from a specific list within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /list/{list_id}/items/{item_id}
  ```
- **Request body example**: No request body is needed as the operation is based on the path parameters `list_id` and `item_id`.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | The list item was deleted successfully. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | The user is not authorized to delete the item. |
  | 404  | Not Found     | The specified list or item does not exist. |

### 8. Search List Items
- **Description**: Search for items within a specific list based on provided filters. Returns all items if no filters are specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /list/{list_id}/items/search
  ```
- **Request body example**: A JSON object with optional search criteria.
  ```jsonc
  {
    "id":       789,                // Optional integer, filters by specific item ID
    "name":     "Milk",             // Optional string, filters by item name
    "checked":  true                 // Optional boolean, filters by completion status
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The search returned matching list items successfully. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | The user does not have permission to perform the search. |
  | 404  | Not Found     | The specified list or item does not exist. |

## Error Handling
- **404 Not Found**: Occurs when a specified resource (e.g., list or item) does not exist. Troubleshooting: Verify the ID is correct and belongs to the user's household.
- **403 Forbidden**: Happens when the user lacks permission, often because they are not the author. Troubleshooting: Ensure the user is authenticated as the correct household member with ownership rights.
- **400 Bad Request**: Results from invalid input data, such as incorrect data types or missing required fields. Troubleshooting: Check the request body against the schema and ensure all constraints are met.
- **401 Unauthorized**: Indicates authentication failure. Troubleshooting: Confirm login credentials and that a household is selected, as per the Security Guide.
- **General Advice**: Always include proper error handling in your application to parse and display API error details clearly to the user.

## Tips and Tricks
- Use the search endpoints to filter results efficiently, reducing the amount of data transferred and improving performance.
- When creating or updating lists, leverage categories and descriptions for better organization and ease of retrieval.
- Remember that only the author of a list can modify or delete it; consider sharing responsibilities by adjusting household roles if needed.
- For list items, use the `checked` field to track completion status, which can help in managing dynamic lists like shopping carts.
- Test endpoints with minimal required fields first to understand defaults, then add optional parameters for advanced customization.