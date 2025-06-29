## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Add a tag to an entity](#1-add-a-tag-to-an-entity)
  - [2. Remove a tag from an entity](#2-remove-a-tag-from-an-entity)
  - [3. Add a tag to a list item](#3-add-a-tag-to-a-list-item)
  - [4. Remove a tag from a list item](#4-remove-a-tag-from-a-list-item)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Tags endpoint allows users to manage tags for various entities in the Neatly backend API, such as reminders, tasks, lists, and events. Tags help organize and categorize items, making it easier to filter and search for specific content within a household. This feature enhances productivity by enabling users to apply custom labels to their data.

For authentication details, see the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for managing tags. Each endpoint is designed to handle specific operations on tags associated with different entities.

### 1. Add a tag to an entity
- **Description**: This endpoint adds a new tag or associates an existing tag with a specified entity, such as a reminder, task, list, or event. The entity type must be one of the supported values: "reminders", "tasks", "lists", or "events".
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /api/{entity_type}/{entity_id}/tags/
  ```
- **Request body**: The request body contains the tag details. Here is an example:
  ```jsonc
  {
    "name": "work"  // Required. The name of the tag. Must be at least 1 character long.
  }
  ```
- **Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the entity. |
  | 400  | Bad Request   | Invalid input, such as an empty tag name or the tag already associated with the entity. |
  | 404  | Not Found     | The specified entity was not found. |

### 2. Remove a tag from an entity
- **Description**: This endpoint removes a tag from a specified entity and optionally deletes the tag if it is no longer associated with any other entities. Supported entity types include "reminders", "tasks", "lists", or "events".
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /api/{entity_type}/{entity_id}/tags/{tag_id}
  ```
- **Request body**: No request body is needed for this endpoint, as the tag ID is provided in the path.
- **Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed from the entity. |
  | 404  | Not Found     | The tag or entity was not found, or the tag is not associated with the entity. |

### 3. Add a tag to a list item
- **Description**: This endpoint adds a new tag or associates an existing tag with a specific list item. It ensures the list item belongs to the specified list and household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /api/lists/{list_id}/items/{item_id}/tags/
  ```
- **Request body**: The request body contains the tag details. Here is an example:
  ```jsonc
  {
    "name": "urgent"  // Required. The name of the tag. Must be at least 1 character long.
  }
  ```
- **Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the list item. |
  | 400  | Bad Request   | Invalid input, such as an empty tag name or the tag already associated with the list item. |
  | 404  | Not Found     | The list item was not found. |

### 4. Remove a tag from a list item
- **Description**: This endpoint removes a tag from a specific list item and optionally deletes the tag if it is no longer associated with any other entities.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /api/lists/{list_id}/items/{item_id}/tags/{tag_id}
  ```
- **Request body**: No request body is needed for this endpoint, as the tag ID and item ID are provided in the path.
- **Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed from the list item. |
  | 404  | Not Found     | The tag or list item was not found, or the tag is not associated with the list item. |

## Error Handling
When using the Tags endpoints, common errors may occur due to invalid input or missing resources. For example:
- A 400 Bad Request error typically indicates issues with the request data, such as an empty tag name. To troubleshoot, verify that all required fields are provided and meet the specified constraints (e.g., minimum length for tag names).
- A 404 Not Found error suggests that the entity or tag does not exist or is inaccessible. Ensure that the entity ID, tag ID, and entity type are correct, and confirm that the user has access to the household containing the entity.
- Always check the response body for detailed error messages, which provide specific reasons for the failure. If persistent issues arise, review authentication status and ensure the household is properly selected.

## Tips and Tricks
- Use descriptive and consistent tag names to improve organization and searchability across entities.
- Avoid creating duplicate tags by checking existing tags before adding new ones, which can help reduce clutter.
- Leverage tags for filtering in other parts of the application; for instance, apply tags to group related tasks or reminders for easier management.
- When removing tags, consider the impact on other entities, as a tag may be deleted if it has no remaining associations, potentially affecting data consistency.