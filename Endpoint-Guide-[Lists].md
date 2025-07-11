## Table of Contents
- [Recent Changes](#recent-changes)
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

## Recent Changes
No recent changes to the `Lists` API in the last 3 commits.

## Overview
The Lists API enables users to manage lists, such as shopping or task lists, within their household. It supports creating, updating, deleting, and searching lists and their items, helping to organize and track activities efficiently. For details on authentication, see the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with lists and list items. All endpoints require proper authentication to ensure data privacy and security.

### 1. Create a List
- **Description**: This endpoint allows users to create a new list associated with their household. The list includes details like a title and optional attributes such as privacy settings or categories.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list
  ```
- **Request Body Example**: A JSON payload is required. The example below includes all possible attributes with comments indicating if they are required or optional, along with constraints.
  ```jsonc
  {
    "title":            "Groceries",                  // Required: The title of the list, must be a string with at least 1 character
    "private":          false,                        // Optional: Whether the list is private, default is false
    "item_sort_order":  "ALPHABETICAL",               // Optional: The sort order for items, default is "ALPHABETICAL". Enum values include "ALPHABETICAL", "BY_DATE", etc.
    "insert_new_items": "TOP",                        // Optional: Where new items are inserted, default is "TOP". Enum values include "TOP", "BOTTOM", etc.
    "description":      "Weekly shopping list",       // Optional: A description of the list, must be a string with at least 1 character if provided
    "passcode":         "1234",                       // Optional: A passcode for accessing the list, must be a string with at least 1 character if provided
    "categories":       ["Food", "Household"]         // Optional: A list of categories for the list, each must be a string with at least 1 character
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | The list was successfully created. |
  | 400  | Bad Request   | The request body contains invalid data, such as incorrect category format. |
  | 401  | Unauthorized  | Authentication failed, e.g., invalid or missing credentials. |
  | 403  | Forbidden     | The user does not have permission to perform the action. |
  | 404  | Not Found     | The household or related resources were not found. |

### 2. Update a List
- **Description**: This endpoint allows users to update an existing list's details, such as changing the title or privacy settings. Only the provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}
  ```
  Where `{list_id}` is the ID of the list to update.
- **Request Body Example**: A JSON payload is required, but all fields are optional for partial updates. The example includes all possible attributes.
  ```jsonc
  {
    "title":            "Updated Groceries",         // Optional: The new title of the list, must be a string with at least 1 character if provided
    "private":          true,                         // Optional: Whether the list should be private
    "item_sort_order":  "BY_DATE",                    // Optional: The new sort order for items. Enum values include "ALPHABETICAL", "BY_DATE", etc.
    "insert_new_items": "BOTTOM",                     // Optional: The new insertion position for items. Enum values include "TOP", "BOTTOM", etc.
    "description":      "Updated weekly shopping",    // Optional: The new description, must be a string with at least 1 character if provided
    "passcode":         "5678",                       // Optional: The new passcode, must be a string with at least 1 character if provided
    "categories":       ["Food", "Essentials"]        // Optional: The new list of categories, each must be a string with at least 1 character
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The list was successfully updated. |
  | 400  | Bad Request   | The request body contains invalid data. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | The user is not authorized to update the list. |
  | 404  | Not Found     | The specified list does not exist or is not accessible. |

### 3. Delete a List
- **Description**: This endpoint allows users to permanently delete a list from their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}
  ```
  Where `{list_id}` is the ID of the list to delete.
- **Request Body**: No request body is needed, as the list ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | The list was successfully deleted. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | The user is not authorized to delete the list. |
  | 404  | Not Found     | The specified list does not exist or is not accessible. |

### 4. Search for Lists
- **Description**: This endpoint enables users to search for lists within their household based on criteria like ID or title. If no filters are provided, it returns all lists in the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/search
  ```
- **Request Body Example**: A JSON payload is optional; if provided, it contains search criteria. All fields are optional.
  ```jsonc
  {
    "id":        123,                               // Optional: The ID of a specific list to retrieve
    "title":     "Groceries",                       // Optional: Filter lists by title, must be a string with at least 1 character
    "private":   true,                              // Optional: Filter lists by privacy status
    "author_id": 456                                 // Optional: Filter lists by author ID
  }
  ```
- **Caption for Flowchart**: The following flowchart illustrates the search logic for this endpoint.
  ```mermaid
  graph LR
      Start((Start)) --> CheckID{ID specified?}
      CheckID -- Yes --> FindByID[Find list by ID]
      FindByID -- Found --> ReturnSingle[Return the list]
      FindByID -- Not Found --> Error404[Raise 404 Not Found]
      CheckID -- No --> ApplyFilters[Apply other filters if provided]
      ApplyFilters --> ReturnAll[Return all matching lists]
      Error404 --> End((End))
      ReturnSingle --> End
      ReturnAll --> End
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The search returned one or more lists. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | The user does not have access to the household. |
  | 404  | Not Found     | A specific list ID was requested but not found. |

### 5. Create a List Item
- **Description**: This endpoint allows users to add a new item to an existing list within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items
  ```
  Where `{list_id}` is the ID of the list to add the item to.
- **Request Body Example**: A JSON payload is required. The example is based on the ListItemCreate schema, which includes required and optional fields.
  ```jsonc
  {
    "name":     "Milk",                             // Required: The name of the item, must be a string with at least 1 character
    "quantity": 2,                                  // Optional: The quantity of the item, typically a number
    "checked":  false,                              // Optional: Whether the item is checked off, default is false
    "notes":    "Low-fat milk"                      // Optional: Additional notes about the item, must be a string with at least 1 character if provided
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | The list item was successfully created. |
  | 400  | Bad Request   | The request body contains invalid data. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | The user is not authorized to add items to the list. |
  | 404  | Not Found     | The specified list does not exist or is not accessible. |

### 6. Update a List Item
- **Description**: This endpoint allows users to update an existing item within a specific list, modifying details like quantity or status.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/{item_id}
  ```
  Where `{list_id}` is the ID of the list and `{item_id}` is the ID of the item to update.
- **Request Body Example**: A JSON payload is required, but all fields are optional for partial updates.
  ```jsonc
  {
    "name":     "Updated Milk",                     // Optional: The new name of the item, must be a string with at least 1 character if provided
    "quantity": 3,                                  // Optional: The new quantity of the item
    "checked":  true,                               // Optional: The new checked status of the item
    "notes":    "Skim milk instead"                 // Optional: The new notes about the item, must be a string with at least 1 character if provided
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The list item was successfully updated. |
  | 400  | Bad Request   | The request body contains invalid data. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | The user is not authorized to update the item. |
  | 404  | Not Found     | The specified list or item does not exist or is not accessible. |

### 7. Delete a List Item
- **Description**: This endpoint allows users to permanently delete an item from a specific list within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/items/{item_id}
  ```
  Where `{list_id}` is the ID of the list and `{item_id}` is the ID of the item to delete.
- **Request Body**: No request body is needed, as the IDs are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | The list item was successfully deleted. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | The user is not authorized to delete the item. |
  | 404  | Not Found     | The specified list or item does not exist or is not accessible. |

### 8. Search for List Items
- **Description**: This endpoint enables users to search for items within a specific list based on criteria like ID or name. If no filters are provided, it returns all items in the list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/search
  ```
  Where `{list_id}` is the ID of the list to search in.
- **Request Body Example**: A JSON payload is optional; if provided, it contains search criteria. All fields are optional.
  ```jsonc
  {
    "id":      789,                                 // Optional: The ID of a specific item to retrieve
    "name":    "Milk",                              // Optional: Filter items by name, must be a string with at least 1 character
    "checked": true,                                // Optional: Filter items by checked status
    "quantity": 2                                   // Optional: Filter items by quantity
  }
  ```
- **Caption for Flowchart**: The following flowchart illustrates the search logic for this endpoint.
  ```mermaid
  graph LR
      Start((Start)) --> CheckID{ID specified?}
      CheckID -- Yes --> FindByID[Find item by ID]
      FindByID -- Found --> ReturnSingle[Return the item]
      FindByID -- Not Found --> Error404[Raise 404 Not Found]
      CheckID -- No --> ApplyFilters[Apply other filters if provided]
      ApplyFilters --> ReturnAll[Return all matching items]
      Error404 --> End((End))
      ReturnSingle --> End
      ReturnAll --> End
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | The search returned one or more list items. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | The user does not have access to the list. |
  | 404  | Not Found     | The specified list or item does not exist. |

## Error Handling
Common errors when using the Lists API include authentication issues, permission problems, and invalid input. Here are some examples and troubleshooting steps:
- **401 Unauthorized**: Occurs if the user is not logged in or credentials are invalid. Ensure you are authenticated and provide valid tokens. Check the [Security Guide](Endpoint-Guide-[Security]) for authentication setup.
- **403 Forbidden**: Happens if the user lacks permission, such as trying to modify a list not owned by them. Verify that you are the author of the list and have the correct household selected.
- **404 Not Found**: Raised when a list or item ID does not exist or is not accessible. Confirm the ID is correct and belongs to your household by using search endpoints first.
- **400 Bad Request**: Results from invalid input, like incorrect data types or missing required fields. Review the request body schema and ensure all constraints are met, such as string lengths or enum values.
- For any error, inspect the response details for specific messages and adjust your request accordingly. If issues persist, verify your household context and API usage.

## Tips and Tricks
- Use the search endpoints to efficiently filter lists or items by criteria like ID or title, reducing the need for multiple requests.
- For updates, leverage partial updates by only including changed fields in the request body to minimize data transfer.
- Always include a household selection in your authentication to ensure context-specific operations.
- When creating or updating lists, consider using categories and sort orders to keep items organized.
- Test endpoints with minimal data first to understand responses before using complex payloads.