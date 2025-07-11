## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Add Tag to Entity (Generic)](#1-add-tag-to-entity-generic)
  - [2. Remove Tag from Entity (Generic)](#2-remove-tag-from-entity-generic)
  - [3. Add Tag to List Item](#3-add-tag-to-list-item)
  - [4. Remove Tag from List Item](#4-remove-tag-from-list-item)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
No recent changes to the `Tags` API in the last 3 commits.

## Overview
The Tags endpoint enables users to associate and manage tags with various entities in their household, such as reminders, tasks, lists, and events. Tags facilitate organization by allowing users to categorize items for easier searching and filtering. For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Add Tag to Entity (Generic)
- **Description**: Adds a new tag or associates an existing tag with a specified entity type (e.g., reminders, tasks, lists, events) and entity ID. The entity type must be one of the supported types: "reminders", "tasks", "lists", or "events".
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /{entity_type}/{entity_id}/tags/
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "name": "work_related" // Required, string with minimum length of 1
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the entity |
  | 400  | Bad Request   | Invalid request, such as empty tag name or tag already associated |
  | 404  | Not Found     | Entity not found for the given type and ID |

### 2. Remove Tag from Entity (Generic)
- **Description**: Removes a specified tag from an entity by its type (e.g., reminders, tasks, lists, events) and entity ID. If the tag has no other associations, it may be deleted.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /{entity_type}/{entity_id}/tags/{tag_id}
  ```
- **Request Body Example**: No request body is needed, as the tag ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed from the entity |
  | 404  | Not Found     | Entity or tag not found, or tag not associated with the entity |

### 3. Add Tag to List Item
- **Description**: Adds a new tag or associates an existing tag with a specific list item, identified by the list ID and item ID. This endpoint is tailored for list items and ensures the item belongs to the specified list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /lists/{list_id}/items/{item_id}/tags/
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "name": "urgent" // Required, string with minimum length of 1
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the list item |
  | 400  | Bad Request   | Invalid request, such as empty tag name or tag already associated |
  | 404  | Not Found     | List item not found for the given list ID and item ID |

### 4. Remove Tag from List Item
- **Description**: Removes a specified tag from a list item by its list ID, item ID, and tag ID. If the tag has no other associations, it may be deleted.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /lists/{list_id}/items/{item_id}/tags/{tag_id}
  ```
- **Request Body Example**: No request body is needed, as the tag ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed from the list item |
  | 404  | Not Found     | List item or tag not found, or tag not associated with the list item |

## Error Handling
- **400 Bad Request**: Occurs if the tag name is invalid (e.g., empty or too short). Ensure the tag name meets the minimum length requirement of 1 character and check for any existing associations before attempting to add a tag.
- **404 Not Found**: Happens when the specified entity, list item, or tag does not exist or is not accessible within the user's household. Verify entity IDs and types are correct, and confirm the user has selected a household.
- **General Troubleshooting**: Always include authentication headers and ensure the household is selected. If errors persist, review the response details for specific messages and cross-check entity existence using other API endpoints if available.

## Tips and Tricks
- Use descriptive and consistent tag names to improve organization and searchability across entities.
- Before adding or removing tags, confirm entity IDs through related endpoints to avoid 404 errors.
- Leverage tags for categorization to enhance filtering in applications, such as grouping tasks by priority or status.
- Consider the household context; tags are household-specific, so ensure users are operating within the correct household to prevent access issues.