## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Add a tag to an entity](#add-a-tag-to-an-entity)
  - [2. Remove a tag from an entity](#remove-a-tag-from-an-entity)
  - [3. Add a tag to a list item](#add-a-tag-to-a-list-item)
  - [4. Remove a tag from a list item](#remove-a-tag-from-a-list-item)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Tags API based on the last three commits affecting related files, presented in reverse chronological order. Changes are described in terms of their impact on API usage, with breaking changes explicitly marked.

- **August 08, 2025**:
  - Updated CORS configuration and cookie security settings in the main API. This may require frontend adjustments for handling cross-origin requests and secure cookies in production environments, but it does not directly affect Tags endpoints.
- **August 03, 2025**:
  - **Breaking Change:** Modified the delete tag endpoints to include a trailing slash (e.g., changed from `/entity_type/entity_id/tags/tag_id` to `/entity_type/entity_id/tags/tag_id/`). Clients must update their API calls to include the trailing slash to avoid 404 errors.
  - Minor documentation updates in the Tag model; no functional changes or impact on API usage.

## Overview
The Tags API allows users to add and remove tags from various entities in the system, such as reminders, tasks, lists, and events. Tags help organize and categorize data, making it easier to filter and manage items within a household. This endpoint guide focuses on practical usage for adding and removing tags.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for managing tags. All endpoints require proper authentication and are designed for use within a household context.

### 1. Add a tag to an entity
- **Description**: Adds a new tag or associates an existing tag with a specified entity type and ID. Supported entity types include "reminders", "tasks", "lists", and "events".
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /{entity_type}/{entity_id}/tags/
  ```
- **Request body example** (JSON format with comments):
  ```jsonc
  {
    "name": "work_related"  // Required: The name of the tag to add. Must be a non-empty string.
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the entity. |
  | 400  | Bad Request   | Invalid request, such as an empty tag name or tag already associated with the entity. |
  | 404  | Not Found     | The specified entity type or ID was not found. |

### 2. Remove a tag from an entity
- **Description**: Removes a specified tag from an entity and deletes the tag if it is no longer associated with any other entities. Supported entity types include "reminders", "tasks", "lists", and "events".
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /{entity_type}/{entity_id}/tags/{tag_id}/
  ```
- **Request body**: No request body is needed, as the tag ID is provided in the path.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed from the entity. |
  | 404  | Not Found     | The tag or entity was not found, or the tag is not associated with the entity. |

### 3. Add a tag to a list item
- **Description**: Adds a new tag or associates an existing tag with a specific list item, ensuring the item belongs to the specified list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /lists/{list_id}/items/{item_id}/tags/
  ```
- **Request body example** (JSON format with comments):
  ```jsonc
  {
    "name": "urgent"  // Required: The name of the tag to add. Must be a non-empty string.
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the list item. |
  | 400  | Bad Request   | Invalid request, such as an empty tag name or tag already associated with the list item. |
  | 404  | Not Found     | The list or list item was not found. |

### 4. Remove a tag from a list item
- **Description**: Removes a specified tag from a list item and deletes the tag if it is no longer associated with any other entities.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /lists/{list_id}/items/{item_id}/tags/{tag_id}/
  ```
- **Request body**: No request body is needed, as the tag ID is provided in the path.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed from the list item. |
  | 404  | Not Found     | The tag, list, or list item was not found, or the tag is not associated with the list item. |

## Error Handling
When using the Tags API, common errors may occur due to invalid inputs or missing resources. Here are some typical issues and troubleshooting steps:
- **404 Not Found**: This error occurs if the entity or tag does not exist. Ensure the entity ID, tag ID, and entity type are correct and belong to the user's current household. Verify household selection before making requests.
- **400 Bad Request**: This can happen if the tag name is empty or if the tag is already associated with the entity. Always provide a valid, non-empty tag name and check for existing associations before adding a tag.
- **Authentication Errors**: If authentication fails, ensure the user is logged in and has a household selected. Refer to the [Security Guide](Endpoint-Guide-[Security]) for details on handling authentication issues.
- **General Troubleshooting**: For consistent errors, confirm that API paths include any required trailing slashes (e.g., for delete operations). Test requests with tools like curl or Postman to isolate issues.

## Tips and Tricks
- Use descriptive tag names to improve organization, such as "urgent" or "personal", to facilitate easy filtering in the frontend.
- Before adding a tag, check if it already exists to avoid unnecessary requests and potential 400 errors.
- Leverage the generic endpoints for efficiency when working with multiple entity types, reducing the need for specific paths.
- When removing tags, note that the tag may be deleted if no longer in use, which helps keep the system clean but could affect other entities—always verify tag associations first.
- For bulk operations, consider scripting or using frontend tools to handle multiple tag additions or removals efficiently.