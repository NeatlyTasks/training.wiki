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
This section summarizes key changes to the Lists API and related schemas based on the last 5 commits. Changes are presented in reverse chronological order by commit date, focusing on modifications that affect API usage. Breaking changes, which may require updates to client applications, are explicitly marked.

- **July 11, 2025**:
  - No significant user-impacting changes; minor documentation updates in the create_list endpoint.
  - No significant user-impacting changes; minor documentation updates in the create_list endpoint.

- **July 4, 2025**:
  - **Breaking Change:** Modified the categories field in the request schema for creating a list to require a list of strings instead of a single string, with added validation to ensure the correct format.

- **June 24, 2025**:
  - No significant changes; internal code reorganization with no impact on API endpoints or schemas.

- **June 23, 2025**:
  - **Breaking Change:** Changed the base path for all list-related endpoints from "/lists" to "/list", requiring updates to API calls. Additionally, removed several endpoints for advanced operations (e.g., adding or removing members, projects, tasks, and tags), simplifying the API to focus on basic create, update, delete, and search functionality.

## Overview
The Lists API allows users to manage shared lists within a household, such as shopping or task lists. It provides tools for creating, updating, deleting, and searching lists and their items, promoting organization and collaboration. Benefits include easy item tracking, filtering capabilities, and household-specific access control.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create a List
Description: This endpoint creates a new list associated with the user's household. The list includes details like title and optional attributes.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /list
```

Request body example (JSON):
```jsonc
{                           // Example request body for creating a list
  "title": "Shopping List", // Required: The title of the list (string, min length 1)
  "private": false,         // Optional: Whether the list is private (boolean, default false)
  "item_sort_order": "ALPHABETICAL", // Optional: Sort order for items (string enum, e.g., "ALPHABETICAL", "MANUAL")
  "insert_new_items": "TOP", // Optional: Position for inserting new items (string enum, e.g., "TOP", "BOTTOM")
  "description": "Groceries and essentials", // Optional: Description of the list (string)
  "passcode": "secret",     // Optional: Passcode for access control (string)
  "categories": [           // Optional: List of categories for the list (array of strings)
    "Food",
    "Household"
  ]
}
```

HTTP responses:
| Code | Name              | Description |
|------|-------------------|-------------|
| 201  | Created           | List created successfully |
| 400  | Bad Request       | Invalid input data, such as incorrect format for categories |
| 403  | Forbidden         | User not authorized to create the list |
| 500  | Internal Server Error | An unexpected server error occurred |

### 2. Update a List
Description: This endpoint updates an existing list's details, such as title or privacy settings. Only provided fields are modified.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
PUT /list/{list_id}
```

Request body example (JSON):
```jsonc
{                           // Example request body for updating a list
  "title": "Updated List",  // Optional: The new title of the list (string, min length 1)
  "private": true,          // Optional: Whether to make the list private (boolean)
  "item_sort_order": "MANUAL", // Optional: New sort order for items (string enum)
  "insert_new_items": "BOTTOM", // Optional: New position for inserting items (string enum)
  "description": "Revised description", // Optional: New description (string)
  "passcode": "newsecret",  // Optional: New passcode for access control (string)
  "categories": [           // Optional: Updated list of categories (array of strings)
    "Updated Category"
  ]
}
```

HTTP responses:
| Code | Name              | Description |
|------|-------------------|-------------|
| 200  | OK                | List updated successfully |
| 403  | Forbidden         | User not authorized to update the list |
| 404  | Not Found         | List does not exist or not accessible in the user's household |
| 500  | Internal Server Error | An unexpected server error occurred |

### 3. Delete a List
Description: This endpoint permanently deletes a list from the system. Only the list's author can perform this action.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
DELETE /list/{list_id}
```

No request body is needed, as the list ID is provided in the URL path.

HTTP responses:
| Code | Name              | Description |
|------|-------------------|-------------|
| 204  | No Content        | List deleted successfully |
| 403  | Forbidden         | User not authorized to delete the list |
| 404  | Not Found         | List does not exist or not accessible in the user's household |
| 500  | Internal Server Error | An unexpected server error occurred |

### 4. Search for Lists
Description: This endpoint searches for lists within the user's household based on provided criteria, such as ID or title.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /list/search
```

Request body example (JSON):
```jsonc
{                           // Example request body for searching lists
  "id": 123,                // Optional: Specific list ID to search for (integer)
  "title": "Shopping",      // Optional: Title to match (string)
  "private": false,         // Optional: Filter by privacy status (boolean)
  "author_id": 456          // Optional: Filter by author ID (integer)
}
```

HTTP responses:
| Code | Name              | Description |
|------|-------------------|-------------|
| 200  | OK                | Lists found and returned |
| 404  | Not Found         | No lists match the search criteria, especially if searching by ID |
| 403  | Forbidden         | User not authorized to access the lists |
| 500  | Internal Server Error | An unexpected server error occurred |

### 5. Create a List Item
Description: This endpoint adds a new item to a specific list within the user's household.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /list/{list_id}/items
```

Request body example (JSON):
```jsonc
{                           // Example request body for creating a list item
  "name": "Milk",           // Required: The name of the item (string, min length 1)
  "quantity": 2,            // Optional: The quantity of the item (number)
  "checked": false,         // Optional: Whether the item is checked (boolean)
  "note": "Low-fat variety" // Optional: Additional notes for the item (string)
}
```

HTTP responses:
| Code | Name              | Description |
|------|-------------------|-------------|
| 201  | Created           | List item created successfully |
| 403  | Forbidden         | User not authorized to add items to the list |
| 404  | Not Found         | List does not exist or not accessible in the user's household |
| 500  | Internal Server Error | An unexpected server error occurred |

### 6. Update a List Item
Description: This endpoint updates an existing item in a specific list, modifying only the provided fields.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
PUT /list/{list_id}/items/{item_id}
```

Request body example (JSON):
```jsonc
{                           // Example request body for updating a list item
  "name": "Updated Milk",   // Optional: The new name of the item (string, min length 1)
  "quantity": 3,            // Optional: The new quantity (number)
  "checked": true,          // Optional: Whether to mark the item as checked (boolean)
  "note": "Whole milk now"  // Optional: Updated notes (string)
}
```

HTTP responses:
| Code | Name              | Description |
|------|-------------------|-------------|
| 200  | OK                | List item updated successfully |
| 403  | Forbidden         | User not authorized to update the item |
| 404  | Not Found         | List or item does not exist or not accessible in the user's household |
| 500  | Internal Server Error | An unexpected server error occurred |

### 7. Delete a List Item
Description: This endpoint permanently deletes an item from a specific list.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
DELETE /list/{list_id}/items/{item_id}
```

No request body is needed, as the list and item IDs are provided in the URL path.

HTTP responses:
| Code | Name              | Description |
|------|-------------------|-------------|
| 204  | No Content        | List item deleted successfully |
| 403  | Forbidden         | User not authorized to delete the item |
| 404  | Not Found         | List or item does not exist or not accessible in the user's household |
| 500  | Internal Server Error | An unexpected server error occurred |

### 8. Search for List Items
Description: This endpoint searches for items within a specific list based on provided criteria, such as name or status.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /list/{list_id}/items/search
```

Request body example (JSON):
```jsonc
{                           // Example request body for searching list items
  "id": 789,                // Optional: Specific item ID to search for (integer)
  "name": "Milk",           // Optional: Item name to match (string)
  "checked": false,         // Optional: Filter by checked status (boolean)
  "quantity": 2             // Optional: Filter by quantity (number)
}
```

HTTP responses:
| Code | Name              | Description |
|------|-------------------|-------------|
| 200  | OK                | List items found and returned |
| 404  | Not Found         | List or item does not exist, or no items match the search |
| 403  | Forbidden         | User not authorized to access the list or items |
| 500  | Internal Server Error | An unexpected server error occurred |

## Error Handling
When using the Lists API, common errors include authentication issues, invalid input, and resource not found scenarios. Here are some troubleshooting steps:
- **403 Forbidden**: Ensure you are logged in and have a household selected. Verify that you are the author of the list or have necessary permissions.
- **404 Not Found**: Check that the list or item ID exists and is accessible within your household. Use the search endpoint to confirm availability.
- **400 Bad Request**: Validate input data against the schema, such as ensuring categories are provided as a list of strings. Review the request body for required fields and correct formats.
- **500 Internal Server Error**: This indicates a server-side issue. Retry the request after a short delay or contact support if the problem persists.
Always handle errors gracefully in your application by checking response codes and providing user-friendly messages.

## Tips and Tricks
- Use the search endpoints efficiently to filter lists or items by criteria like ID or title, reducing the need for multiple requests.
- When creating or updating lists, leverage optional fields like categories and descriptions to improve organization and retrieval.
- Ensure household selection is correct before making requests, as all operations are household-specific.
- For bulk operations, consider using search results to identify items before updating or deleting, but perform actions individually for better error handling.
- Test with minimal required fields first to understand default behaviors, then add optional parameters as needed.