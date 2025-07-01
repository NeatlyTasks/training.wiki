## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Add a Tag to an Entity](#1-add-a-tag-to-an-entity)
  - [2. Remove a Tag from an Entity](#2-remove-a-tag-from-an-entity)
  - [3. Add a Tag to a List Item](#3-add-a-tag-to-a-list-item)
  - [4. Remove a Tag from a List Item](#4-remove-a-tag-from-a-list-item)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Tags endpoint allows users to manage tags for various entities in the Neatly backend API, such as reminders, tasks, lists, and events. Tags help in organizing and categorizing items, making it easier to search, filter, and group related content. This feature enhances productivity by enabling quick identification and management of associated items.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for managing tags. Each endpoint is designed to handle specific operations on tags associated with different entities.

### 1. Add a Tag to an Entity
- **Description**: Adds a new tag or associates an existing tag with a specified entity, such as a reminder, task, list, or event. The entity type must be provided in the path.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /{entity_type}/{entity_id}/tags/
  ```
  The `entity_type` can be one of: "reminders", "tasks", "lists", "events". The `entity_id` is the unique identifier of the entity.
- **Request Body**: The request body is required and should contain the tag details. Below is an example in JSON format:
  ```jsonc
  {
    "name": "work_related"  // Required string, minimum length 1
  }
  ```
- **Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the entity. |
  | 400  | Bad Request   | Invalid input, such as an empty tag name or the tag is already associated with the entity. |
  | 404  | Not Found     | The specified entity was not found. |

### 2. Remove a Tag from an Entity
- **Description**: Removes a specified tag from an entity and deletes the tag if it is no longer associated with any other entities. This applies to entities like reminders, tasks, lists, or events.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /{entity_type}/{entity_id}/tags/{tag_id}
  ```
  The `entity_type` can be one of: "reminders", "tasks", "lists", "events". The `entity_id` is the unique identifier of the entity, and `tag_id` is the identifier of the tag to remove.
- **Request Body**: No request body is needed, as all required information is provided in the URL path.
- **Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed from the entity. |
  | 404  | Not Found     | The specified entity or tag was not found, or the tag is not associated with the entity. |

### 3. Add a Tag to a List Item
- **Description**: Adds a new tag or associates an existing tag with a specific item within a list. This endpoint ensures the list item belongs to the specified list and household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /lists/{list_id}/items/{item_id}/tags/
  ```
  The `list_id` is the unique identifier of the list, and `item_id` is the unique identifier of the list item.
- **Request Body**: The request body is required and should contain the tag details. Below is an example in JSON format:
  ```jsonc
  {
    "name": "urgent"  // Required string, minimum length 1
  }
  ```
- **Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Tag successfully added to the list item. |
  | 400  | Bad Request   | Invalid input, such as an empty tag name or the tag is already associated with the list item. |
  | 404  | Not Found     | The specified list item was not found. |

### 4. Remove a Tag from a List Item
- **Description**: Removes a specified tag from a list item and deletes the tag if it is no longer associated with any other entities.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /lists/{list_id}/items/{item_id}/tags/{tag_id}
  ```
  The `list_id` is the unique identifier of the list, `item_id` is the unique identifier of the list item, and `tag_id` is the identifier of the tag to remove.
- **Request Body**: No request body is needed, as all required information is provided in the URL path.
- **Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Tag successfully removed from the list item. |
  | 404  | Not Found     | The specified list item or tag was not found, or the tag is not associated with the list item. |

## Error Handling
Common errors when using the Tags endpoints include authentication failures, invalid inputs, and resource not found issues. For authentication-related errors (e.g., 401 Unauthorized), ensure you are logged in and have a household selected, as detailed in the [Security Guide](Endpoint-Guide-[Security]). For other errors:
- **400 Bad Request**: Check that the tag name is not empty and meets the minimum length requirement. Also, verify that the tag is not already associated with the entity.
- **404 Not Found**: Confirm that the entity or tag exists and that you are accessing it within the correct household. Use the correct entity type and IDs.
- **Troubleshooting Steps**: Always validate your request data before sending; use API testing tools to inspect responses; and ensure that the entity_type parameter matches one of the supported values ("reminders", "tasks", "lists", "events").

## Tips and Tricks
- Use descriptive and consistent tag names to improve organization and searchability across entities.
- When working with multiple entity types, familiarize yourself with the supported types to avoid errors in the entity_type parameter.
- Consider batch operations if needed, but note that this API does not currently support bulk tag additions or removals; handle them individually for reliability.
- Regularly review and clean up unused tags to keep your data organized, as tags may be automatically deleted when no longer associated with any entities.