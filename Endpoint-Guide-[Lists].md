## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a new list](#1-create-a-new-list)
  - [2. Update a list](#2-update-a-list)
  - [3. Delete a list](#3-delete-a-list)
  - [4. Search for lists](#4-search-for-lists)
  - [5. Create a list item](#5-create-a-list-item)
  - [6. Update a list item](#6-update-a-list-item)
  - [7. Delete a list item](#7-delete-a-list-item)
  - [8. Search for list items](#8-search-for-list-items)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Lists endpoint allows users to manage lists and list items for household organization, such as shopping or to-do lists. This feature provides benefits like easy creation, updating, deletion, and searching of lists and items, with access control to ensure data privacy within households.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for interacting with lists and list items. Each endpoint requires proper authentication to ensure secure access.

### 1. Create a new list

- **Description**: This endpoint is used to create a new list associated with the user's household. The list includes details like title and optional attributes for customization.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list
  ```
- **Request Body Example**: A JSON payload is required to provide the list details. Below is an example with all possible attributes, including required and optional fields with constraints.

  ```jsonc
  {
    "title":            "Shopping List",       // Required: String with at least 1 character
    "private":          false,                 // Optional: Boolean, default is false
    "item_sort_order":  "ALPHABETICAL",        // Optional: String enum (e.g., "ALPHABETICAL", "MANUAL"), default is "ALPHABETICAL"
    "insert_new_items": "TOP",                 // Optional: String enum (e.g., "TOP", "BOTTOM"), default is "TOP"
    "description":      "List for groceries",  // Optional: String with at least 1 character
    "passcode":         "1234",                // Optional: String with at least 1 character
    "categories":       "Food, Household"      // Optional: String with at least 1 character
  }
  ```

- **HTTP Responses**:

  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 201  | Created       | The list was created successfully.       |
  | 400  | Bad Request   | Invalid input data, such as missing required fields or invalid values. |
  | 403  | Forbidden     | The user is not authorized to perform this action. |
  | 404  | Not Found     | The household or related resources could not be found. |

### 2. Update a list

- **Description**: This endpoint allows updating an existing list's details, such as title or privacy settings. Only the provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}
  ```
- **Request Body Example**: A JSON payload is required for the fields to update. All fields are optional to support partial updates.

  ```jsonc
  {
    "title":            "Updated Shopping List", // Optional: String with at least 1 character
    "private":          true,                    // Optional: Boolean
    "item_sort_order":  "MANUAL",                // Optional: String enum (e.g., "ALPHABETICAL", "MANUAL")
    "insert_new_items": "BOTTOM",                // Optional: String enum (e.g., "TOP", "BOTTOM")
    "description":      "Updated description",   // Optional: String with at least 1 character
    "passcode":         "5678",                  // Optional: String with at least 1 character
    "categories":       "Food"                   // Optional: String with at least 1 character
  }
  ```

- **HTTP Responses**:

  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 200  | OK            | The list was updated successfully.       |
  | 400  | Bad Request   | Invalid input data or update values.     |
  | 403  | Forbidden     | The user is not authorized to update this list. |
  | 404  | Not Found     | The list does not exist or is not accessible. |

### 3. Delete a list

- **Description**: This endpoint permanently deletes a specified list from the system.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}
  ```
- **Request Body Example**: No request body is needed, as the list ID is provided in the URL path.

- **HTTP Responses**:

  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 204  | No Content    | The list was deleted successfully.       |
  | 403  | Forbidden     | The user is not authorized to delete this list. |
  | 404  | Not Found     | The list does not exist or is not accessible. |

### 4. Search for lists

- **Description**: This endpoint searches for lists within the user's household based on provided criteria. It can return a single list by ID or multiple lists matching filters.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/search/
  ```
- **Request Body Example**: A JSON payload is required for search criteria. All fields are optional; if none are provided, all lists in the household are returned.

  ```jsonc
  {
    "id":        123,              // Optional: Positive integer, filters by specific list ID
    "title":     "Shopping",       // Optional: String with at least 1 character, filters by title
    "private":   true,             // Optional: Boolean, filters by privacy status
    "author_id": 456               // Optional: Positive integer, filters by author ID
  }
  ```

- **HTTP Responses**:

  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 200  | OK            | The search returned matching lists.      |
  | 400  | Bad Request   | Invalid search criteria provided.        |
  | 403  | Forbidden     | The user is not authorized to access the lists. |
  | 404  | Not Found     | No lists match the search criteria, especially if filtering by ID. |

### 5. Create a list item

- **Description**: This endpoint adds a new item to a specific list within the user's household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/
  ```
- **Request Body Example**: A JSON payload is required to provide the item details. Based on standard usage, the following attributes are supported.

  ```jsonc
  {
    "name":     "Milk",            // Required: String with at least 1 character
    "quantity": 2,                 // Optional: Integer or string, represents amount
    "unit":     "liters",          // Optional: String, specifies unit of measurement
    "checked":  false,             // Optional: Boolean, indicates if item is completed
    "notes":    "Low-fat variety"  // Optional: String with at least 1 character
  }
  ```

- **HTTP Responses**:

  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 201  | Created       | The list item was created successfully.  |
  | 400  | Bad Request   | Invalid input data, such as missing required fields. |
  | 403  | Forbidden     | The user is not authorized to add items to this list. |
  | 404  | Not Found     | The list does not exist or is not accessible. |

### 6. Update a list item

- **Description**: This endpoint updates an existing list item's details within a specific list. Only provided fields are changed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/{item_id}
  ```
- **Request Body Example**: A JSON payload is required for the fields to update. All fields are optional to support partial updates.

  ```jsonc
  {
    "name":     "Updated Milk",    // Optional: String with at least 1 character
    "quantity": 3,                 // Optional: Integer or string
    "unit":     "gallons",         // Optional: String
    "checked":  true,              // Optional: Boolean
    "notes":    "Whole milk"       // Optional: String with at least 1 character
  }
  ```

- **HTTP Responses**:

  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 200  | OK            | The list item was updated successfully.  |
  | 400  | Bad Request   | Invalid update data provided.            |
  | 403  | Forbidden     | The user is not authorized to update this item. |
  | 404  | Not Found     | The list or item does not exist or is not accessible. |

### 7. Delete a list item

- **Description**: This endpoint permanently deletes a specified list item from a list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/items/{item_id}
  ```
- **Request Body Example**: No request body is needed, as the list and item IDs are provided in the URL path.

- **HTTP Responses**:

  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 204  | No Content    | The list item was deleted successfully.  |
  | 403  | Forbidden     | The user is not authorized to delete this item. |
  | 404  | Not Found     | The list or item does not exist or is not accessible. |

### 8. Search for list items

- **Description**: This endpoint searches for items within a specific list based on provided criteria. It can return a single item by ID or multiple items matching filters.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/search
  ```
- **Request Body Example**: A JSON payload is required for search criteria. All fields are optional; if none are provided, all items in the list are returned.

  ```jsonc
  {
    "id":       789,               // Optional: Positive integer, filters by specific item ID
    "name":     "Milk",            // Optional: String with at least 1 character, filters by name
    "quantity": 2,                 // Optional: Integer or string, filters by quantity
    "checked":  true,              // Optional: Boolean, filters by checked status
    "unit":     "liters"           // Optional: String, filters by unit
  }
  ```

- **HTTP Responses**:

  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 200  | OK            | The search returned matching list items. |
  | 400  | Bad Request   | Invalid search criteria provided.        |
  | 403  | Forbidden     | The user is not authorized to access the list items. |
  | 404  | Not Found     | The list or items do not exist or are not accessible. |

## Error Handling

Common errors when using the Lists endpoints include authentication issues, invalid input, and resource not found scenarios. For example:

- **403 Forbidden**: This occurs if the user is not authorized to perform an action, such as updating a list they did not create. Ensure the user is logged in with the correct household selected and has the necessary permissions.
- **404 Not Found**: This happens when a specified list or item ID does not exist or is not accessible within the user's household. Verify the IDs are correct and belong to the current household.
- **400 Bad Request**: This is typically due to invalid data in the request body, such as missing required fields or incorrect data types. Check the request payload against the schema and ensure all constraints are met.

To troubleshoot, review the response details for specific error messages, confirm authentication credentials, and test with minimal requests to isolate issues.

## Tips and Tricks

- Use the search endpoints to efficiently filter lists and items without retrieving all data, reducing unnecessary network traffic.
- For updates, leverage partial updates by only including changed fields in the request body to minimize data transfer and potential errors.
- When creating or updating items, consider using consistent naming and units for better organization and searchability.
- Handle ID-based operations carefully by first retrieving available IDs through search endpoints to avoid 404 errors.
- If working with multiple households, ensure the correct household is selected in the authentication context before making requests.