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

The Tags endpoint enables users to manage tags for various entities within their household, such as reminders, tasks, lists, and events. Tags provide a way to categorize and organize items, improving searchability and management efficiency.

For details on authentication, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for interacting with tags. All endpoints require proper authentication and operate within the context of a selected household.

### 1. Add a tag to an entity

- **Description**: Adds a new tag or associates an existing tag with a specified entity type and ID. Supported entity types include "reminders", "tasks", "lists", and "events".
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /api/tags/{entity_type}/{entity_id}/tags/
  ```
- **Request Body Example** (required for this endpoint):
  ```jsonc
  {
    "name": "work_related"  // Required. The name of the tag. Must be at least 1 character long.
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the entity. |
  | 400  | Bad Request   | Invalid input, such as an empty tag name or tag already associated. |
  | 404  | Not Found     | The specified entity type or ID was not found. |

### 2. Remove a tag from an entity

- **Description**: Removes a specified tag from an entity and deletes the tag if it is no longer associated with any other entities. Supported entity types include "reminders", "tasks", "lists", and "events".
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /api/tags/{entity_type}/{entity_id}/tags/{tag_id}
  ```
- **Request Body**: No request body is needed, as all required information is provided in the path parameters.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed from the entity. |
  | 404  | Not Found     | The entity, tag, or association was not found. |

### 3. Add a tag to a list item

- **Description**: Adds a new tag or associates an existing tag with a specific list item, ensuring the item belongs to the specified list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /api/tags/lists/{list_id}/items/{item_id}/tags/
  ```
- **Request Body Example** (required for this endpoint):
  ```jsonc
  {
    "name": "urgent"  // Required. The name of the tag. Must be at least 1 character long.
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the list item. |
  | 400  | Bad Request   | Invalid input, such as an empty tag name or tag already associated. |
  | 404  | Not Found     | The list or list item was not found. |

### 4. Remove a tag from a list item

- **Description**: Removes a specified tag from a list item and deletes the tag if it is no longer associated with any other entities.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /api/tags/lists/{list_id}/items/{item_id}/tags/{tag_id}
  ```
- **Request Body**: No request body is needed, as all required information is provided in the path parameters.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed from the list item. |
  | 404  | Not Found     | The list item, tag, or association was not found. |

## Error Handling

When using the Tags endpoints, common errors may occur due to invalid input or missing resources. For instance, a 400 Bad Request error typically indicates issues like an empty tag name or attempting to add a duplicate tag. A 404 Not Found error suggests that the specified entity, tag, or association does not exist or is inaccessible within the current household.

To troubleshoot:
- Verify that the entity type is one of the supported values (e.g., "reminders", "tasks", "lists", "events").
- Ensure all IDs (entity, tag, list) are correct and belong to the user's selected household.
- Check the request body for required fields and constraints, such as the minimum length for tag names.
- Review authentication status to confirm the user is logged in and a household is selected.

## Tips and Tricks

- Use consistent tag names across entities to maintain organization, such as categorizing tasks and reminders with tags like "work" or "personal".
- When working with multiple entity types, refer to the entity type enumeration (e.g., "reminders", "tasks") to ensure compatibility.
- For list items, always use the specific endpoints to avoid errors related to nested resources.
- Consider fetching tag details separately if needed, as the add and remove operations focus on association rather than retrieval.
- Best practice is to handle errors gracefully in your application, providing user-friendly messages based on the HTTP response codes.