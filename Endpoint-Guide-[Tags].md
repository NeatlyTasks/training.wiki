- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Add a tag to an entity](#1-add-a-tag-to-an-entity)
  - [2. Remove a tag from an entity](#2-remove-a-tag-from-an-entity)
  - [3. Add a tag to a list item](#3-add-a-tag-to-a-list-item)
  - [4. Remove a tag from a list item](#4-remove-a-tag-from-a-list-item)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Tags endpoint allows users to manage tags for various entities in the Neatly backend API, such as reminders, tasks, lists, events, and list items. Tags provide a way to categorize and organize items, making it easier to filter and search content. This can improve productivity by enabling quick identification of related items.

All endpoints require authentication. For details on authentication, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for managing tags. Each endpoint is designed to handle specific operations on tags associated with different entities.

### 1. Add a tag to an entity

Description: Adds a new tag or associates an existing tag with a specified entity. Supported entity types include reminders, tasks, lists, and events.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /{entity_type}/{entity_id}/tags/
```

- `{entity_type}`: Must be one of "reminders", "tasks", "lists", or "events".
- `{entity_id}`: The ID of the entity to which the tag is being added.

Request body example:
```jsonc
{
  "name": "work"  // Required, string with a minimum length of 1 character
}
```

HTTP responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 201  | Created       | Tag successfully added to the entity. |
| 400  | Bad Request   | Invalid input, such as an empty tag name or the tag is already associated with the entity. |
| 404  | Not Found     | The specified entity was not found. |

### 2. Remove a tag from an entity

Description: Removes a specified tag from an entity and deletes the tag if it is no longer associated with any other entities. Supported entity types include reminders, tasks, lists, and events.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
DELETE /{entity_type}/{entity_id}/tags/{tag_id}
```

- `{entity_type}`: Must be one of "reminders", "tasks", "lists", or "events".
- `{entity_id}`: The ID of the entity from which the tag is being removed.
- `{tag_id}`: The ID of the tag to remove.

No request body is needed as the tag ID and entity details are provided in the URL path.

HTTP responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 204  | No Content    | Tag successfully removed from the entity. |
| 404  | Not Found     | The tag was not found, not associated with the entity, or the entity was not found. |

### 3. Add a tag to a list item

Description: Adds a new tag or associates an existing tag with a specific list item, ensuring it belongs to the specified list.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
POST /lists/{list_id}/items/{item_id}/tags/
```

- `{list_id}`: The ID of the list containing the item.
- `{item_id}`: The ID of the list item to which the tag is being added.

Request body example:
```jsonc
{
  "name": "urgent"  // Required, string with a minimum length of 1 character
}
```

HTTP responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 201  | Created       | Tag successfully added to the list item. |
| 400  | Bad Request   | Invalid input, such as an empty tag name or the tag is already associated with the list item. |
| 404  | Not Found     | The list item was not found. |

### 4. Remove a tag from a list item

Description: Removes a specified tag from a list item and deletes the tag if it is no longer associated with any other entities.

Authentication: Requires the user to be logged in and have a household selected.

HTTP method and path:
```http
DELETE /lists/{list_id}/items/{item_id}/tags/{tag_id}
```

- `{list_id}`: The ID of the list containing the item.
- `{item_id}`: The ID of the list item from which the tag is being removed.
- `{tag_id}`: The ID of the tag to remove.

No request body is needed as the tag ID and list item details are provided in the URL path.

HTTP responses:

| Code | Name          | Description |
|------|---------------|-------------|
| 204  | No Content    | Tag successfully removed from the list item. |
| 404  | Not Found     | The tag was not found, not associated with the list item, or the list item was not found. |

## Error Handling

Common errors when using the Tags endpoints include authentication issues, invalid input, and resource not found errors. Here are some typical scenarios and troubleshooting steps:

- **400 Bad Request**: This occurs if the tag name is empty or if the tag is already associated with the entity. Ensure the tag name meets the minimum length requirement (at least 1 character) and check for existing associations before adding a tag.
  
- **404 Not Found**: This happens if the entity, list item, or tag does not exist, or if a tag is not associated with the specified entity. Verify that all IDs are correct and that the resources belong to the user's selected household. You can cross-check IDs using other API endpoints that retrieve entity details.

- **Authentication Errors**: If you encounter 401 Unauthorized or similar, ensure you are logged in and have a household selected. Refer to the [Security Guide](Endpoint-Guide-[Security]) for authentication troubleshooting.

Always review the response details for specific error messages, which provide clues for resolution.

## Tips and Tricks

- Use descriptive and consistent tag names (e.g., "work", "personal") to maintain organization across entities.
- Before adding or removing tags, confirm entity IDs through retrieval endpoints to avoid unnecessary 404 errors.
- Leverage tags for filtering in your application; for example, use them to group related tasks or reminders for efficient management.
- If you frequently work with tags, consider implementing client-side caching of tag IDs to reduce the need for repeated lookups.