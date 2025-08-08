## Table of Contents
- [Recent Changes](#recent-changes)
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

## Recent Changes
This section summarizes key changes to the Lists API based on the last three commits that modified the relevant API and schema files. Changes are listed in reverse chronological order, focusing on aspects that affect API usage.

- **August 03, 2025**:
  - Updated endpoint paths to include trailing slashes for consistency (e.g., PUT /list/{list_id}/). **Breaking Change:** Clients must update their API requests to use the new paths to avoid 404 errors.
  - Minor docstring corrections in the API code, with no impact on functionality or usage.

- **July 11, 2025**:
  - Minor docstring update in the schema definitions, with no changes to API behavior or request/response structures.

- **July 11, 2025**:
  - Minor docstring fix in the API code, with no functional changes affecting API usage.

## Overview
The Lists API allows users to manage customizable lists and their items within a household context, facilitating organization for tasks, shopping, or other collaborative activities. This feature helps users track items efficiently, with options for sorting, categorization, and privacy settings.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with lists and list items. All endpoints require proper authentication and are part of the `/list` path prefix.

### 1. Create a List
- **Description**: Creates a new list associated with the user's household. The list includes details like title and optional attributes such as privacy or categories.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list
  ```
- **Request Body Example**: A JSON payload is required to provide list details. The example below shows all possible attributes with comments indicating required or optional status and constraints.
  ```jsonc
  {
    "title":       "Shopping List",          // Required: The title of the list. Must be a string with at least 1 character.
    "private":    false,                     // Optional: Whether the list is private. Defaults to false if not provided.
    "description": "Groceries for the week", // Optional: A description of the list. Must be a string if provided.
    "passcode":   null,                      // Optional: A passcode for accessing private lists. Must be a string if provided.
    "categories": ["food", "household"]      // Optional: A list of categories for items. Must be an array of strings.
  }
  ```
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 201  | Created               | The list was successfully created. |
  | 400  | Bad Request           | Invalid input data, such as missing required fields or incorrect types. |
  | 403  | Forbidden             | The user is not authorized to create a list. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 2. Update a List
- **Description**: Updates an existing list's details, such as title or privacy settings. Only provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}
  ```
- **Request Body Example**: A JSON payload is required for partial updates. The example shows all possible attributes with comments.
  ```jsonc
  {
    "title":       "Updated Shopping List",  // Optional: The new title of the list. Must be a string with at least 1 character if provided.
    "private":    true,                      // Optional: Updated privacy status. Must be a boolean if provided.
    "description": "Revised groceries list", // Optional: Updated description. Must be a string if provided.
    "passcode":   null,                      // Optional: Updated passcode. Must be a string if provided.
    "categories": ["food"]                   // Optional: Updated list of categories. Must be an array of strings.
  }
  ```
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 200  | OK                    | The list was successfully updated. |
  | 400  | Bad Request           | Invalid input data or missing parameters. |
  | 403  | Forbidden             | The user is not authorized to update the list. |
  | 404  | Not Found             | The specified list does not exist or is not accessible. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 3. Delete a List
- **Description**: Permanently deletes a specified list. This action is restricted to the list's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}
  ```
- **Request Body Example**: No request body is needed, as the list ID is provided in the URL path.
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 204  | No Content            | The list was successfully deleted. |
  | 403  | Forbidden             | The user is not authorized to delete the list. |
  | 404  | Not Found             | The specified list does not exist or is not accessible. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 4. Search Lists
- **Description**: Searches for lists within the user's household based on provided criteria. If no criteria are given, all lists in the household are returned.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/search
  ```
- **Request Body Example**: A JSON payload is required for search criteria. All fields are optional.
  ```jsonc
  {
    "id":      123,                      // Optional: The ID of a specific list to search for. Must be a positive integer.
    "title":   "Shopping",               // Optional: Filter lists by title. Must be a string with at least 1 character.
    "private": true,                     // Optional: Filter lists by privacy status. Must be a boolean.
    "author_id": 456                      // Optional: Filter lists by author ID. Must be a positive integer.
  }
  ```
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 200  | OK                    | The search returned one or more lists matching the criteria. |
  | 400  | Bad Request           | Invalid search criteria provided. |
  | 403  | Forbidden             | The user is not authorized to perform the search. |
  | 404  | Not Found             | No lists found matching the criteria, especially if searching by ID. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 5. Create a List Item
- **Description**: Adds a new item to a specified list. The item includes details like name and optional attributes.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items
  ```
- **Request Body Example**: A JSON payload is required to provide item details. The example shows all possible attributes based on common usage.
  ```jsonc
  {
    "name":     "Milk",                  // Required: The name of the list item. Must be a string with at least 1 character.
    "quantity": 2,                       // Optional: The quantity of the item. Must be a number if provided.
    "checked":  false,                   // Optional: Whether the item is checked off. Must be a boolean.
    "notes":    "Low-fat milk"           // Optional: Additional notes for the item. Must be a string if provided.
  }
  ```
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 201  | Created               | The list item was successfully created. |
  | 400  | Bad Request           | Invalid input data, such as missing required fields. |
  | 403  | Forbidden             | The user is not authorized to add items to the list. |
  | 404  | Not Found             | The specified list does not exist or is not accessible. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 6. Update a List Item
- **Description**: Updates an existing item within a specified list. Only provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/{item_id}
  ```
- **Request Body Example**: A JSON payload is required for partial updates. The example shows all possible attributes.
  ```jsonc
  {
    "name":     "Updated Milk",          // Optional: The new name of the item. Must be a string with at least 1 character if provided.
    "quantity": 3,                       // Optional: Updated quantity. Must be a number if provided.
    "checked":  true,                    // Optional: Updated checked status. Must be a boolean if provided.
    "notes":    "Skim milk"              // Optional: Updated notes. Must be a string if provided.
  }
  ```
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 200  | OK                    | The list item was successfully updated. |
  | 400  | Bad Request           | Invalid input data or missing parameters. |
  | 403  | Forbidden             | The user is not authorized to update the item. |
  | 404  | Not Found             | The specified list or item does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 7. Delete a List Item
- **Description**: Permanently deletes a specified item from a list. This action is restricted to the list's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/items/{item_id}
  ```
- **Request Body Example**: No request body is needed, as the list and item IDs are provided in the URL path.
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 204  | No Content            | The list item was successfully deleted. |
  | 403  | Forbidden             | The user is not authorized to delete the item. |
  | 404  | Not Found             | The specified list or item does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

### 8. Search List Items
- **Description**: Searches for items within a specified list based on provided criteria. If no criteria are given, all items in the list are returned.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/search
  ```
- **Request Body Example**: A JSON payload is required for search criteria. All fields are optional.
  ```jsonc
  {
    "id":      789,                      // Optional: The ID of a specific item to search for. Must be a positive integer.
    "name":    "Milk",                   // Optional: Filter items by name. Must be a string with at least 1 character.
    "checked": true,                     // Optional: Filter items by checked status. Must be a boolean.
    "quantity": 2                        // Optional: Filter items by quantity. Must be a number if provided.
  }
  ```
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 200  | OK                    | The search returned one or more list items matching the criteria. |
  | 400  | Bad Request           | Invalid search criteria provided. |
  | 403  | Forbidden             | The user is not authorized to perform the search. |
  | 404  | Not Found             | The specified list or item does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred. |

## Error Handling
When using the Lists API, common errors may occur due to authentication issues, invalid input, or resource conflicts. Here are some typical errors and troubleshooting steps:
- **403 Forbidden**: Occurs if the user is not the author of the list or lacks permission. Ensure the user is logged in with the correct household selected and has ownership of the resource.
- **404 Not Found**: Happens when a list or item ID does not exist or is not accessible. Verify the ID is correct and belongs to the user's household by using search endpoints first.
- **400 Bad Request**: Results from invalid data, such as missing required fields or incorrect types. Check the request body against the schema and ensure all constraints are met, like string lengths or data types.
- **401 Unauthorized**: Indicates authentication failure. Confirm the user is logged in and refer to the [Security Guide](Endpoint-Guide-[Security]) for authentication setup.
- For persistent issues, review API responses for detailed error messages and consider testing with minimal requests to isolate problems.

## Tips and Tricks
- Use the search endpoints for efficient querying of lists and items, especially when filtering by specific criteria to reduce data transfer.
- Leverage partial updates with PUT requests to modify only necessary fields, improving performance and reducing errors.
- When creating or updating lists, define categories early to organize items effectively, such as for shopping or task management.
- Handle ID-based operations carefully by first retrieving data with search endpoints to confirm existence and avoid 404 errors.
- For collaborative use, ensure privacy settings are managed appropriately to control access within households.