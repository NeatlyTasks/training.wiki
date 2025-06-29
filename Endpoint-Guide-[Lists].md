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

The Lists endpoint provides functionality for managing lists and their associated items in the Neatly backend API. This feature is designed to help users organize and track items within a household context, such as shopping lists or task lists. It offers benefits like easy creation, updating, deletion, and searching of lists and items, promoting efficient collaboration and organization.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for interacting with lists and list items. Each endpoint requires proper authentication to ensure data security and relevance.

### 1. Create a List

- **Description**: This endpoint allows users to create a new list associated with their household. The list includes details like title and optional attributes.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list
  ```
- **Request Body Example** (in JSON format, using `jsonc` for comments):
  ```jsonc
  {
    "title":            "Shopping List",       // Required: String, minimum length 1
    "private":          false,                 // Optional: Boolean, indicates if the list is private; default is false
    "item_sort_order":  "alphabetical",        // Optional: String (enum value), specifies item sorting order; default is "alphabetical"
    "insert_new_items": "top",                 // Optional: String (enum value), specifies where new items are inserted; default is "top"
    "description":      "List for groceries",   // Optional: String, provides additional description
    "passcode":         null,                  // Optional: String, for access control if the list is private
    "categories":       "food, household"      // Optional: String, comma-separated categories for organization
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | The list was successfully created. |
  | 400  | Bad Request       | The request body contains invalid data. |
  | 403  | Forbidden         | The user does not have permission to perform this action. |
  | 404  | Not Found         | A related resource was not found. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 2. Update a List

- **Description**: This endpoint enables users to update an existing list's details, such as its title or privacy settings. Only provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}
  ```
- **Request Body Example** (in JSON format, using `jsonc` for comments):
  ```jsonc
  {
    "title":            null,                  // Optional: String, updates the list title if provided; minimum length 1 if set
    "private":          true,                  // Optional: Boolean, updates the privacy status if provided
    "item_sort_order":  null,                  // Optional: String (enum value), updates the item sort order if provided
    "insert_new_items": null,                  // Optional: String (enum value), updates the new item insertion position if provided
    "description":      "Updated description",  // Optional: String, updates the description if provided
    "passcode":         "newpass",             // Optional: String, updates the passcode if provided
    "categories":       null                   // Optional: String, updates the categories if provided
  }
  ```
  Note: All fields are optional, allowing for partial updates.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | The list was successfully updated. |
  | 400  | Bad Request       | The request body contains invalid data. |
  | 403  | Forbidden         | The user does not have permission to update this list. |
  | 404  | Not Found         | The specified list does not exist or is not accessible. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 3. Delete a List

- **Description**: This endpoint allows users to permanently delete a list from the system. The list and its associated items are removed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as the list ID is provided in the URL path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | The list was successfully deleted. |
  | 403  | Forbidden         | The user does not have permission to delete this list. |
  | 404  | Not Found         | The specified list does not exist or is not accessible. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 4. Search Lists

- **Description**: This endpoint facilitates searching for lists within the user's household based on provided criteria. It can return all lists or filtered results.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/search/
  ```
- **Request Body Example** (in JSON format, using `jsonc` for comments):
  ```jsonc
  {
    "id":        null,                 // Optional: Integer, specifies a list ID to search for a single list
    "title":     "Shopping",           // Optional: String, filters lists by title
    "private":   null,                 // Optional: Boolean, filters lists by privacy status
    "author_id": null                  // Optional: Integer, filters lists by author ID
  }
  ```
  Note: All fields are optional. If no filters are provided, all lists in the household are returned.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | The search returned one or more lists. |
  | 400  | Bad Request       | The request body contains invalid data. |
  | 403  | Forbidden         | The user does not have permission to perform this search. |
  | 404  | Not Found         | No lists match the search criteria (e.g., specific ID not found). |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 5. Create a List Item

- **Description**: This endpoint allows users to add a new item to a specific list within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/
  ```
- **Request Body Example** (in JSON format, using `jsonc` for comments):
  ```jsonc
  {
    "name":     "Milk",                // Required: String, the name of the list item; minimum length 1
    "quantity": 2,                     // Optional: Integer or String, specifies the quantity of the item
    "checked":  false                  // Optional: Boolean, indicates if the item is checked off; default is false
  }
  ```
  Note: Additional fields may be supported based on the API schema, but at minimum, the name is required.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | The list item was successfully created. |
  | 400  | Bad Request       | The request body contains invalid data. |
  | 403  | Forbidden         | The user does not have permission to add items to this list. |
  | 404  | Not Found         | The specified list does not exist or is not accessible. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 6. Update a List Item

- **Description**: This endpoint enables users to update an existing list item's details, such as its name or checked status. Only provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/{item_id}
  ```
- **Request Body Example** (in JSON format, using `jsonc` for comments):
  ```jsonc
  {
    "name":     null,                  // Optional: String, updates the item name if provided; minimum length 1 if set
    "quantity": null,                  // Optional: Integer or String, updates the quantity if provided
    "checked":  true                   // Optional: Boolean, updates the checked status if provided
  }
  ```
  Note: All fields are optional, allowing for partial updates.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | The list item was successfully updated. |
  | 400  | Bad Request       | The request body contains invalid data. |
  | 403  | Forbidden         | The user does not have permission to update this item. |
  | 404  | Not Found         | The specified list or item does not exist or is not accessible. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 7. Delete a List Item

- **Description**: This endpoint allows users to permanently delete a specific item from a list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/items/{item_id}
  ```
- **Request Body**: No request body is needed for this endpoint, as the list and item IDs are provided in the URL path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | The list item was successfully deleted. |
  | 403  | Forbidden         | The user does not have permission to delete this item. |
  | 404  | Not Found         | The specified list or item does not exist or is not accessible. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 8. Search List Items

- **Description**: This endpoint facilitates searching for items within a specific list based on provided criteria. It can return all items or filtered results.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/search
  ```
- **Request Body Example** (in JSON format, using `jsonc` for comments):
  ```jsonc
  {
    "id":       null,                  // Optional: Integer, specifies an item ID to search for a single item
    "name":     "Milk",                // Optional: String, filters items by name
    "checked":  null,                  // Optional: Boolean, filters items by checked status
    "quantity": null                   // Optional: Integer or String, filters items by quantity
  }
  ```
  Note: All fields are optional. If no filters are provided, all items in the specified list are returned.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | The search returned one or more list items. |
  | 400  | Bad Request       | The request body contains invalid data. |
  | 403  | Forbidden         | The user does not have permission to perform this search. |
  | 404  | Not Found         | The specified list or item does not exist or is not accessible. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

## Error Handling

When using the Lists endpoints, common errors may occur due to issues like invalid input, permission problems, or resource not found. Here are some frequent error codes and troubleshooting steps:

- **400 Bad Request**: This indicates invalid data in the request body or parameters. Check that all required fields are present and meet the specified constraints (e.g., string minimum length). Validate your input against the provided schema examples.
  
- **403 Forbidden**: This means the user lacks permission to perform the action, often because they are not the author of the list. Ensure the user is authenticated correctly and has the necessary roles or ownership. Refer to the [Security Guide](Endpoint-Guide-[Security]) for authentication verification.

- **404 Not Found**: This occurs when the specified resource (e.g., list or item ID) does not exist or is not accessible in the user's household. Verify the ID is correct and that the resource belongs to the current household context.

- **500 Internal Server Error**: This suggests an unexpected server-side issue. Retry the request after a short delay, and if the problem persists, contact support with details of the request and error message.

Always handle errors gracefully in your application by checking response codes and providing user-friendly messages.

## Tips and Tricks

To make the most of the Lists endpoints, consider the following best practices:

- **Use Search Endpoints Efficiently**: Leverage the search functionality to filter lists or items based on criteria, reducing the need for multiple requests. For example, use partial matches in string fields to retrieve relevant data quickly.

- **Handle Partial Updates**: When updating lists or items, only include the fields that need to change. This minimizes data transfer and avoids overwriting unintended values.

- **Validate Input Data**: Before sending requests, ensure data adheres to the schema constraints (e.g., required fields, data types). This helps prevent 400 errors and improves reliability.

- **Manage Household Context**: Since all operations are tied to a selected household, confirm the household is set correctly in the authentication process to avoid permission issues.

- **Batch Operations if Needed**: While the API does not support batch creates or updates in a single endpoint, consider grouping related operations in your application logic for better performance.

By following these guidelines, users can interact with the Lists endpoints more effectively and handle common scenarios with ease.