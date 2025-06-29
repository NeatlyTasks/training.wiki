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

The Tags endpoint allows users to manage tags for various entities in the Neatly backend API, such as reminders, tasks, lists, and events. Tags help categorize and organize items, making it easier to filter and search for specific content. This improves efficiency in managing household or personal data.

For authentication details, see the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for interacting with tags. Each endpoint is designed to handle specific operations on tags associated with different entities.

### 1. Add a Tag to an Entity

- **Description**: Adds a new tag or associates an existing tag with a specified entity type and ID. Supported entity types include "reminders", "tasks", "lists", and "events".
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /{entity_type}/{entity_id}/tags/
  ```
- **Request Body Example**: The request body must include the tag name. Use the following JSON structure:
  ```jsonc
  {
    "name": "work"  // Required; string, minimum length 1
  }
  ```
- **HTTP Responses**:

  | Code | Name           | Description |
  |------|----------------|-------------|
  | 201  | Created        | Tag successfully added to the entity. |
  | 400  | Bad Request    | Invalid input, such as empty tag name or tag already associated with the entity. |
  | 404  | Not Found      | The specified entity was not found. |
  | 401  | Unauthorized   | Authentication failed or household not selected. |

### 2. Remove a Tag from an Entity

- **Description**: Removes a specified tag from an entity and deletes the tag if it has no other associations. Supported entity types include "reminders", "tasks", "lists", and "events".
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /{entity_type}/{entity_id}/tags/{tag_id}
  ```
- **Request Body**: No request body is needed, as the tag ID is provided in the path.
- **HTTP Responses**:

  | Code | Name           | Description |
  |------|----------------|-------------|
  | 204  | No Content     | Tag successfully removed from the entity. |
  | 404  | Not Found      | The entity or tag was not found, or the tag is not associated with the entity. |
  | 401  | Unauthorized   | Authentication failed or household not selected. |

### 3. Add a Tag to a List Item

- **Description**: Adds a new tag or associates an existing tag with a specific list item, ensuring the item belongs to the specified list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /lists/{list_id}/items/{item_id}/tags/
  ```
- **Request Body Example**: The request body must include the tag name. Use the following JSON structure:
  ```jsonc
  {
    "name": "urgent"  // Required; string, minimum length 1
  }
  ```
- **HTTP Responses**:

  | Code | Name           | Description |
  |------|----------------|-------------|
  | 201  | Created        | Tag successfully added to the list item. |
  | 400  | Bad Request    | Invalid input, such as empty tag name or tag already associated with the list item. |
  | 404  | Not Found      | The list or list item was not found. |
  | 401  | Unauthorized   | Authentication failed or household not selected. |

### 4. Remove a Tag from a List Item

- **Description**: Removes a specified tag from a list item and deletes the tag if it has no other associations.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /lists/{list_id}/items/{item_id}/tags/{tag_id}
  ```
- **Request Body**: No request body is needed, as the tag ID is provided in the path.
- **HTTP Responses**:

  | Code | Name           | Description |
  |------|----------------|-------------|
  | 204  | No Content     | Tag successfully removed from the list item. |
  | 404  | Not Found      | The list item or tag was not found, or the tag is not associated with the list item. |
  | 401  | Unauthorized   | Authentication failed or household not selected. |

## Error Handling

When using the Tags endpoints, common errors may occur due to invalid input, missing resources, or authentication issues. Here are some typical error codes and troubleshooting steps:

- **400 Bad Request**: This often results from providing an empty tag name or attempting to associate a tag that already exists for the entity. Ensure the tag name meets the minimum length requirement (at least 1 character) and check for existing associations before adding a tag.
  
- **404 Not Found**: This error indicates that the specified entity, list, list item, or tag does not exist or is not accessible. Verify the entity IDs and types are correct, and confirm that the resources belong to the selected household.

- **401 Unauthorized**: Authentication has failed, possibly due to an invalid session or no household selected. Refer to the [Security Guide](Endpoint-Guide-[Security]) to ensure proper authentication setup and that a household is actively selected.

Always review the response details for specific error messages, which provide additional context for debugging.

## Tips and Tricks

- **Use Consistent Tag Naming**: Adopt a standardized naming convention (e.g., lowercase with underscores) to make tags easier to search and manage across entities.
  
- **Leverage Generic Endpoints**: For entities like reminders, tasks, lists, and events, use the generic add and remove endpoints to handle multiple types efficiently, reducing the need for specific paths.
  
- **Check Entity Associations**: Before removing a tag, consider that it may be deleted if not associated with other entities. This can help clean up unused tags but may affect other parts of your data.
  
- **Handle Authentication Proactively**: Always ensure you are logged in and have a household selected before making requests. Test endpoints in a development environment to familiarize yourself with the required parameters.
  
- **Best Practices for Requests**: When adding tags, provide clear and descriptive names to enhance usability. Avoid reusing tag names across unrelated contexts to prevent confusion.