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

- **August 23, 2025**:
  - Updated relationships in the list model to include cascade delete behavior, ensuring associated data is removed when a list is deleted. **Breaking Change:** If your application depends on associated data remaining after list deletion, frontend updates are required to handle this change.
- **August 9, 2025**:
  - Added a new `sort_ascending` field to list creation, update, and response schemas, enabling users to specify the direction of sorting.
  - Enhanced the create list item endpoint to automatically manage sort order based on list settings.
  - Improved the search list items endpoint to apply sorting dynamically according to list configuration. **Breaking Change:** Changes in sort order logic may affect item ordering; verify and update frontend handling to align with new behaviors.
- **August 8, 2025**:
  - Added a new endpoint for sorting list items to allow custom ordering.
  - Added a new endpoint for searching list items with filtering options.

## Overview

The Lists API allows users to create, manage, and interact with custom lists and their items within a household context. This feature supports organization of tasks, shopping lists, or other items, with benefits including flexible sorting, searching, and collaborative access. For authentication details, see the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create List

Description: Creates a new list associated with the user's household.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```
POST /list
```

Request body example:
```jsonc
{
  "title":            "Shopping List",            // Required: The title of the list, must be a non-empty string
  "private":          false,                      // Optional: Whether the list is private, default is false
  "item_sort_order":  "ALPHABETICAL",             // Optional: Sort order for items, default is "ALPHABETICAL"; possible values: "MANUAL", "ALPHABETICAL", "DATE_ADDED"
  "insert_new_items": "TOP",                      // Optional: Position for inserting new items, default is "TOP"; possible values: "TOP", "BOTTOM"
  "description":      "List for grocery shopping",// Optional: Description of the list, must be a non-empty string if provided
  "passcode":         null,                       // Optional: Passcode for private lists, must be a non-empty string if provided
  "categories":       ["Food", "Household"],      // Optional: List of categories for items, each must be a non-empty string
  "sort_ascending":   true                        // Optional: Whether sorting is ascending, default is true
}
```

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 201  | Created       | The list was successfully created. |
| 400  | Bad Request   | Invalid input data, such as incorrect types or constraints. |
| 401  | Unauthorized  | Authentication failed. |
| 403  | Forbidden     | User not authorized to create a list. |
| 404  | Not Found     | Household not found. |
| 500  | Internal Server Error | An unexpected server error occurred. |

### 2. Update List

Description: Updates an existing list's details, allowing partial changes.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```
PUT /list/{list_id}
```

Request body example:
```jsonc
{
  "title":            null,                       // Optional: The title of the list, must be a non-empty string if provided
  "private":          null,                       // Optional: Whether the list is private
  "item_sort_order":  null,                       // Optional: Sort order for items; possible values: "MANUAL", "ALPHABETICAL", "DATE_ADDED"
  "insert_new_items": null,                       // Optional: Position for inserting new items; possible values: "TOP", "BOTTOM"
  "description":      null,                       // Optional: Description of the list, must be a non-empty string if provided
  "passcode":         null,                       // Optional: Passcode for private lists, must be a non-empty string if provided
  "categories":       null,                       // Optional: List of categories for items, each must be a non-empty string
  "sort_ascending":   null                        // Optional: Whether sorting is ascending
}
```

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK            | The list was successfully updated. |
| 400  | Bad Request   | Invalid input data. |
| 401  | Unauthorized  | Authentication failed. |
| 403  | Forbidden     | User not authorized to update the list. |
| 404  | Not Found     | List not found or not in the user's household. |
| 500  | Internal Server Error | An unexpected server error occurred. |

### 3. Delete List

Description: Permanently deletes a specified list.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```
DELETE /list/{list_id}
```

Request body: No request body is needed, as the list ID is provided in the path.

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 204  | No Content    | The list was successfully deleted. |
| 401  | Unauthorized  | Authentication failed. |
| 403  | Forbidden     | User not authorized to delete the list. |
| 404  | Not Found     | List not found or not in the user's household. |
| 500  | Internal Server Error | An unexpected server error occurred. |

### 4. Search Lists

Description: Searches for lists within the user's household based on provided criteria.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```
POST /list/search
```

Request body example:
```jsonc
{
  "id":        null,            // Optional: Specific list ID to search for; if provided, returns a single list
  "title":     null,            // Optional: Filter by list title, must be a non-empty string if provided
  "private":   null,            // Optional: Filter by privacy status
  "author_id": null             // Optional: Filter by author ID
}
```

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK            | Lists matching the search criteria were returned. |
| 400  | Bad Request   | Invalid search criteria. |
| 401  | Unauthorized  | Authentication failed. |
| 404  | Not Found     | No lists found matching the criteria, especially if searching by ID. |
| 500  | Internal Server Error | An unexpected server error occurred. |

### 5. Create List Item

Description: Adds a new item to a specified list.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```
POST /list/{list_id}/items
```

Request body example:
```jsonc
{
  "name":      "Milk",          // Required: The name of the list item, must be a non-empty string
  "quantity":  null,            // Optional: Quantity of the item, can be a number or string
  "checked":   false,           // Optional: Whether the item is checked, default is false
  "notes":     null,            // Optional: Additional notes for the item
  "sort_order": null            // Optional: Custom sort order; handled automatically in some cases
}
```

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 201  | Created       | The list item was successfully created. |
| 400  | Bad Request   | Invalid input data or sort order conflicts. |
| 401  | Unauthorized  | Authentication failed. |
| 403  | Forbidden     | User not authorized to add items to the list. |
| 404  | Not Found     | List not found or not in the user's household. |
| 500  | Internal Server Error | An unexpected server error occurred. |

### 6. Sort List Items

Description: Updates the custom sort order of items in a specified list.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```
PUT /list/{list_id}/items/sort
```

Request body example:
```jsonc
{
  "item_ids": [1, 2, 3]         // Required: List of item IDs in the desired order
}
```

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 204  | No Content    | The sort order was successfully updated. |
| 400  | Bad Request   | Provided item IDs do not match the list's items. |
| 401  | Unauthorized  | Authentication failed. |
| 403  | Forbidden     | User not authorized to sort items in the list. |
| 404  | Not Found     | List not found or not in the user's household. |
| 500  | Internal Server Error | An unexpected server error occurred. |

### 7. Search List Items

Description: Searches for items within a specified list based on provided criteria, with automatic sorting applied.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```
POST /list/{list_id}/items/search
```

Request body example:
```jsonc
{
  "id":       null,            // Optional: Specific item ID to search for; if provided, returns a single item
  "name":     null,            // Optional: Filter by item name, must be a non-empty string if provided
  "checked":  null,            // Optional: Filter by checked status
  "quantity": null             // Optional: Filter by quantity
}
```

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK            | List items matching the search criteria were returned. |
| 400  | Bad Request   | Invalid search criteria. |
| 401  | Unauthorized  | Authentication failed. |
| 404  | Not Found     | List or item not found. |
| 500  | Internal Server Error | An unexpected server error occurred. |

### 8. Update List Item

Description: Updates an existing item's details in a specified list, allowing partial changes.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```
PUT /list/{list_id}/items/{item_id}
```

Request body example:
```jsonc
{
  "name":      null,            // Optional: The name of the list item, must be a non-empty string if provided
  "quantity":  null,            // Optional: Quantity of the item
  "checked":   null,            // Optional: Whether the item is checked
  "notes":     null             // Optional: Additional notes for the item
}
```

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK            | The list item was successfully updated. |
| 400  | Bad Request   | Invalid input data. |
| 401  | Unauthorized  | Authentication failed. |
| 403  | Forbidden     | User not authorized to update the item. |
| 404  | Not Found     | List or item not found. |
| 500  | Internal Server Error | An unexpected server error occurred. |

### 9. Delete List Item

Description: Permanently deletes a specified item from a list.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```
DELETE /list/{list_id}/items/{item_id}
```

Request body: No request body is needed, as the list and item IDs are provided in the path.

HTTP Responses:
| Code | Name          | Description |
|------|---------------|-------------|
| 204  | No Content    | The list item was successfully deleted. |
| 401  | Unauthorized  | Authentication failed. |
| 403  | Forbidden     | User not authorized to delete the item. |
| 404  | Not Found     | List or item not found. |
| 500  | Internal Server Error | An unexpected server error occurred. |

## Error Handling

Common errors when using the Lists API include:

- **404 Not Found**: Occurs when a list or item ID does not exist or is not accessible within the user's household. To troubleshoot, verify the ID using search endpoints and ensure the user is in the correct household.
- **403 Forbidden**: Happens when the user lacks permission, such as not being the list author. Check user roles and ownership before attempting modifications.
- **400 Bad Request**: Returned for issues like invalid data types, missing required fields, or constraint violations. Review the request body against the schema documentation and validate inputs.
- **401 Unauthorized**: Indicates authentication problems, such as expired or invalid tokens. Refer to the Security Guide for token management and renewal.

General troubleshooting steps include ensuring proper authentication, using search functionality to confirm resource existence, and handling partial updates with care to avoid unnecessary errors.

## Tips and Tricks

- Leverage the search endpoints to filter lists and items efficiently, reducing data transfer and improving performance.
- Set appropriate sort orders and insertion preferences when creating lists to align with user workflows.
- Use the sort endpoint for manual ordering after adding multiple items, especially in lists with custom arrangements.
- Remember that all API calls are household-specific; always ensure the correct household context is active in authentication to avoid access issues.
- For bulk operations, consider creating items first and then sorting, as automatic sort handling may apply during creation.