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
This section summarizes key changes to the Tags API based on the last three commits that modified relevant files. Changes are listed in reverse chronological order, focusing on aspects that affect API usage.

- **August 03, 2025**:
  - Modified the paths for delete tag endpoints to include a trailing slash, such as `/reminders/{entity_id}/tags/{tag_id}/`. **Breaking Change:** This change may require updates to client requests to include the trailing slash, potentially causing failures if not addressed.
  - No other changes to endpoints, schemas, or behaviors in this commit.

- **July 11, 2025** (commit c260b70):
  - Updated documentation in the add tag function; no changes to API endpoints, request/response schemas, or user-facing behavior.

- **July 11, 2025** (commit d22a100):
  - Updated documentation in the add tag function; no changes to API endpoints, request/response schemas, or user-facing behavior.

## Overview
The Tags feature enables users to categorize and label various entities, such as reminders, tasks, lists, and events, to improve organization and searchability. Benefits include easier filtering of items, better data management, and enhanced productivity through custom labeling.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for managing tags. All endpoints operate on entities like reminders, tasks, lists, and events, with entity types specified in the path.

### 1. Add a tag to an entity
- **Description**: Adds a new or existing tag to a specified entity (e.g., reminder, task, list, or event) based on its type and ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /{entity_type}/{entity_id}/tags/
  ```
  Where `entity_type` can be "reminders", "tasks", "lists", or "events", and `entity_id` is the ID of the entity.
- **Request body example** (JSON required for tag creation):
  ```jsonc
  {
    "name": "work" // Required string, must not be empty; used to create or associate an existing tag
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the entity. |
  | 400  | Bad Request   | Invalid request, such as an empty tag name or tag already associated. |
  | 404  | Not Found     | Entity not found for the given type and ID. |

### 2. Remove a tag from an entity
- **Description**: Removes a specified tag from an entity (e.g., reminder, task, list, or event) and deletes the tag if it has no other associations.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /{entity_type}/{entity_id}/tags/{tag_id}/
  ```
  Where `entity_type` can be "reminders", "tasks", "lists", or "events", `entity_id` is the ID of the entity, and `tag_id` is the ID of the tag to remove.
- **Request body example**: No request body is needed, as the endpoint uses path parameters to identify the entity and tag.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed. |
  | 404  | Not Found     | Entity or tag not found, or tag not associated with the entity. |

### 3. Add a tag to a list item
- **Description**: Adds a new or existing tag to a specific item within a list, ensuring the item belongs to the specified list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /lists/{list_id}/items/{item_id}/tags/
  ```
  Where `list_id` is the ID of the list, and `item_id` is the ID of the list item.
- **Request body example** (JSON required for tag creation):
  ```jsonc
  {
    "name": "urgent" // Required string, must not be empty; used to create or associate an existing tag
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the list item. |
  | 400  | Bad Request   | Invalid request, such as an empty tag name or tag already associated. |
  | 404  | Not Found     | List item not found for the given list ID and item ID. |

### 4. Remove a tag from a list item
- **Description**: Removes a specified tag from a list item and deletes the tag if it has no other associations.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /lists/{list_id}/items/{item_id}/tags/{tag_id}/
  ```
  Where `list_id` is the ID of the list, `item_id` is the ID of the list item, and `tag_id` is the ID of the tag to remove.
- **Request body example**: No request body is needed, as the endpoint uses path parameters to identify the list item and tag.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed. |
  | 404  | Not Found     | List item or tag not found, or tag not associated with the list item. |

## Error Handling
Common errors when using the Tags endpoints include:
- **400 Bad Request**: Occurs if the tag name is empty or if the tag is already associated with the entity. Ensure the request body contains a valid, non-empty string for the tag name and verify that the tag is not already applied.
- **404 Not Found**: Happens when the specified entity or tag does not exist, or when the tag is not associated with the entity. Confirm that entity IDs and tag IDs are correct and that the entity belongs to the user's selected household.
- **Authentication Errors**: If authentication fails, check the [Security Guide](Endpoint-Guide-[Security]) for troubleshooting login and household selection issues. Always ensure the user is logged in and has a household context before making requests.

## Tips and Tricks
- Use consistent tag names across entities to maintain organization; for example, use "work" or "personal" for common categories.
- When adding tags, leverage the generic endpoints with entity types (e.g., "reminders") for flexibility, but use specific endpoints for list items when precision is needed.
- Handle potential 404 errors by first verifying entity existence through related endpoints (e.g., fetch a list or reminder before tagging).
- For bulk tagging operations, consider scripting multiple requests, but test with small batches to avoid rate limits or errors.
- Monitor response codes carefully; a 204 No Content on delete indicates success even without a response body, so check for it in client logic.