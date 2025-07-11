## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Add Tag to an Entity](#1-add-tag-to-an-entity)
  - [2. Remove Tag from an Entity](#2-remove-tag-from-an-entity)
  - [3. Add Tag to a List Item](#3-add-tag-to-a-list-item)
  - [4. Remove Tag from a List Item](#4-remove-tag-from-a-list-item)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
No recent changes to the `Tags` API in the last 5 commits.

## Overview
The Tags endpoint allows users to manage tags for various entities in the Neatly backend API, such as reminders, tasks, lists, and events. Tags help in organizing and categorizing items, making it easier to filter and search content. This feature enhances user productivity by enabling quick identification and grouping of related items.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Add Tag to an Entity
- **Description**: Adds a new tag or associates an existing tag with a specified entity type and ID, such as a reminder or task.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /{entity_type}/{entity_id}/tags/
  ```
  Where `entity_type` can be "reminders", "tasks", "lists", or "events", and `entity_id` is the ID of the entity.
- **Request Body Example**:
  ```jsonc
  {
    "name": "work_related"  // Required: The name of the tag, must be at least 1 character long
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added or associated |
  | 400  | Bad Request   | Invalid request, such as empty tag name or tag already associated |
  | 404  | Not Found     | Entity not found |
  | 401  | Unauthorized  | Authentication failed |

### 2. Remove Tag from an Entity
- **Description**: Removes a specified tag from an entity and deletes the tag if it has no other associations.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /{entity_type}/{entity_id}/tags/{tag_id}
  ```
  Where `entity_type` can be "reminders", "tasks", "lists", or "events", `entity_id` is the ID of the entity, and `tag_id` is the ID of the tag to remove. No request body is needed as the tag ID is part of the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed |
  | 404  | Not Found     | Entity or tag not found, or tag not associated with the entity |
  | 401  | Unauthorized  | Authentication failed |

### 3. Add Tag to a List Item
- **Description**: Adds a new tag or associates an existing tag with a specific list item, ensuring it belongs to the specified list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /lists/{list_id}/items/{item_id}/tags/
  ```
  Where `list_id` is the ID of the list, and `item_id` is the ID of the list item.
- **Request Body Example**:
  ```jsonc
  {
    "name": "urgent"  // Required: The name of the tag, must be at least 1 character long
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added or associated |
  | 400  | Bad Request   | Invalid request, such as empty tag name or tag already associated |
  | 404  | Not Found     | List item not found |
  | 401  | Unauthorized  | Authentication failed |

### 4. Remove Tag from a List Item
- **Description**: Removes a specified tag from a list item and deletes the tag if it has no other associations.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /lists/{list_id}/items/{item_id}/tags/{tag_id}
  ```
  Where `list_id` is the ID of the list, `item_id` is the ID of the list item, and `tag_id` is the ID of the tag to remove. No request body is needed as the tag ID is part of the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed |
  | 404  | Not Found     | List item or tag not found, or tag not associated with the list item |
  | 401  | Unauthorized  | Authentication failed |

## Error Handling
- **404 Not Found**: Occurs if the specified entity, list item, or tag does not exist. Check that the entity type, ID, or tag ID is correct and belongs to the user's household.
- **400 Bad Request**: Happens when the tag name is empty or the tag is already associated with the entity. Ensure the tag name meets the minimum length requirement and verify that the tag isn't duplicated.
- **401 Unauthorized**: Indicates authentication failure. Verify that the user is logged in and has a household selected, as per the security guide.
- **General Troubleshooting**: For persistent errors, confirm that all IDs are valid integers and that the entity type is one of the supported values (e.g., "reminders", "tasks"). Review API responses for detailed error messages to identify the issue.

## Tips and Tricks
- Use descriptive and consistent tag names to improve organization and searchability across entities.
- Leverage tags for filtering in applications; for example, query entities by tag to group related items efficiently.
- Avoid over-tagging to prevent clutter; aim for a balanced use of tags to maintain clarity.
- When adding or removing tags, ensure the entity ID and type are accurate to minimize 404 errors.
- Consider the household context; tags are household-specific, so operations are scoped to the selected household.