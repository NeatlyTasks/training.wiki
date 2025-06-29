- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Add a tag to an entity](#1-add-a-tag-to-an-entity)
  - [2. Remove a tag from an entity](#2-remove-a-tag-from-an-entity)
  - [3. Add a tag to a list item](#3-add-a-tag-to-a-list-item)
  - [4. Remove a tag from a list item](#4-remove-a-tag-from-a-list-item)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Tags endpoint in the Neatly backend API allows users to manage tags for various entities, such as reminders, tasks, lists, and events. Tags help in categorizing and organizing items, making it easier to filter and search for specific content. This improves productivity and data management within the application. Note that all endpoints require authentication; refer to the [Authentication Guide] for details on how to authenticate requests.

## Endpoints

This section details the available endpoints for managing tags. Each endpoint is designed to handle specific operations on tags associated with different entities.

### 1. Add a tag to an entity

- **Description**: This endpoint adds a new tag or associates an existing tag with a specified entity. Supported entity types include reminders, tasks, lists, and events.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /{entity_type}/{entity_id}/tags/
  ```
- **Request body example**: The request body must include the tag name. The schema requires a string with a minimum length of 1 character.
  ```jsonc
  {
    "name": "work_related"  // Required: The name of the tag. Must be at least 1 character long.
  }
  ```
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag was successfully added to the entity. |
  | 400  | Bad Request   | Invalid input, such as an empty tag name or a tag already associated with the entity. |
  | 404  | Not Found     | The specified entity was not found. |

### 2. Remove a tag from an entity

- **Description**: This endpoint removes a specified tag from an entity and may delete the tag if it is no longer associated with any other entities. Supported entity types include reminders, tasks, lists, and events.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /{entity_type}/{entity_id}/tags/{tag_id}
  ```
- **Request body example**: No request body is needed as the tag ID and entity details are provided in the URL path.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag was successfully removed from the entity. |
  | 404  | Not Found     | The specified entity or tag was not found, or the tag is not associated with the entity. |

### 3. Add a tag to a list item

- **Description**: This endpoint adds a new tag or associates an existing tag with a specific list item. It ensures the list item belongs to the specified list and household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /lists/{list_id}/items/{item_id}/tags/
  ```
- **Request body example**: The request body must include the tag name. The schema requires a string with a minimum length of 1 character.
  ```jsonc
  {
    "name": "urgent"  // Required: The name of the tag. Must be at least 1 character long.
  }
  ```
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag was successfully added to the list item. |
  | 400  | Bad Request   | Invalid input, such as an empty tag name or a tag already associated with the list item. |
  | 404  | Not Found     | The specified list item was not found. |

### 4. Remove a tag from a list item

- **Description**: This endpoint removes a specified tag from a list item and may delete the tag if it is no longer associated with any other entities.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /lists/{list_id}/items/{item_id}/tags/{tag_id}
  ```
- **Request body example**: No request body is needed as the tag ID and list item details are provided in the URL path.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag was successfully removed from the list item. |
  | 404  | Not Found     | The specified list item or tag was not found, or the tag is not associated with the list item. |

## Error Handling

When using the Tags endpoints, you may encounter errors such as 400 Bad Request or 404 Not Found. A 400 error typically indicates invalid input, like an empty tag name or attempting to add a duplicate tag. A 404 error suggests that the specified entity or tag does not exist or is inaccessible. To troubleshoot, verify that you are authenticated and have a household selected, ensure all IDs are correct and valid, and check that the tag name meets the required constraints (e.g., at least one character). Reviewing the response details can provide specific error messages to guide corrections.

## Tips and Tricks

To make the most of the Tags endpoints, use descriptive and consistent tag names to facilitate easy searching and filtering. When removing tags, be aware that a tag may be permanently deleted if it has no other associations, so consider checking for dependencies first. For bulk operations, plan your API calls efficiently to minimize requests, and always test with valid data to avoid common errors. This approach can enhance organization and streamline your workflow within the Neatly application.