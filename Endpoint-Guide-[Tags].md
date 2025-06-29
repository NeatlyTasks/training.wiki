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
Tags in the Neatly backend API allow users to categorize and organize various entities, such as reminders, tasks, lists, and events. This feature enhances item management by enabling quick filtering and searching, improving overall productivity and user experience.

For details on authentication, see the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for managing tags. Each endpoint supports operations on specific entities within the Neatly system.

### 1. Add a tag to an entity
- **Description**: Adds a new tag or associates an existing tag with a specified entity type and ID. Supported entity types include "reminders", "tasks", "lists", and "events".
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /api/{entity_type}/{entity_id}/tags/
  ```
- **Request Body Example**: A JSON object is required for creating or associating a tag. The example below uses the TagCreate schema.
  ```jsonc
  {
    "name": "work" // Required. The name of the tag. Must be at least 1 character long.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the entity. |
  | 400  | Bad Request   | Invalid input, such as an empty tag name or the tag already associated with the entity. |
  | 404  | Not Found     | The specified entity type or ID does not exist. |

### 2. Remove a tag from an entity
- **Description**: Removes a specified tag from an entity and deletes the tag if it is no longer associated with any other entities. Supported entity types include "reminders", "tasks", "lists", and "events".
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /api/{entity_type}/{entity_id}/tags/{tag_id}
  ```
- **Request Body**: No request body is needed, as the endpoint uses path parameters to identify the entity and tag.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed from the entity. |
  | 404  | Not Found     | The specified entity, tag, or association does not exist. |

### 3. Add a tag to a list item
- **Description**: Adds a new tag or associates an existing tag with a specific list item, identified by the list ID and item ID. This endpoint is tailored for list items, which are nested under lists.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /api/lists/{list_id}/items/{item_id}/tags/
  ```
- **Request Body Example**: A JSON object is required for creating or associating a tag. The example below uses the TagCreate schema.
  ```jsonc
  {
    "name": "urgent" // Required. The name of the tag. Must be at least 1 character long.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the list item. |
  | 400  | Bad Request   | Invalid input, such as an empty tag name or the tag already associated with the list item. |
  | 404  | Not Found     | The specified list or list item does not exist. |

### 4. Remove a tag from a list item
- **Description**: Removes a specified tag from a list item and deletes the tag if it is no longer associated with any other entities. The list item is identified by the list ID and item ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /api/lists/{list_id}/items/{item_id}/tags/{tag_id}
  ```
- **Request Body**: No request body is needed, as the endpoint uses path parameters to identify the list item and tag.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed from the list item. |
  | 404  | Not Found     | The specified list item, tag, or association does not exist. |

## Error Handling
When using the Tags endpoints, common errors may occur due to invalid input or missing resources. For instance:
- A 400 Bad Request error typically indicates issues like an empty tag name or attempting to add a duplicate tag. To troubleshoot, verify that the tag name meets the minimum length requirement and check for existing associations.
- A 404 Not Found error suggests that the specified entity, tag, or household association does not exist. Ensure the entity ID, tag ID, and household context are correct, and confirm that the user has access to the relevant household.
Always review the error response details for specific messages that can guide debugging. Proper authentication and valid input are essential to avoid these issues.

## Tips and Tricks
- Use descriptive and consistent tag names to improve organization and searchability across entities.
- Before adding a tag, consider checking for existing tags to avoid duplicates and reduce unnecessary API calls.
- Leverage the generic endpoints for efficiency when working with entity types like reminders or tasks, reserving specific endpoints for nested resources like list items.
- When building applications, handle responses asynchronously to enhance user experience, especially for operations that may involve multiple entities.