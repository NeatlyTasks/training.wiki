## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Add Tag to General Entity](#1-add-tag-to-general-entity)
  - [2. Remove Tag from General Entity](#2-remove-tag-from-general-entity)
  - [3. Add Tag to List Item](#3-add-tag-to-list-item)
  - [4. Remove Tag from List Item](#4-remove-tag-from-list-item)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Tags API based on the last three commits that modified the relevant API and schema files. Changes are presented in reverse chronological order, focusing on aspects that may affect API usage.

- **August 03, 2025**:
  - Added trailing slashes to delete endpoint paths. **Breaking Change:** Clients must update their requests to include the trailing slash, as the previous paths without slashes will no longer work.
- **July 11, 2025**:
  - Minor documentation updates in the add tag function, with no changes to API behavior or schemas.

## Overview
The Tags endpoint allows users to manage tags for various entities in the Neatly backend API. Tags are used to categorize and label items such as reminders, tasks, lists, events, and list items, enabling better organization and filtering of data. This feature helps users quickly identify and group related content, improving efficiency in managing household activities.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with tags. All endpoints require proper authentication to ensure data security and context within a household.

### 1. Add Tag to General Entity
- **Description**: Adds a new tag or associates an existing tag with a general entity (e.g., reminders, tasks, lists, events) based on the entity type and ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /{entity_type}/{entity_id}/tags/
  ```
  Where `entity_type` can be "reminders", "tasks", "lists", or "events", and `entity_id` is the ID of the specific entity.
- **Request Body Example** (JSON format with comments):
  ```jsonc
  {
    "name": "work_related"  // Required: The name of the tag to add or associate. Must be a non-empty string.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag was successfully added or associated with the entity. |
  | 400  | Bad Request   | Invalid request, such as an empty tag name or tag already associated. |
  | 404  | Not Found     | The specified entity was not found. |
  | 401  | Unauthorized  | Authentication failed or user is not logged in. |

### 2. Remove Tag from General Entity
- **Description**: Removes a tag from a general entity (e.g., reminders, tasks, lists, events) and deletes the tag if it has no other associations.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /{entity_type}/{entity_id}/tags/{tag_id}/
  ```
  Where `entity_type` can be "reminders", "tasks", "lists", or "events", `entity_id` is the ID of the specific entity, and `tag_id` is the ID of the tag to remove.
- **Request Body Example**: No request body is needed, as the tag ID is specified in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag was successfully removed. |
  | 404  | Not Found     | The tag or entity was not found, or the tag is not associated with the entity. |
  | 401  | Unauthorized  | Authentication failed or user is not logged in. |

### 3. Add Tag to List Item
- **Description**: Adds a new tag or associates an existing tag with a specific list item, ensuring it belongs to the specified list and household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /lists/{list_id}/items/{item_id}/tags/
  ```
  Where `list_id` is the ID of the list, and `item_id` is the ID of the list item.
- **Request Body Example** (JSON format with comments):
  ```jsonc
  {
    "name": "urgent"  // Required: The name of the tag to add or associate. Must be a non-empty string.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag was successfully added or associated with the list item. |
  | 400  | Bad Request   | Invalid request, such as an empty tag name or tag already associated. |
  | 404  | Not Found     | The list item was not found. |
  | 401  | Unauthorized  | Authentication failed or user is not logged in. |

### 4. Remove Tag from List Item
- **Description**: Removes a tag from a specific list item and deletes the tag if it has no other associations.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /lists/{list_id}/items/{item_id}/tags/{tag_id}/
  ```
  Where `list_id` is the ID of the list, `item_id` is the ID of the list item, and `tag_id` is the ID of the tag to remove.
- **Request Body Example**: No request body is needed, as the tag ID is specified in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag was successfully removed. |
  | 404  | Not Found     | The tag, list, or list item was not found, or the tag is not associated with the list item. |
  | 401  | Unauthorized  | Authentication failed or user is not logged in. |

## Error Handling
When using the Tags endpoints, users may encounter various errors. Here are common issues and troubleshooting steps:
- **404 Not Found**: This occurs if the specified entity or tag does not exist. Ensure the entity ID and type are correct, and verify that the entity belongs to the user's current household.
- **400 Bad Request**: Typically caused by invalid input, such as an empty tag name. Always provide a non-empty string for the tag name in requests, and check for any constraints in the request body.
- **401 Unauthorized**: Indicates authentication issues. Confirm that the user is logged in and has a household selected; refer to the Security Guide for authentication troubleshooting.
- **General Network Errors**: If requests fail due to connectivity, check the API base URL and ensure the client is handling redirects or trailing slashes correctly in paths.

## Tips and Tricks
- Use descriptive and consistent tag names to improve organization and avoid duplicates.
- Before adding a tag, consider checking if it already exists by querying other endpoints or reviewing household data to prevent unnecessary creations.
- Leverage the entity type parameter in general endpoints to handle multiple entity types efficiently in a single client implementation.
- When removing tags, note that the tag may be deleted if not associated with other entities, which can help clean up unused tags automatically.
- Test endpoints with valid household context to avoid authentication errors during development.