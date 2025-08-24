## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Add a tag to an entity](#1-add-a-tag-to-an-entity)
  - [2. Remove a tag from an entity](#2-remove-a-tag-from-an-entity)
  - [3. Add a tag to a list item](#3-add-a-tag-to-a-list-item)
  - [4. Remove a tag from a list item](#4-remove-a-tag-from-a-list-item)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Tags API and schema based on the last three commits that modified relevant files. Changes are presented in reverse chronological order, focusing on impacts to API usage.

- **August 03, 2025**: 
  - **Breaking Change:** Updated delete endpoint paths to include a trailing slash (e.g., changed from `/{entity_type}/{entity_id}/tags/{tag_id}` to `/{entity_type}/{entity_id}/tags/{tag_id}/`). Clients must update their requests to avoid 404 errors.
- **July 11, 2025**: 
  - No user-facing changes; minor documentation updates in multiple commits.
- **July 11, 2025**: 
  - No user-facing changes; minor documentation updates.

## Overview
The Tags feature allows users to categorize and label various entities, such as reminders, tasks, lists, and events, within their household. This enhances organization by enabling quick filtering and grouping of related items, improving productivity and searchability.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for managing tags. All endpoints operate on entities like reminders, tasks, lists, and events, with specific handling for list items.

### 1. Add a tag to an entity
- **Description**: Adds a new tag or associates an existing tag with a specified entity type and ID (e.g., reminders, tasks, lists, events).
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /{entity_type}/{entity_id}/tags/
  ```
  Where `entity_type` can be "reminders", "tasks", "lists", or "events", and `entity_id` is the ID of the entity.
- **Request Body Example** (JSON required for tag creation):
  ```jsonc
  {
    "name": "work_related" // Required: The name of the tag. Must be a non-empty string with no leading/trailing whitespace.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag added successfully. |
  | 400  | Bad Request   | Invalid request, such as empty tag name or tag already associated. |
  | 404  | Not Found     | Entity not found for the given type and ID. |

### 2. Remove a tag from an entity
- **Description**: Removes a specified tag from an entity and deletes the tag if it has no other associations.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /{entity_type}/{entity_id}/tags/{tag_id}/
  ```
  Where `entity_type` can be "reminders", "tasks", "lists", or "events", `entity_id` is the ID of the entity, and `tag_id` is the ID of the tag to remove.
- **Request Body**: No JSON body required, as the endpoint uses path parameters.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag removed successfully. |
  | 404  | Not Found     | Entity or tag not found, or tag not associated with the entity. |

### 3. Add a tag to a list item
- **Description**: Adds a new tag or associates an existing tag with a specific list item, ensuring it belongs to the specified list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /lists/{list_id}/items/{item_id}/tags/
  ```
  Where `list_id` is the ID of the list, and `item_id` is the ID of the list item.
- **Request Body Example** (JSON required for tag creation):
  ```jsonc
  {
    "name": "urgent" // Required: The name of the tag. Must be a non-empty string with no leading/trailing whitespace.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag added successfully. |
  | 400  | Bad Request   | Invalid tag name or tag already associated. |
  | 404  | Not Found     | List item not found for the given list ID. |

### 4. Remove a tag from a list item
- **Description**: Removes a specified tag from a list item and deletes the tag if it has no other associations.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /lists/{list_id}/items/{item_id}/tags/{tag_id}/
  ```
  Where `list_id` is the ID of the list, `item_id` is the ID of the list item, and `tag_id` is the ID of the tag to remove.
- **Request Body**: No JSON body required, as the endpoint uses path parameters.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag removed successfully. |
  | 404  | Not Found     | List item or tag not found, or tag not associated with the list item. |

## Error Handling
Common errors when using the Tags endpoints include:
- **400 Bad Request**: Occurs if the tag name is empty or invalid, or if the tag is already associated with the entity. Ensure the tag name is provided and check for existing associations before adding.
- **404 Not Found**: Happens if the entity or tag does not exist, or if the tag is not associated with the entity. Verify entity IDs and tag IDs are correct and belong to the user's household.
- **Authentication Errors**: If not logged in or no household selected, refer to the [Security Guide](Endpoint-Guide-[Security]) for troubleshooting authentication issues.

## Tips and Tricks
- Use descriptive and consistent tag names to improve searchability and avoid duplicates.
- Before adding a tag, check if it already exists to prevent unnecessary requests.
- Leverage the household context to ensure tags are applied only to relevant entities within the same household.
- When removing tags, confirm the tag ID to avoid 404 errors, and note that tags may be deleted if no longer associated with any entities.