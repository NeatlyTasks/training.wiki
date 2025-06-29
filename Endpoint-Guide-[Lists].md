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

The Lists endpoint provides functionality for managing lists and their associated items within the Neatly backend API. This feature is designed to help users organize tasks, such as shopping lists or to-do items, in a household context. Benefits include easy creation, updating, and searching of lists, promoting collaboration and efficiency among household members.

For details on authentication, see the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for interacting with lists and list items. All endpoints require proper authentication to ensure data security and relevance to the user's household.

### 1. Create a New List

- **Description**: This endpoint allows users to create a new list associated with their household. The list includes details such as a title and optional attributes like privacy settings.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list
  ```
- **Request Body Example**: A JSON object based on the ListCreate schema. The following example includes all possible attributes with comments indicating required or optional status and constraints.
  ```jsonc
  {
    "title":            "Shopping List",          // Required: String, minimum length 1
    "private":          false,                    // Optional: Boolean, default is false
    "item_sort_order":  "alphabetical",           // Optional: Enum (e.g., "alphabetical", "manual"), default is "alphabetical"
    "insert_new_items": "top",                    // Optional: Enum (e.g., "top", "bottom"), default is "top"
    "description":      "List for groceries",     // Optional: String
    "passcode":         "1234",                   // Optional: String
    "categories":       "food, household"         // Optional: String
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | The list was successfully created. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 403  | Forbidden     | Not authorized to perform the action. |
  | 404  | Not Found     | Resource not found (e.g., household issues). |

### 2. Update an Existing List

- **Description**: This endpoint enables users to update specific attributes of an existing list, such as changing the title or privacy settings. Only provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}
  ```
- **Request Body Example**: A JSON object based on the ListUpdate schema. All fields are optional for partial updates, with comments on constraints.
  ```jsonc
  {
    "title":            "Updated Shopping List",  // Optional: String, minimum length 1 if provided
    "private":          true,                     // Optional: Boolean
    "item_sort_order":  "manual",                 // Optional: Enum (e.g., "alphabetical", "manual")
    "insert_new_items": "bottom",                 // Optional: Enum (e.g., "top", "bottom")
    "description":      "Updated description",    // Optional: String
    "passcode":         "5678",                   // Optional: String
    "categories":       "food"                    // Optional: String
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The list was successfully updated. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 403  | Forbidden     | Not authorized to perform the action. |
  | 404  | Not Found     | The specified list does not exist. |

### 3. Delete an Existing List

- **Description**: This endpoint allows users to permanently delete a list from their household. The operation removes the list and its association with any items.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}
  ```
- **Request Body**: No request body is needed, as the list ID is provided in the URL path.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | The list was successfully deleted. |
  | 403  | Forbidden     | Not authorized to perform the action. |
  | 404  | Not Found     | The specified list does not exist. |

### 4. Search for Lists

- **Description**: This endpoint supports searching for lists within the user's household based on provided criteria. It can return a single list by ID or multiple lists matching filters.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/search/
  ```
- **Request Body Example**: A JSON object based on the ListSearch schema. All fields are optional, with comments on constraints.
  ```jsonc
  {
    "id":        123,                     // Optional: Positive integer, specifies a list ID
    "title":     "Shopping",              // Optional: String, filters by title
    "private":   true,                    // Optional: Boolean, filters by privacy status
    "author_id": 456                       // Optional: Positive integer, filters by author ID
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The search returned matching lists. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 403  | Forbidden     | Not authorized to perform the action. |
  | 404  | Not Found     | No matching lists found (e.g., specific ID not found). |

### 5. Create a New List Item

- **Description**: This endpoint allows users to add a new item to a specific list within their household. Items can include details like name and quantity.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/
  ```
- **Request Body Example**: Based on the ListItemCreate schema (not fully defined in provided details, but inferred from context). Include required and optional attributes.
  ```jsonc
  {
    "name":     "Milk",                   // Required: String, minimum length 1
    "quantity": 2,                        // Optional: Integer or string, represents amount
    "checked":  false,                    // Optional: Boolean, indicates if item is completed
    "notes":    "Low-fat variety"         // Optional: String, additional details
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | The list item was successfully created. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 403  | Forbidden     | Not authorized to perform the action. |
  | 404  | Not Found     | The specified list does not exist. |

### 6. Update an Existing List Item

- **Description**: This endpoint enables users to modify attributes of an existing list item, such as marking it as checked or updating the quantity. Only provided fields are changed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/{item_id}
  ```
- **Request Body Example**: Based on the ListItemUpdate schema. All fields are optional for partial updates.
  ```jsonc
  {
    "name":     "Updated Milk",           // Optional: String, minimum length 1 if provided
    "quantity": 3,                        // Optional: Integer or string
    "checked":  true,                     // Optional: Boolean
    "notes":    "Whole milk instead"      // Optional: String
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The list item was successfully updated. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 403  | Forbidden     | Not authorized to perform the action. |
  | 404  | Not Found     | The specified list or item does not exist. |

### 7. Delete an Existing List Item

- **Description**: This endpoint allows users to permanently delete a specific item from a list within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/items/{item_id}
  ```
- **Request Body**: No request body is needed, as the list and item IDs are provided in the URL path.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | The list item was successfully deleted. |
  | 403  | Forbidden     | Not authorized to perform the action. |
  | 404  | Not Found     | The specified list or item does not exist. |

### 8. Search for List Items

- **Description**: This endpoint supports searching for items within a specific list based on criteria. It can return a single item by ID or multiple items matching filters.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/search
  ```
- **Request Body Example**: Based on the ListItemSearch schema. All fields are optional.
  ```jsonc
  {
    "id":       789,                      // Optional: Positive integer, specifies an item ID
    "name":     "Milk",                   // Optional: String, filters by item name
    "checked":  false,                    // Optional: Boolean, filters by completion status
    "quantity": 2                         // Optional: Integer or string, filters by quantity
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The search returned matching list items. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 403  | Forbidden     | Not authorized to perform the action. |
  | 404  | Not Found     | The specified list or item does not exist. |

## Error Handling

When using the Lists endpoints, you may encounter HTTP error responses. Common errors include:

- **400 Bad Request**: This occurs when the input data is invalid or missing required fields. To troubleshoot, verify that your request body matches the schema, ensuring all required attributes are present and constraints (e.g., minimum string length) are met.
- **403 Forbidden**: This indicates a lack of authorization, often because the user is not the author of the list or does not have access. Ensure you are logged in with the correct user account and that the household is properly selected.
- **404 Not Found**: This happens when the specified resource (e.g., list or item ID) does not exist or is not accessible in the user's household. Check that the IDs are correct and that the resource belongs to your household.
- **Other Errors**: For less common issues, such as server errors (5xx codes), review the error details in the response and ensure your API connection is stable. Always handle errors gracefully in your application by checking response status codes.

## Tips and Tricks

- **Efficient Searching**: Use the search endpoints to filter results dynamically. For example, specify an ID for precise lookups or use other fields to narrow down lists or items, reducing the amount of data transferred.
- **Partial Updates**: When updating lists or items, only include the fields you want to change in the request body. This minimizes errors and keeps requests concise.
- **Household Context**: Always ensure your household is selected before making requests, as all operations are household-specific. This helps avoid authorization issues.
- **Data Validation**: Before sending requests, validate your data against the schema to prevent common errors like invalid enums or missing required fields.
- **Best Practices**: Batch operations where possible (e.g., use search to retrieve multiple items at once), and handle responses asynchronously in your application for better performance.