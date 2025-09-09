## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Add Tag to an Entity](#1-add-tag-to-an-entity)
  - [2. Remove Tag from an Entity](#2-remove-tag-from-an-entity)
  - [3. Add Tag to a List Item](#3-add-tag-to-a-list-item)
  - [4. Remove Tag from a List Item](#4-remove-tag-from-a-list-item)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes the most recent changes to the Tags API based on the last three commits that modified the relevant files. Changes are presented in reverse chronological order, focusing on aspects that may affect how users interact with the API.

- **August 24, 2025**:
  - Minor updates to documentation in the tag model; no changes to API functionality or user experience.
- **August 03, 2025**:
  - Minor update to documentation in the tag model.
  - **Breaking Change:** Added trailing slash to endpoints for removing tags, requiring updates to client requests for DELETE operations on tags.
- **August 03, 2025**:
  - Minor documentation adjustments in the tag addition function; no impact on API behavior.

## Overview
The Tags endpoint allows users to manage tags for various entities in the Neatly backend API, such as reminders, tasks, lists, and events. Tags help in organizing and categorizing items, making it easier to filter and search content. This feature enhances user productivity by enabling flexible labeling of data.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for managing tags. Each endpoint is listed as a numbered subsection with a description, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Add Tag to an Entity
- **Description**: Adds a new tag or associates an existing tag with a specified entity type (e.g., reminders, tasks, lists, events). The entity type is provided as a path parameter.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /{entity_type}/{entity_id}/tags/
  ```
- **Request Body Example**: The request body must include the tag name. Here is an example in JSON format:
  ```jsonc
  {                           // Example request body for adding a tag
    "name": "work_related"   // Required: The name of the tag. Must be a non-empty string.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Tag added successfully.             |
  | 400  | Bad Request   | Invalid request, such as empty tag name. |
  | 404  | Not Found     | Entity not found for the given type and ID. |

### 2. Remove Tag from an Entity
- **Description**: Removes a specified tag from an entity and deletes the tag if it is no longer associated with any other entities. The entity type is provided as a path parameter.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /{entity_type}/{entity_id}/tags/{tag_id}/
  ```
- **Request Body Example**: No request body is needed for this endpoint, as all necessary information is provided in the path parameters.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Tag removed successfully.            |
  | 404  | Not Found     | Entity or tag not found, or tag not associated with the entity. |

### 3. Add Tag to a List Item
- **Description**: Adds a new tag or associates an existing tag with a specific list item. This endpoint is tailored for list items and requires both the list ID and item ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /lists/{list_id}/items/{item_id}/tags/
  ```
- **Request Body Example**: The request body must include the tag name. Here is an example in JSON format:
  ```jsonc
  {                           // Example request body for adding a tag to a list item
    "name": "urgent"         // Required: The name of the tag. Must be a non-empty string.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Tag added successfully.             |
  | 400  | Bad Request   | Invalid request, such as empty tag name. |
  | 404  | Not Found     | List item not found.                 |

### 4. Remove Tag from a List Item
- **Description**: Removes a specified tag from a list item and deletes the tag if it is no longer associated with any other entities. This endpoint is specific to list items.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /lists/{list_id}/items/{item_id}/tags/{tag_id}/
  ```
- **Request Body Example**: No request body is needed for this endpoint, as all necessary information is provided in the path parameters.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Tag removed successfully.            |
  | 404  | Not Found     | List item or tag not found, or tag not associated with the list item. |

## Error Handling
When using the Tags endpoints, users may encounter various errors. Here are common issues and troubleshooting steps:

- **400 Bad Request**: This occurs if the tag name is empty or invalid. Ensure that the request body contains a non-empty string for the tag name and check for any constraints in the API documentation.
- **404 Not Found**: This error indicates that the specified entity or tag does not exist. Verify the entity ID, tag ID, and entity type in the path parameters. Make sure the entity belongs to the user's selected household.
- **General Authentication Errors**: If authentication fails, ensure the user is logged in and has a household selected. Refer to the Security Guide for troubleshooting authentication issues.
- **Unexpected Errors**: For any other HTTP errors, review the response details for specific messages and ensure that the request format matches the expected schema.

## Tips and Tricks
To make the most of the Tags endpoints, consider the following best practices:

- Use descriptive and consistent tag names to improve organization and searchability across entities.
- Avoid creating duplicate tags by checking existing tags before adding new ones, which can help reduce clutter.
- When working with multiple entity types, use the generic endpoints for efficiency, but leverage the list item-specific endpoints when precision is needed.
- Test tag additions and removals in a non-production environment to understand how tags propagate across associated entities.
- Combine tags with other features, such as searching or filtering, to enhance data management in your application.